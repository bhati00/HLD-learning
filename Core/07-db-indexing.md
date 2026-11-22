# 07 — DB Indexing

Spine: Hello Interview's [DB indexing](https://www.hellointerview.com/learn/system-design/core-concepts/db-indexing). The free preview covers only the basics and B-trees; the rest (LSM, hash, geospatial, inverted, composite, covering) is Premium, so those sections follow the guide's outline but are written from standard database knowledge. Figures marked *(approx)* are ballparks.

Shape per topic: Problem, Mechanism, Trade-off, When, Anchor.

---

## 0. The one idea

**An index is a second, smaller, ordered (or hashed) copy of some columns that points back to the rows. It trades write cost and disk space for fewer page reads on queries.**

Without an index the DB does a **full table scan**: read every page from disk. With one it follows a short path to the exact pages. Interview framing: *"I look at the query endpoints, and for each hot query I pick the index that serves its filter and sort."*

Depth expected: mid-level = when/why and B-tree, composite order. Staff/infra = LSM vs B-tree, geospatial, inverted, covering.

---

## 1. How indexes work

- Table data lives in a **heap file**: pages (~8KB in Postgres) of rows in no order.
- Query needs data in RAM, so every page touched = disk I/O. Random I/O is slower than sequential even on SSD.
- Index = separate structure mapping `key → row location` (page + offset, or the PK).

### Cost (say this every time you add one)

| Cost | Detail |
|---|---|
| Disk space | Can approach the size of the data |
| Write amplification | Every INSERT/UPDATE/DELETE updates the table **and every index** |
| Memory | Hot index pages compete for buffer pool (often overblown) |

**Skip indexes when:** write-heavy and rarely read (logs), tiny tables (few hundred rows, scan is cheaper), low-selectivity columns (boolean, status with 3 values) where the DB would scan anyway.

---

## 2. B-tree (the default)

**Problem.** Need fast equality, range, and ORDER BY on disk-resident data.

**Mechanism.** Balanced tree, each node = one disk page holding hundreds of sorted keys + child pointers. All leaves at the same depth. Fan-out of hundreds means millions of rows in **3-4 levels**, so ~3-4 page reads per lookup. Real DBs use **B+ trees**: data/pointers only in leaves, leaves linked in a list, so range scans walk leaves sequentially.

