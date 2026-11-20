# 06a — Database Models, Properly Understood

Companion to [06-data-modeling.md](./06-data-modeling.md) §2. That section gave you the table; this file explains **why** each model behaves the way it does, so you can derive the right choice instead of memorizing it. Figures marked *(approx)* are commonly quoted ballparks, not guarantees.

How to read it: §0 is the mental model (read twice). §1-§5 are one database model each. §6 models the *same* problem five ways so you can see the differences. §7 is the decision procedure, §8 the interview script, §9 self-test.

---

## 0. The mental model: a database model is a disk layout plus a promise

Forget the marketing names. Every database answers two questions:

1. **How is data physically laid out?** (which determines what is *cheap*)
2. **What does it promise?** (transactions? ordering? joins? flexible shape?)

Anything cheap is a lookup that matches the layout. Anything that fights the layout is a scan or a cross-machine operation, so it is slow or impossible.

| Model | Physical layout (the real difference) | Cheap | Expensive / impossible |
|---|---|---|---|
| Relational | Rows in pages, plus **B-tree indexes** you choose | Any query you indexed; joins; multi-row transactions | Scaling writes past one primary node |
| Document | One **self-contained blob per entity** (JSON/BSON), indexed by id + chosen fields | Read/write one whole entity | Many-to-many; cross-document consistency |
| Key-value | **Hash table** (in memory) or partitioned sorted store, by key | `get(key)` / `put(key)` | Anything that isn't a single-key lookup |
| Wide-column | Rows grouped by **partition key**, sorted by **clustering key**, written **append-only (LSM tree)** | Write a lot; read a contiguous slice of one partition | Ad-hoc queries, joins, updating in place |
| Graph | Nodes with **direct pointers to neighbors** | Multi-hop traversal (friends-of-friends-of-friends) | Bulk aggregation over everything |

Two ideas that recur through the whole file:

- **Denormalization is the price of not having joins.** Every model other than relational pushes you to duplicate data per access pattern.
- **Scaling = splitting data across machines, and anything that crosses the split gets expensive.** Models differ in how *naturally* their data splits: a document, a key, or a partition each live whole on one machine; a normalized multi-table join does not.

**Go anchor for the whole topic:** you already model data in memory every day. `map[K]V` is key-value. A struct with nested slices is a document. A slice of structs plus several maps you keep in sync is a relational table with indexes. A `map[K][]V` per query is wide-column thinking. `map[ID][]ID` is a graph. The databases are these structures made durable, shared and distributed.

---

## 1. Relational (SQL): the default

### 1.1 Problem it solves
Applications need many different questions asked about the same data (by user, by date, by status, joined with other things), with **correctness guarantees** when several changes must happen together. Hand-managing that in files or key-value pairs means rewriting the same fragile logic in every service.

### 1.2 Mechanism: how it actually works

> Full step-by-step tutorial (pages, B+trees, query planner, WAL, MVCC, replication): [06b-how-rdbms-works.md](./06b-how-rdbms-works.md). The summary below is the short version.

**Layout.** Data lives in tables of fixed-type columns. Rows are stored in pages on disk. Each index is a separate **B-tree** (a sorted, wide, shallow tree) mapping column values to row locations. A lookup on 1 billion rows needs only about 4-5 page reads *(approx)* because each node holds hundreds of keys.

**Joins.** Because data is normalized (each fact in one place), a query reconstructs relationships at read time:

```sql
SELECT p.content, u.username
FROM posts p JOIN users u ON u.id = p.user_id
WHERE p.user_id = 42 ORDER BY p.created_at DESC LIMIT 20;
```

With an index on `posts(user_id, created_at)` this is cheap: find the 20 newest posts via the index, then look up the one user row.

**ACID, by example.** Transfer 100 from account A to B:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 'A';
UPDATE accounts SET balance = balance + 100 WHERE id = 'B';
COMMIT;
```

| Letter | Meaning | What it prevents here |
|---|---|---|
| **A**tomicity | All statements apply or none do | Crash after the debit leaves money vanished |
| **C**onsistency | Constraints hold before and after (`balance >= 0`, FKs, UNIQUE) | Committing a state that violates the rules |
| **I**solation | Concurrent transactions behave as if run in some order (strength is configurable) | Two transfers both reading the same old balance |
| **D**urability | Once committed it survives a crash (write-ahead log fsynced) | "Committed" data lost on power failure |

**Mental model for durability and speed:** every change is first appended to a **write-ahead log (WAL)** (sequential, fast), then applied to pages later. That is how a DB can promise durability without rewriting a big file for each change.

**Concurrency without blocking readers (MVCC, one line):** the DB keeps multiple versions of a row, so readers see a consistent snapshot while writers create new versions. This is why Postgres reads rarely block on writes. The cost is old versions to clean up (vacuum).

### 1.3 How it scales (the "SQL doesn't scale" myth, examined)
A single well-tuned Postgres/MySQL node handles on the order of **thousands to tens of thousands of simple transactions/sec and terabytes of data** *(approx; depends on hardware and query shape)*. Past that, in order:

1. Add the right indexes, fix slow queries.
2. **Cache** hot reads (Redis).
3. **Read replicas** for read scale (replication lag means replicas can be slightly stale).
4. **Partition/archive** old data.
5. **Shard** (split by key across primaries). Now you lose cross-shard joins and transactions, which is exactly where the pain is.

So the true statement is: *reads scale easily; write scaling and cross-shard transactions are the hard part.* If a requirement is "millions of writes/sec," that is the real signal to leave single-primary relational, not "lots of users."

### 1.4 Trade-off
You gain flexible queries, joins, constraints, and strong transactions. You give up easy horizontal write scaling, and you must define the schema up front (migrations on huge tables need care).

### 1.5 When / when not
- **Use:** almost everything. Mandatory-ish when correctness matters (payments, inventory, bookings) or query patterns are varied.
- **Avoid as sole store:** firehose writes (telemetry, clickstream), purely key-based hot paths that need sub-millisecond latency, or data that is naturally a huge nested blob.
- **Warning from interviews:** complex multi-table reporting joins on the request path draw skepticism. Say how you'd precompute or cache them.

### 1.6 Go anchor
`database/sql` with `pgx`. In-memory analogy: a `[]Post` with a `map[int64]*Post` by id and a `map[int64][]*Post` by user. Each index map is an index you pay to maintain on every insert. `sort.Search` over a sorted slice is the intuition for a B-tree lookup. `tx.Begin()/Commit()` is the transaction boundary; an in-process equivalent is holding a `sync.Mutex` across several map updates so no one sees the half-applied state.

---

## 2. Document databases (MongoDB, Firestore, CouchDB)

### 2.1 Problem it solves
Some data is naturally a **self-contained nested object** that is usually read and written *as a whole*, and whose shape varies between records. In SQL this becomes many tables plus joins to reassemble it, or a column-per-possible-field mess.

### 2.2 Mechanism
Each entity is one JSON-like **document** in a **collection**. Related data you read together is **embedded** instead of joined.

Product catalog, where different products have different attributes:

```json
// laptop
{ "_id": "p1", "name": "ThinkPad X1", "category": "laptop",
  "specs": { "cpu": "i7", "ram_gb": 32, "screen_in": 14 },
  "reviews": [ { "user": "u9", "stars": 5, "text": "great" } ] }

// t-shirt (completely different attributes, no migration needed)
{ "_id": "p2", "name": "Tee", "category": "apparel",
  "sizes": ["S","M","L"], "material": "cotton" }