**Supports:** `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, prefix `LIKE 'abc%'`. **Not:** `LIKE '%abc'`, functions on the column (`WHERE lower(email)=...` needs an expression index).

**Trade-off.** Writes modify pages in place; page splits and random writes make heavy write loads costlier.

**When.** Default. "If unsure, B-tree."

**Anchor.** Postgres: PK and UNIQUE create B-trees automatically. MySQL InnoDB: table itself is a B+ tree clustered on the PK. MongoDB indexes are B+ trees. In Go, you just write `CREATE INDEX`; `database/sql` doesn't care.

```sql
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at DESC);
```

### Clustered vs secondary
- **Clustered:** rows physically stored in index order (InnoDB PK). One per table. Range scans on the PK are very fast.
- **Secondary:** separate structure pointing to the row (InnoDB: stores the PK, so a lookup = secondary tree, then PK tree). Postgres heap tables are all "non-clustered"; indexes point to the tuple location.
- Consequence: a big or random PK (UUIDv4) bloats every InnoDB secondary index and fragments inserts. Prefer sequential/time-ordered IDs (UUIDv7, ULID, Snowflake).

---

## 3. LSM tree

**Problem.** B-trees do random in-place writes. Ingest of millions of writes/sec (metrics, events, chat messages) overwhelms them.

**Mechanism.**
1. Write goes to an append-only **WAL** (durability) and an in-memory sorted **memtable**.
2. When full, memtable is flushed as an immutable sorted file (**SSTable**) on disk. All writes are sequential.
3. Background **compaction** merges SSTables, drops overwritten/deleted keys (tombstones).

**Reads get worse:** a key may be in the memtable or any SSTable, so check several. Mitigations: **Bloom filters** per SSTable (skip files that definitely don't have the key), sparse indexes, levels with compaction.

**Trade-off.** Write throughput high; read latency and **read/write/space amplification** from compaction.

**When.** Write-heavy, append-mostly, time-series, known key access. **Anchor.** Cassandra, RocksDB, LevelDB, HBase, ScyllaDB (Discord), DynamoDB widely believed LSM-style.

| | B-tree | LSM |
|---|---|---|
| Writes | In-place, random I/O | Append, sequential |
| Reads | Predictable, one path | Multiple files, needs Bloom filters |
| Best for | Balanced / read-heavy OLTP | Write-heavy ingest |
| Background cost | Vacuum / page splits | Compaction |

---

## 4. Hash index

**Mechanism.** Hash table: `hash(key) → location`. O(1) equality lookup.

**Limits:** no range queries, no ordering, no prefix; mostly in-memory structures; resizing/collisions.

**When.** Pure exact-match lookups, e.g. key-value stores, session lookup. **Anchor.** Redis, Memcached, Postgres `USING HASH` (rarely worth it; B-tree handles equality nearly as well *and* ranges), Bitcask-style stores, in-memory hash join.

Interview line: *"B-tree covers equality too, so I only choose hash when it's strictly a key lookup and I need the last bit of speed."*

---

## 5. Geospatial indexes

**Problem.** "Find drivers within 2km" is a 2D query. A B-tree on `lat` then `lng` can't do proximity efficiently: it narrows one dimension only and scans a band.

**Core approaches** (all reduce 2D to something indexable):

| Approach | Idea | Notes |
|---|---|---|
| **Geohash** | Interleave lat/lng bits into a string; shared prefix = nearby cell. Store as a normal string in a B-tree, query by prefix | Simple, works in Redis/DynamoDB/anything. Edge problem: neighbors across cell boundaries have different prefixes, so query the cell **plus its 8 neighbors** |
| **Quadtree** | Recursively split space into 4 quadrants until a cell holds ≤N points | Adapts to density (dense city = deep, ocean = shallow). Usually in memory; updating moving objects is costly |
| **R-tree** | Tree of nested bounding rectangles; supports points, polygons, regions | Disk-friendly, handles shapes. PostGIS (GiST), MySQL spatial, SQLite R*Tree |

**When.** Uber/Lyft nearby drivers, Yelp, Tinder, delivery. **Anchor.** Postgres + PostGIS (R-tree via GiST), Redis GEO (geohash in a sorted set), Elasticsearch geo queries. Interview tip: for most designs say "PostGIS/Redis GEO, or geohash if the store has no spatial support"; don't hand-build a quadtree unless asked.

---

## 6. Inverted index

**Problem.** Full-text search: "which documents contain the word *pizza*?" A B-tree on the text column only helps prefix matches.

**Mechanism.** Map `term → posting list` (doc IDs, optionally positions/frequencies). Pipeline: tokenize, lowercase, stem, drop stop words, then index. Query = look up each term, intersect/union posting lists, rank (TF-IDF/BM25).

```
"pizza" → [3, 17, 42]      "cheap" → [17, 99]      cheap AND pizza → [17]
```

**Trade-off.** Index is large and eventually consistent with source; updates are batched (segments merged, similar to LSM). **Not** a system of record.

**When.** Text search, log search, autocomplete, filters + facets. **Anchor.** Elasticsearch/OpenSearch/Lucene, Postgres `GIN` index on `tsvector`, MongoDB text indexes. Pattern: Postgres is source of truth, sync to Elasticsearch via CDC or queue.

---

## 7. Index optimization patterns

### 7.1 Composite (multi-column) index

One B-tree sorted by column A, then B within A, then C within B.

**Order matters: leftmost-prefix rule.** Index `(a, b, c)` serves queries on `a`, `a,b`, `a,b,c`. It does **not** efficiently serve `b` alone or `c` alone, and a range on `a` stops use of `b` for seek.

**How to order columns:**
1. **Equality** columns first.
2. Then the **range / sort** column last.
3. Among equality columns, usually higher selectivity first (less critical if all are equality).

```sql
-- Query: WHERE user_id = ? AND status = 'paid' ORDER BY created_at DESC LIMIT 20
CREATE INDEX ON orders (user_id, status, created_at DESC);
```
One seek, rows already in order, no sort step, stops after 20.

Don't build one index per column and hope: the DB usually uses one (or a costly bitmap merge). Also an index on `(a,b)` makes a separate index on `(a)` redundant: drop it.

### 7.2 Covering index

If the index contains **all columns the query needs**, the DB answers from the index alone (**index-only scan**), skipping the heap/PK lookup.

```sql
CREATE INDEX ON orders (user_id, created_at) INCLUDE (total, status);  -- Postgres 11+
```
**Trade-off:** bigger index, slower writes. Use for very hot read queries with a small, stable set of columns.

### 7.3 Other useful variants
- **Partial index:** `CREATE INDEX ON orders (user_id) WHERE status='pending'` indexes a small hot subset.
- **Expression index:** `ON users (lower(email))`.
- **Unique index:** enforces constraint *and* speeds lookup.
- **TTL index** (MongoDB/Dynamo): auto-expire rows.

---

## 8. Indexes in distributed / NoSQL systems

- **Local secondary index (LSI):** index lives with each partition. Cheap to maintain, but a query not including the partition key must **scatter-gather** all shards.
- **Global secondary index (GSI):** index partitioned separately by the indexed attribute. Query goes to one place, but writes touch multiple partitions and are usually **eventually consistent** (DynamoDB GSI).
- Cassandra: primary key = partition key + clustering columns (sorted). Query-first: make **one table per query** instead of secondary indexes.
- Sharded SQL: a query lacking the shard key is scatter-gather; consider a lookup table or a global index.

---

## 9. Diagnosing in practice

```sql
EXPLAIN ANALYZE SELECT ...;
```
Look for `Seq Scan` on big tables (bad), `Index Scan` / `Index Only Scan` (good), rows estimated vs actual, and `Sort` steps an index could remove. Planner may ignore an index if the query returns a large fraction of the table (scan is cheaper) or stats are stale (`ANALYZE`).

Common reasons an index isn't used: function on column, type mismatch/implicit cast, leading wildcard, wrong composite order, low selectivity, `OR` across different columns, `OFFSET` deep pagination (use keyset pagination: `WHERE (created_at,id) < (?,?) ORDER BY created_at DESC, id DESC LIMIT 20`).

Creating indexes on a live table: Postgres `CREATE INDEX CONCURRENTLY` avoids blocking writes.

---

## 10. Worked example: Instagram-style feed and search

| Query | Index |
|---|---|
| Get user by email (login) | UNIQUE B-tree on `users(email)` |
| User's posts, newest first, paged | `posts(user_id, created_at DESC)` composite; keyset pagination |
| Who follows X / who X follows | `follows(follower_id, followee_id)` PK plus reverse `(followee_id, follower_id)` |
| Posts by hashtag | Inverted index (Elasticsearch) or `hashtags(tag, post_id)` B-tree |
| Nearby posts/places | PostGIS (R-tree) or geohash |
| Event firehose (views, likes log) | No heavy indexing; LSM store (Cassandra), partition by `post_id`, cluster by time |

Say what you *didn't* index: "likes log is write-heavy, I keep it index-light."

---

## 11. Interview cheat sheet

1. Start from the queries, then choose indexes. Don't index everything.
2. Default **B-tree**; composite with **equality first, range/sort last**.
3. Name the cost: write amplification + space.
4. **LSM** for write-heavy ingest (Cassandra/RocksDB); reads need Bloom filters + compaction.
5. **Hash** only for pure key lookup.
6. **Geo:** geohash / quadtree / R-tree; PostGIS or Redis GEO in practice.
7. **Text:** inverted index (Elasticsearch / GIN), secondary to the primary DB.
8. **Covering** index for hot read paths; **partial** for hot subsets.
9. Sharded/NoSQL: LSI vs GSI, and always know whether the query includes the partition key.
10. Verify with `EXPLAIN`.

---

## 12. Self-test

1. Why does a B-tree find a row among 100M in ~4 page reads?
2. You have index `(a,b,c)`. Which of these use it: `a`; `b`; `a,c`; `a>5 AND b=2`? (Answers: yes; no; partially, a only; a range only, b not used for seek.)
3. Why is a hash index a poor choice for `ORDER BY`?
4. Why are LSM reads slower than B-tree reads, and how are they sped up?
5. Why does a UUIDv4 primary key hurt InnoDB?
6. Geohash neighbors problem: what is it and what's the fix?
7. When would adding an index make the system slower overall?
8. LSI vs GSI: which one is eventually consistent and why?
9. Design indexes for "orders for a user in the last 30 days with status paid, newest first".