```

In SQL you'd need an `attributes` table (EAV) or a wide table full of NULLs. Here, one read returns everything the product page needs, with **no join**.

**Embed vs reference** is the central modeling decision:

| Embed when | Reference (store an id, look up separately) when |
|---|---|
| Child is read *with* the parent almost always | Child is read independently |
| Child set is **bounded** (a few addresses) | Child set is **unbounded** (all comments on a viral post) |
| Child doesn't change independently | Child is shared by many parents (a user referenced by many posts) |

Embedding an unbounded array (all of a user's posts inside the user doc) is the classic anti-pattern: the doc grows without limit (MongoDB's hard limit is 16 MB per document), and every append rewrites a bigger document.

**The update anomaly:** if a username is embedded in 10,000 post documents and the user renames, you must update 10,000 documents, and a crash midway leaves them inconsistent. That's denormalization's price, now unavoidable for any data you embed that is *shared*.

**Transactions:** modern document DBs support multi-document transactions, but the model's strength is **single-document atomicity**: one document is updated atomically and lives on one shard. Design so that things that must change together are *in the same document*.

**Scaling:** shard by a chosen key; each document lives wholly on one shard. Natural fit, as long as your access is by that key.

### 2.3 Trade-off
Gain: flexible shape, one-read access to a whole aggregate, easy evolution of fields. Give up: joins and many-to-many modeling, cross-document consistency, and you push data integrity (the "schema") into application code.

### 2.4 When / when not
- **Use:** content/catalog/profile data with varied attributes, where the unit of access is the whole object (CMS, product pages, user settings).
- **Avoid:** heavily relational data (orders ↔ products ↔ customers ↔ payments), many-to-many, strong cross-entity consistency.
- **Interview reality:** requirements are scoped narrow and stable, so "flexible schema" is rarely a real need. Only choose it when the interviewer signals changing/heterogeneous structure, and say so.

### 2.5 Go anchor
A struct with nested slices and maps, serialized with `encoding/json` or BSON tags. Embed = nested struct field; reference = store an ID and look it up. The update anomaly is the same as copying a struct value into many places instead of holding a pointer to one.

```go
type Product struct {
    ID      string            `bson:"_id"`
    Name    string            `bson:"name"`
    Specs   map[string]any    `bson:"specs"`   // shape varies per category
    Reviews []Review          `bson:"reviews"` // fine only if bounded
}
```

---

## 3. Key-value stores (Redis, DynamoDB, Memcached)

### 3.1 Problem it solves
Many hot paths only ever ask "give me the thing with this id" (session by token, user profile by id, feature flag by name). A full query engine is overhead you don't need, and you want **very low latency and huge throughput**.

### 3.2 Mechanism
A giant distributed **hash table**: `key → value`, where the value is an opaque blob (or, in Redis, a typed structure: string, hash, list, set, sorted set).

- **Redis:** data lives **in memory** (optionally persisted), single-node throughput on the order of 100k ops/sec *(approx)*, sub-millisecond. Great for cache, sessions, counters, leaderboards (sorted set), rate limiting, locks.
- **DynamoDB:** managed, disk-backed, auto-partitioned. Items are addressed by **partition key**, optionally with a **sort key**, which lets you range-query within a partition. Single-digit-ms latency at any scale. Each partition has throughput caps *(approx: ~1000 writes/s and ~3000 reads/s per partition)*, so a **hot key throttles even though the table is huge**.

**Modeling consequence: you can only ask what you can key on.** To support multiple lookups, you store the same data under several keys:

```
user:42            → {username, email, ...}
username:john_doe  → 42                      # second key so you can find by username
```

You maintain both. There are no joins, no "find users where city = X" unless you build that lookup yourself (or add a secondary index, which DynamoDB offers, at a cost).

**Cache vs primary store.** The most common real usage is **in front of** a relational DB:

```
read:  cache hit → return | miss → read DB → fill cache with TTL
write: update DB → invalidate/update cache
```

The cache holds a denormalized, query-shaped copy; the DB remains the source of truth (see 06 §5).

### 3.3 Trade-off
Gain: extreme speed and simplicity, easy horizontal scaling (each key is independent). Give up: any query beyond a key lookup, relationships, multi-key transactions (limited), and you carry the burden of duplicating data and keeping copies consistent.

### 3.4 When / when not
- **Use:** caches, sessions, rate-limit counters, idempotency keys, feature flags, leaderboards, a hot path of "fetch by id" at massive scale.
- **Avoid as the only store** when you'll later need filtering, sorting, reporting, or relationships. (DynamoDB with careful single-table design *can* serve rich patterns, but it is the "know your queries first" discipline of wide-column; see §4.)
- Memory is expensive: Redis holds the working set in RAM, so size and eviction policy matter.

### 3.5 Go anchor
`sync.Map` or a mutex-guarded `map[string][]byte`; `groupcache` is a distributed one. The Redis commands map to Go types: `GET/SET` = map access; `INCR` = `atomic.AddInt64` (but atomic across processes); `SET key val NX EX` = "insert if absent with a TTL," the distributed equivalent of a mutex-guarded check-then-insert.

---

## 4. Wide-column databases (Cassandra, HBase; DynamoDB shares the key design)

This is the one people find hardest, because the layout is unusual. Take it in three steps: the write path (why it's fast), the key design (what you can read), and the modeling method.

### 4.1 Problem it solves
Some workloads are **mostly appends at enormous volume**: sensor readings, event logs, chat messages, activity streams, metrics. B-tree databases update pages **in place**, which means random disk writes and a ceiling on one primary node. You want writes that are always sequential and spread over many nodes with no single master.

### 4.2 Mechanism, step 1: the write path (LSM tree)

An **LSM tree** (Log-Structured Merge tree) turns all writes into sequential appends:

```
write ──► 1. append to commit log (disk, sequential, for durability)
      └─► 2. insert into memtable (in-memory sorted structure)

memtable full ──► flush to an immutable, sorted file on disk (SSTable)

background: compaction merges SSTables, drops overwritten/deleted data
read: check memtable, then SSTables (newest first), using bloom filters to skip files
```

Consequences you should be able to state:

- **Writes are very fast** (an append + a memory insert). No read-before-write, no in-place update.
- **Reads can touch several files** (slower than a B-tree point read, mitigated by bloom filters and caching). This is the LSM trade: fast writes, costlier reads.
- **Updates and deletes are new writes.** A delete writes a **tombstone** marker; the data is physically removed at compaction. Too many tombstones in a read range makes reads slow, a real operational gotcha.
- **Background compaction** consumes I/O, which is a tuning concern.

**Go anchor for the write path:** this is exactly "append to a log file and keep a `map` in memory, periodically dump the map to a sorted file." It is also how many embedded stores work (LevelDB/RocksDB, which Go programs use via `goleveldb`/`badger`).

```go
type mini struct {
    log      *os.File          // commit log: sequential append
    memtable map[string]string // in memory (real ones keep it sorted)
}
func (m *mini) Put(k, v string) {
    fmt.Fprintf(m.log, "%s=%s\n", k, v) // 1. durable, sequential
    m.memtable[k] = v                    // 2. fast, in memory
    // when len(m.memtable) > limit: sort it and flush to an immutable segment file
}
```

### 4.3 Mechanism, step 2: the key design

Each table has a **primary key made of two parts**:

```
PRIMARY KEY ( (partition_key), clustering_key )
```

- **Partition key** → hashed to decide **which node** stores the row. All rows with the same partition key live together on one node (and its replicas).
- **Clustering key** → decides the **sort order within the partition** on disk.

So a partition is a **sorted list**, and reading a *range* of it is one sequential disk read.

Example, messages in a chat:

```sql
CREATE TABLE messages_by_chat (
  chat_id    uuid,
  sent_at    timestamp,
  message_id uuid,
  sender_id  uuid,
  body       text,
  PRIMARY KEY ((chat_id), sent_at, message_id)
) WITH CLUSTERING ORDER BY (sent_at DESC, message_id DESC);
```

Query "latest 50 messages in chat X":

```sql
SELECT * FROM messages_by_chat WHERE chat_id = ? LIMIT 50;
```

One node, one partition, first 50 rows of an already-sorted list. Fast and predictable regardless of total data size.

What you **cannot** do efficiently: `WHERE sender_id = ?` (not a key), joins, arbitrary filters, or global ordering. The DB will refuse or force a full scan. This restriction is the deal: **it only lets you ask questions that are cheap.**

**Partition size matters.** A partition lives on one node, so it must stay bounded *(guideline: keep under roughly 100 MB or a few hundred thousand rows; approx)*. A chat with a billion messages in one partition becomes a hot, huge partition. Fix with **bucketing**: `PRIMARY KEY ((chat_id, month), sent_at)` so each (chat, month) is its own bounded partition. The reader then queries the current bucket, and the previous one if it needs more.

### 4.4 Mechanism, step 3: the modeling method (query-first)

The relational method is *entities → normalize → index for queries*. The wide-column method is reversed:

1. **List every query** your endpoints need.
2. **Design one table per query**, choosing partition key = what the query filters by with equality, clustering key = how results must be ordered/ranged.
3. **Write the same data to multiple tables** (one per query). The app or a stream processor keeps them in step.

```
Q1 latest messages in a chat      → messages_by_chat   PK ((chat_id), sent_at)
Q2 all messages by a user         → messages_by_user   PK ((user_id), sent_at)
Q3 fetch one message by id        → message_by_id      PK ((message_id))
```

Sending a message writes to all three tables. Storage is cheap; reads become single-partition lookups.

**Consistency:** Cassandra is **leaderless** with **tunable consistency**: you choose per query how many replicas must acknowledge (`ONE`, `QUORUM`, `ALL`). With `R + W > N` (e.g. QUORUM reads and writes at replication factor 3) reads see the latest write; with lower settings you trade freshness for latency and availability. It generally favors **availability** over strict consistency (the "AP" side of CAP, topic 11). There are no multi-row ACID transactions in the relational sense.

### 4.5 Trade-off
Gain: write throughput that scales almost linearly by adding nodes, no single point of failure, cheap sequential range reads. Give up: ad-hoc queries, joins, strong transactions, easy schema evolution of query patterns, and you manually maintain duplicate tables.

### 4.6 When / when not
- **Use:** very high write rates, time-series, event/log/message storage, IoT, "recent items for a key" at huge scale, where queries are known and few. Discord storing chat messages is the canonical story (topic 37).
- **Avoid:** when queries are exploratory, you need transactions or joins, data is small, or the team can't operate a distributed system. A relational DB with partitioning is simpler until you truly hit write limits.

### 4.7 Go anchor
No single stdlib match; the closest is **a `map[PartitionKey][]Row` where each slice is kept sorted by clustering key and appended to**. "Latest 50" is a slice of the tail. One map per query = one table per query. Say that explicitly if asked, rather than forcing a weak analogy. (The write path analogy above, log + memtable, is the stronger one.)

---

## 5. Graph databases (Neo4j, Neptune)

### 5.1 Problem it solves
Queries that follow **chains of relationships across many hops**: "friends of friends who like jazz," "shortest path between two people," "which accounts share devices with a flagged account (fraud rings)."

In SQL, each hop is a self-join. Three hops is three joins over a huge `follows` table; cost grows with how much of the table each join touches.

### 5.2 Mechanism
Data is **nodes** (entities) and **edges** (typed relationships), both with properties. Each node stores **direct references to its neighbors** ("index-free adjacency"), so traversing an edge is following a pointer, and traversal cost depends on the **size of the neighborhood you touch**, not on the total table size.

```
(Alice)-[:FOLLOWS]->(Bob)-[:FOLLOWS]->(Carol)-[:LIKES]->(Jazz)

MATCH (a:User {name:'Alice'})-[:FOLLOWS*1..3]->(x)-[:LIKES]->(:Genre {name:'Jazz'})
RETURN DISTINCT x
```

### 5.3 Why it's "almost never" the interview answer
- Two-hop questions (mutual friends, "follows of follows") are fine in SQL with the right index; recursive CTEs handle variable depth at moderate scale.
- The core relationship data of very large social networks has been stored in relational/sharded KV systems, with graph logic built on top.
- A graph DB adds a whole new system to operate, shard (graphs are famously hard to partition without cutting many edges), and learn.
- The accurate position: *use it only when deep, variable-depth traversal is the central query* (fraud detection, recommendation graphs, knowledge graphs). Otherwise `follows(follower_id, followee_id)` with indexes in both directions is enough.

### 5.4 Trade-off
Gain: fast multi-hop traversal and a natural query language for relationships. Give up: bulk aggregation performance, easy horizontal scaling, ecosystem maturity and operational familiarity.

### 5.5 Go anchor
An adjacency list plus BFS. That's literally a graph DB's traversal in memory:

```go
func friendsWithin(adj map[int][]int, start, maxHops int) map[int]bool {
    seen := map[int]bool{start: true}
    frontier := []int{start}
    for hop := 0; hop < maxHops; hop++ {
        var next []int
        for _, u := range frontier {
            for _, v := range adj[u] {
                if !seen[v] { seen[v] = true; next = append(next, v) }
            }
        }
        frontier = next
    }
    return seen
}
```

The SQL equivalent re-joins the whole `follows` table once per hop; this follows pointers from just the nodes reached.

---

## 6. The same problem, modeled five ways

Problem: *a social app. Needs (a) show a user's latest 20 posts with author name, (b) a user renames themselves, (c) "who do my friends' friends follow?"*

| | (a) latest 20 posts | (b) rename user | (c) 2-hop friends |
|---|---|---|---|
| **Relational** | Join `posts`+`users`, index `(user_id, created_at)`. Cheap. | Update 1 row in `users`. Cheap, always consistent. | Self-join `follows` twice with indexes. OK at moderate scale. |
| **Document** | Read the user doc (posts embedded if bounded) or posts docs with embedded `author_name`. Cheap. | If `author_name` is embedded in every post, update N docs. Expensive, risk of inconsistency. | Awkward. App-level loops. |
| **Key-value** | `posts:{user}` → list of post blobs (denormalized). Cheap. | Must rewrite every copy that contains the name. Expensive. | Not supported without building it. |
| **Wide-column** | `posts_by_user PK ((user_id), created_at DESC)` → LIMIT 20. Cheapest and scales. | Same duplicated-name problem as KV. | Not supported. |
| **Graph** | Possible, but not its strength. | Update one node. Cheap. | Its sweet spot. Cheapest. |

Read the table as: **every model makes some questions free and others painful.** There is no best database, only a best match to *your* queries. That is the sentence interviewers want.

---

## 7. The decision procedure (use this in the room)

Ask in this order and stop at the first decisive answer:

1. **Do I need multi-row/multi-entity correctness (money, inventory, bookings)?** → Relational. Done.
2. **Is write volume beyond what one primary can do (very roughly >tens of thousands writes/s sustained, or data far beyond a few TB) and are my queries few and known?** → Wide-column (Cassandra/DynamoDB), with query-first modeling.
3. **Is access purely "get by id" and latency-critical?** → Key-value, usually as a *cache/companion* to a source of truth.
4. **Is each record a self-contained nested object with varying shape, read as a whole?** → Document (only if the interviewer indicates this).
5. **Is the core query a deep, variable-hop traversal?** → Graph (rare).
6. **Otherwise** → Relational. Always the fallback.

Then check the three inputs from 06 §0: **volume, access patterns, consistency**. If your pick contradicts any of them, revisit.

### Polyglot persistence (using several at once)
Real systems combine models, each doing what it's best at. The standard shape:

```
Postgres (source of truth, normalized, ACID)
   │  change events (outbox / CDC → Kafka)
   ├─► Redis            (hot reads, counters, feeds)
   ├─► Elasticsearch    (full-text search)
   └─► Cassandra/S3     (event history, analytics)
```

Rule: **one system is the source of truth; the others are derived and rebuildable.** Derived stores are eventually consistent with the source. If you can't say which store is authoritative, the design is not finished.

**Go anchor:** the same arrangement as a mutex-guarded canonical `map` plus derived read-only snapshots (an index, a cache) that you rebuild from it. If they diverge, the canonical one wins.

---

## 8. Interview script

**Default pick (say this):**
> "I'll use Postgres. The data is relational, I need transactions for [X], and the queries are [list]. I'll scale reads with replicas and a cache; if writes outgrow a single primary I'd shard by [key]."

**If your design has a genuinely different workload, justify with a *requirement*, not a vibe:**
> "Chat messages are append-heavy, read as 'latest N per conversation,' and write volume is high. So I'll store messages in Cassandra partitioned by conversation id, clustered by timestamp, and keep users/accounts in Postgres."

**If an interviewer pushes on NoSQL scalability:**
> "A single Postgres primary handles our current numbers (~X writes/s). I'd move off it when write volume or data size exceeds what one node plus sharding handles; here is the trigger and what I'd migrate first."

**Traps to avoid**
- "NoSQL because it scales." (Say which limit you hit, with a number.)
- "Document DB because the schema might change." (It won't in a scoped interview.)
- "Graph DB for a social network." (Follows table + indexes first.)
- Picking a store without naming the exact query it serves.
- Using NoSQL for data needing transactions, then hand-rolling transactions in app code.
- Forgetting the cache/derived stores need an update/invalidation story.

---

## 9. Self-test

Answer in interview style (decision → why → trade-off). Answers not included; attempt them, then ask for a check.

1. Explain in one minute *why* a Cassandra write is faster than a Postgres write, and what you pay for it on the read side. Include commit log, memtable, SSTable and tombstone.
2. Design the table(s) for "latest 50 messages in a conversation" and "all messages sent by a user." Give partition and clustering keys. What goes wrong with a conversation that has 2 billion messages, and how do you fix it?
3. A product catalog has 500 categories each with different attributes. Compare Postgres (what are the options?) with MongoDB. Which would you pick and what specific requirement would change your mind?
4. In a document DB you embedded `author_name` inside every post. The user renames. Describe exactly what you must do, what can go wrong mid-way, and a modeling change that avoids it.
5. Your DynamoDB table is huge but one customer's traffic is throttled while the table has spare capacity. Why, and how do you fix it at the key-design level?
6. Redis is in front of Postgres. List three ways the cache can disagree with the DB and one mitigation for each.
7. A teammate proposes Neo4j for "people you may know." Under what exact condition is it justified, and what would you try first in SQL?
8. State the decision procedure you'd follow to choose a database in an interview, and apply it to: (a) a payment ledger, (b) IoT sensor ingest at 1M events/s, (c) a login-session store, (d) a CMS with heterogeneous content types.
