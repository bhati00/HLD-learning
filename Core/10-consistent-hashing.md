# 10 — Consistent Hashing

Spine: Hello Interview's [Consistent Hashing](https://www.hellointerview.com/learn/system-design/core-concepts/consistent-hashing). Structured as a learning path: each section answers the question the previous one raises. Extra depth (bounded loads, rendezvous hashing, Go snippet, replication on the ring) is standard industry knowledge. Numbers in the examples come from small simulations (MD5, 32-bit) on `user_0 … user_99999`.

---

## 0. The one idea (read this last, understand it first through §1-§6)

**Consistent hashing puts keys and servers on the same circle (the hash ring). A key belongs to the first server found walking clockwise. Adding or removing a server only moves the keys next to it, ~`K/N` of them, instead of nearly all.**

It answers: *"which server owns this key, and how do I change the server count without a data storm?"*

Interview framing: *"I'll partition the cache on a consistent-hash ring with ~200 virtual nodes per server, so adding a node moves only ~1/N of the keys."*

Depth expected: mid-level = why modulo fails, ring + clockwise walk, virtual nodes. Staff = hot keys vs structural imbalance, replication on the ring, ring vs fixed slots, membership/gossip.

---

## 1. Warm-up: how does hashing pick a server?

Three servers, and we need a rule to decide which one stores each piece of data:

```
server = hash(key) % number_of_servers
```

**Where does the key come from?** It's just an identifier you already have for the data. No special generation.

| What you store | Key |
|---|---|
| User profile | `user_id`, e.g. `"user_1001"` |
| Event in a ticketing app | `event_id`, e.g. `1234` |
| Cached web page | the URL |

**What does the hash function do?** IDs may be text (`"user_1001"`) or follow patterns (1, 2, 3…). A hash function turns any key into a big, random-looking number. The same input always gives the same output.

| Key | `hash(key)` (MD5, 32-bit) | `% 3` |
|---|---|---|
| `user_1` | 3966503489 | 2 |
| `user_2` | 3519570176 | 2 |
| `user_3` | 3005900736 | 0 |
| `user_4` | 1088252462 | 2 |
| `user_1001` | 2158533845 | 2 |
| `user_1002` | 2697062494 | 1 |

- **Deterministic:** `user_1001` always gives 2158533845, so we can find the data later.
- **Scrambled:** `user_1` and `user_2` are neighbours but their hashes look unrelated. Patterns in the IDs vanish.

**What does `% 3` do?** Remainder after dividing by 3 can only be 0, 1 or 2, one per server. Modulo's only job is to squeeze a huge number into `0 … N-1`.

**Why is the spread even?** The *hash* scrambles keys so outputs look random, and a random number is equally likely to leave remainder 0, 1 or 2. Tested on 100,000 keys: S0 = 33,599, S1 = 33,129, S2 = 33,272. (Without the hash, patterned IDs, e.g. all multiples of 3, could pile onto one server.)

Great: even load, instant lookup. **But only while N stays fixed.**

---

## 2. The problem: change N and everything moves

The hash of a key never changes. Only the divisor does.

| Key | `hash(key)` | `% 3` (old) | `% 4` (new) | Moved? |
|---|---|---|---|---|
| `user_1` | 3966503489 | S2 | S1 | **yes** |
| `user_2` | 3519570176 | S2 | S0 | **yes** |
| `user_3` | 3005900736 | S0 | S0 | no |
| `user_4` | 1088252462 | S2 | S2 | no |
| `user_1001` | 2158533845 | S2 | S1 | **yes** |
| `user_1002` | 2697062494 | S1 | S2 | **yes** |

Note `user_1` went S2 → **S1**, between two *old* servers that didn't change. Pointless movement.

Simple 12-key picture (keys 1-12, hash = the number itself): `% 3` → `% 4` moves keys 3-11, i.e. **9 of 12 (75%)**. Ideal was ~1 in 4 (just enough to fill the new server).

**Why:** remainders mod 3 and mod 4 are unrelated. A key keeps its server only if they coincidentally match.

Measured on 100,000 keys: **75.05% changed server.** In general N → N+1 moves ~`N/(N+1)` of keys (9 → 10 servers: ~90%). Bigger cluster = worse.

### What it looks like in production
Servers are caches in front of a DB; you add S3 at peak:
1. Deploy `% 4`.
2. A request for `user_1001` now goes to S1, but its data is cached on S2: **cache miss**.
3. ~75% of requests miss and fall through to the DB.
4. DB flooded, timeouts, possible outage, *while you were trying to add capacity*.

If they're databases rather than caches, you must physically copy ~75% of the data.

**Same storm in reverse** when a server dies (`% 3` → `% 2`), exactly when the system is already hurting.

**Root cause:** `N` is inside the formula. Change N and every answer shifts.

**Goal:** a rule where adding/removing a server moves only the keys that *must* move (~1/N).

---

## 3. The idea: keys and servers share one circle

### 3.1 Stop using N
A key's position depends only on **its own hash**. A server's position depends only on **its own name**. Neither depends on how many servers exist.

Modulo: `answer = hash(key) % N` → N is an input, so the answer is recomputed from scratch.
Ring: positions are **permanent labels, like house addresses**. Adding a server inserts one more fixed point; it doesn't change anyone else's address.

Example (hash, then `% 100` for a toy 0-100 ring):

| Thing | Hash input | Position |
|---|---|---|
| server A | `"server-A"` | 16 |
| server B | `"server-B"` | 47 |
| server D | `"server-D"` | 58 |
| server C | `"server-C"` | 88 |
| key `user_1001` | `"user_1001"` | 45 |
| key `user_1` | `"user_1"` | 89 |

Server A is at 16 with 3 servers, 4 servers or 100, because the others aren't part of the calculation.

### 3.2 Servers and keys share the ring
Both use **the same hash function** and the same range, so they're comparable:

```
server position = hash(server name)
key position    = hash(key)
```

- A server occupies one position; **every other position is empty space** where keys land.
- Keys vastly outnumber servers, so many keys sit in the gap between two servers.
- A key is never "placed on" a server directly. It gets a position from its hash and **looks clockwise for the next server**.
- Two keys can share a position; that's fine, they walk to the same server.

### 3.3 Lookup: walk clockwise
```
ring 0-100:  A(0) ---- B(25) ---- C(50) ---- D(75) ---- wraps to A(0)

key at 30 -> clockwise -> C (50)
key at 62 -> clockwise -> D (75)
key at 80 -> clockwise -> wraps past 100 -> A (0)
```

Each server owns the stretch just **before** it (back to the previous server): A owns (75, 100], B (0, 25], C (25, 50], D (50, 75]. Every position has exactly one owner.

Quick check, servers A(1), B(16), C(40):

| Key position | Owner |
|---|---|
| 5 | B |
| 16 | B (exactly on it) |
| 30 | C |
| 45 | wraps → A |

### 3.4 Add a server
Keys at 12, 30, 45, 62, 70, 80, 88, 95. Add **E at 90**. E takes only the stretch (75, 90], which used to belong to A.

| Key | Before | After | Moved? |
|---|---|---|---|
| 12 | B | B | no |
| 30 | C | C | no |
| 45 | C | C | no |
| 62 | D | D | no |
| 70 | D | D | no |
| 80 | A | **E** | yes |
| 88 | A | **E** | yes |
| 95 | A | A | no |

2 of 8 moved, **both only to the new server**. B, C, D untouched. (Modulo: 75% moved between everyone.)

### 3.5 Remove a server
C (50) dies: its stretch (25, 50] isn't lost; walking clockwise now skips C and lands on D. Only C's keys move.

### 3.6 Why it works
A key's owner depends only on the key's position and the next server clockwise. A membership change can only affect keys in the stretch next to the changed server → **~K/N keys move**, and only to/from that server.

**Trade-off.** Lookup is a binary search over sorted positions, `O(log N)`, versus `O(1)` for modulo. Negligible. All routers must agree on the ring (same hash, same membership).

---

## 4. How big is the ring?

**The ring size is not a tuning choice. It's the output range of the hash function.**

| System | Hash | Ring range |
|---|---|---|
| Client libs (e.g. ketama for Memcached) | 32-bit | 0 … 2³²-1 (~4.29 billion) |
| Cassandra | Murmur3 (64-bit) | -2⁶³ … 2⁶³-1 |
| Older Dynamo-style | MD5 (128-bit) | 0 … 2¹²⁸-1 |

The 0-100 ring was a toy. In interviews say "hash space 0 to 2³²-1".

- **Independent of server count.** If it depended on N (`% N`) we'd be back to modulo. Fixed forever.
- **Why huge:** few collisions, fine granularity for many virtual nodes, good spread.
- **Never store 4 billion slots.** The ring is a concept. In memory you keep only a **sorted list** of `position → server`. Lookup: hash the key, binary search for the first position ≥ hash, wrap to the first entry if you run off the end.

| Detail | Note |
|---|---|
| Hash function | Fast and well-spread, not secure. Murmur3 / xxHash. |
| Collisions | Rare; break ties deterministically (e.g. by name) |
| Wrap-around | The last server's range continues past max to 0 |
| Fixed-slot alternative | Redis Cluster: `CRC16(key) % 16384` slots assigned to nodes (see §8) |

```go
type Ring struct {
    vnodes int
    keys   []uint32          // sorted vnode positions
    owner  map[uint32]string // position -> physical node
}

func (r *Ring) Add(node string) {
    for i := 0; i < r.vnodes; i++ {
        pos := hash32(fmt.Sprintf("%s#%d", node, i))
        r.owner[pos] = node
        r.keys = append(r.keys, pos)
    }
    sort.Slice(r.keys, func(a, b int) bool { return r.keys[a] < r.keys[b] })
}

func (r *Ring) Get(key string) string {
    h := hash32(key)
    i := sort.Search(len(r.keys), func(i int) bool { return r.keys[i] >= h })
    if i == len(r.keys) { // wrapped past the last position
        i = 0
    }
    return r.owner[r.keys[i]]
}
```

(Removal = delete that node's positions. Real code also guards against collisions. This snippet is not compiled/tested.)

---

## 5. Weakness of the plain ring → virtual nodes

### 5.1 Two problems with one point per server
Simulation: 4 servers, 1 point each, 100,000 keys.

| Server | Keys owned |
|---|---|
| A | 31,107 |
| B | **10,549** |
| C | 30,457 |
| D | 27,887 |

1. **Uneven load.** Positions are random, so arcs differ wildly (ideal: 25,000 each).
2. **Failure dumps everything on one neighbour.** When C died, all 30,457 of its keys went to B (B ≈ 41,000, ~4x its previous load). B may crash too: **cascading failure**.

### 5.2 The fix: many points per server
Hash several variations of the server name instead of one:

```
hash("A#0") → 12     hash("A#1") → 530    hash("A#2") → 77 ...
hash("B#0") → 301    hash("B#1") → 9      hash("B#2") → 640 ...
```

Each point is a **virtual node (vnode)**. Points of one server are scattered around the ring, interleaved with other servers' points. Lookup is unchanged: next point clockwise → read its owner → physical server.

### 5.3 How vnodes are actually created
**A vnode is just an extra row in the sorted list `position → physical server`.** There's no separate machine or software.

```
for i in 0..V-1:
    position = hash(server + "#" + i)
    ring.add(position → server)
```

Example with V = 3, sorted:

| Position | Owner |
|---|---|
| 9 | B |
| 12 | A |
| 77 | A |
| 301 | B |
| 530 | A |
| 640 | B |

- **How do points "belong" to one physical server?** *You write the owner into the row when you create it.* `hash("A#1")` has no mathematical link to `"A"`; it only gives a random position. The link is the label stored next to it.
- `"A#1"` is never used again after computing the position. It's just a way to get several different positions from one name (hashing `"A"` alone always gives one number).
- **Size of a vnode:** none of its own. Each owns the stretch just before its position back to the previous point (of any server). Position 77 (A) owns (12, 77]; 301 (B) owns (77, 301]. Lengths are random; a server's share is the **sum** of its stretches, which averages out as the count grows.
- **Data:** each physical server holds one combined dataset: all keys in any of its stretches.
- **Remove a server:** delete all its rows. Each stretch falls to whoever is next clockwise, which are *different* servers.

### 5.4 Results (same simulation, 100 vnodes each)

| Server | 1 point | 100 vnodes |
|---|---|---|
| A | 31,107 | 24,748 |
| B | 10,549 | 24,565 |
| C | 30,457 | 23,704 |
| D | 27,887 | 26,983 |

- **C dies:** its keys went to A: 7,579, B: 9,747, D: 6,378. Spread across all survivors, no one hammered.
- **Add E:** 14.7% of keys moved (ideal ≈ 1/5), taking a bit from every server instead of one neighbour.

### 5.5 How many vnodes?
It's a config value, not computed.

| Choice | Effect |
|---|---|
| More (e.g. 256) | Better balance, failures spread wider; bigger ring list, more small ranges to move |
| Fewer (e.g. 16) | Smaller metadata, simpler streaming; lumpier balance |
| Different per server | Bigger machine gets more vnodes → proportionally more keys (**weighting**) |

Typical: ~100-256. Cassandra defaults to 16 tokens per node in recent versions (older: 256). Balance improves roughly with `√v`, so returns diminish.

**Say it precisely:** *vnodes fix **structural** imbalance (uneven key distribution). They do not fix **workload** imbalance (hot keys).*

---

## 6. How it works in the real world

### 6.1 Three different things (don't mix them up)

| Thing | What | Example |
|---|---|---|
| **Shard key / partition key** | Field you *chose* to distribute by; comes from your data | `user_id = 1001` |
| **Position / token** | Hash of the key = where it sits on the ring. Computed, not chosen | `hash("1001") = 2158533845` |
| **Server tokens** | Hash positions of servers/vnodes; they *are* the ring | `hash("A#1") = 530` |

You pick the shard key at schema design. The system hashes it on every read/write.

### 6.2 What is stored where
- **Data:** each server stores records on its own disk, indexed by the original key. The hashed position is usually recomputed, not stored per record.
- **The ring (token map):** a tiny sorted list. 100 servers x 256 vnodes ≈ 25,600 rows. Anyone who routes requests keeps a copy in memory.

| Style | Who holds the ring | Example |
|---|---|---|
| Every node | Any node receives a request and forwards to the owner | Cassandra, DynamoDB internals |
| Client | Client library hashes and talks directly to the owner | Memcached (ketama), smart clients |
| Proxy / router | Stateless routing tier | Twemproxy, Vitess `vtgate`, mongos |

### 6.3 Keeping the ring in sync
1. **Gossip (decentralized):** nodes exchange "who's alive, what tokens" with random peers (Cassandra). Converges in seconds, no central point of failure.
2. **Coordination service:** ring stored in etcd/ZooKeeper; clients/routers read and watch it.
3. **Static config / service discovery:** clients rebuild the ring from the server list.

### 6.4 A request end to end (Cassandra-style)
1. Client sends `GET user 1001` to **any** node (the coordinator).
2. It hashes `1001` → token.
3. Finds the next token clockwise (plus R-1 more distinct servers) in its in-memory ring.
4. Forwards to those servers, returns the data.

With a smart client, steps 2-3 happen in the client.

### 6.5 Adding a server in real life
1. New server picks its vnode tokens and announces itself.
2. Ring updates (gossip / etcd).
3. It **streams the data** for its stretches from the previous owners. This is the only real data movement.
4. When done it starts serving; old owners delete what they no longer own.

A request with a stale ring gets forwarded or answered "not mine, try X" (Redis `MOVED`). Nothing is lost.

---

## 7. Replication on the ring (surviving failures)

**Problem.** If each key lives on one server and it dies, the data is gone until restored. The ring only says who the *new* owner would be.

**Fix.** Replication factor **R** (usually 3): store a key on its owner and the next R-1 servers clockwise (the **preference list**).

Servers A(16), B(47), D(58), C(88), R = 3, key `user_1001` at 45:

```
47 (B) -> copy 1 (primary)
58 (D) -> copy 2
88 (C) -> copy 3
```

**Rule: R distinct physical servers.** With vnodes, the next points clockwise may belong to the same machine. Skip points whose server is already in the list until you have R different servers (and ideally spread across racks/AZs), or one machine failure kills two copies.

**When B dies:**
1. Reads for `user_1001` go to D or C, which already hold the data.
2. **No data moves** and nothing is lost.
3. Writes go to survivors; B catches up when back (hinted handoff / repair).
4. Only if B is gone **permanently** do you stream data to a replacement to restore 3 copies.

| | No replication | R = 3 |
|---|---|---|
| Node dies | Its keys unavailable/lost | Still served by 2 other servers |
| Cost | 1x storage | 3x storage, more write traffic |

**Consistency (one line):** reads/writes can require a quorum (2 of 3). Details in CAP (topic 11).

**Key point:** failures are handled by **replication**, not by rehashing. Data moves only on **planned** membership change (add capacity, permanently replace a node), and even then only a bounded fraction. For a *temporary* outage don't rebalance at once; the node often returns.

---

## 8. Hot keys (the ring can't fix these)

Consistent hashing spreads **keys** evenly, not **traffic**. A Taylor Swift event key can get 100x the reads of the rest; its owner melts regardless of vnodes.

| Fix | How | Trade-off |
|---|---|---|
| **Replicas serve reads** | The copies share the hot key's reads; add more replicas for hot keys. **Most common.** | More storage, slight staleness |
| **Local cache / CDN in front** | Absorb hot reads before the ring | Staleness, invalidation |
| **Key salting** | Store as `taylor-swift-0 … taylor-swift-9`, each hashes to a different server; reads pick a random suffix | Writes update all copies; only for known hot keys |
| **Adaptive rebalancing** | Monitor load, move hot ranges off overloaded nodes (DynamoDB does this) | Operationally complex |
| **Bounded-load hashing** | Cap each server at `c x average`; overflow spills to the next server | Placement slightly non-deterministic |

Salting: without it, `hash("taylor-swift")` → one server takes 100%. With 10 salts, `hash("taylor-swift-3")` etc. → ~10% each. Good for reads; for write counters each salt holds a partial count and you sum on read.

Connects to Sharding §6.1 and Caching hot keys.

---

## 9. Where it's used, and the alternative

| System | Distribution | Notes |
|---|---|---|
| **Cassandra** | Murmur3 token ring + vnodes | Replicas on next R distinct nodes |
| **DynamoDB** | Consistent hashing for partition placement | Auto split/merge, adaptive capacity |
| **CDNs / load balancers** | Hash URL/client to an edge/backend | Same URL hits same cache |
| **Memcached clients** | Client-side ring (ketama) | Adding a node invalidates only ~1/N |
| **Brokers / sticky routing** | Key → partition/consumer | Per-user state affinity |
| **Redis Cluster** | **Not a ring**: 16384 fixed slots, `CRC16(key) % 16384`, slot ranges per node | Rebalance = migrate slots (`MOVED`/`ASK`) |

**Ring + vnodes vs fixed slots (real trade-off):**

| | Ring + vnodes | Fixed slots / logical shards |
|---|---|---|
| Rebalance unit | Arbitrary ranges, automatic | Whole slots, explicit |
| Coordination | Gossip, decentralized | Needs an agreed slot map |
| Predictability | Probabilistic balance | Exact, easy to reason about |
| Typical | Dynamo-style stores | Redis, Vitess, many sharded SQL setups |

**Alternatives (one sentence each):** *rendezvous / HRW* (each key picks the node with the highest `hash(key, node)`; no ring, `O(N)` lookup, good for small N); *jump consistent hash* (tiny, perfectly balanced, but servers only addable/removable at the end); *Maglev* (table-based, load balancers).

Kleppmann (DDIA): the term is used loosely; many systems that say "consistent hashing" use fixed-range hash partitioning. The principle is **minimize movement on rebalance**.

---

## 10. When to bring it up in an interview

- **Usually name-drop:** using DynamoDB/Cassandra/Redis? "It partitions by consistent hashing under the hood." Don't derive it.
- **Go deep** when designing infrastructure: **distributed cache** (topic 34), distributed DB / KV store, distributed message broker, LB with affinity.
- Deep-dive checklist:
  1. Why it beats modulo (movement on change).
  2. How vnodes balance load.
  3. Handling node add / failure.
  4. Hot spots: replication and key salting (not vnodes).
  5. Relationship to replication for fault tolerance.

### Script
1. **Need:** "Cache is 2TB, more than one node, and we autoscale. Need a key → node mapping that survives membership change."
2. **Why not modulo:** "`hash % N` reshuffles ~all keys when N changes: a miss storm on the DB."
3. **Ring:** "Hash nodes and keys onto a 2³² ring; a key goes to the next node clockwise. Add/remove moves ~1/N of keys."
4. **Vnodes:** "~200 per server, so load is even and a failed node's keys spread over all survivors."
5. **Replication:** "Each key also lives on the next 2 distinct nodes clockwise (RF=3); a node loss needs no immediate data movement."
6. **Hot keys:** "The ring balances keys, not traffic. Celebrity keys get replicated reads or salting, plus a local cache."

**End with the trade-off:** "Minimal data movement and decentralized routing, at the cost of a more complex lookup/membership and no help for hot keys."

---

## 11. Worked example: distributed cache

| Concern | Decision |
|---|---|
| Need | 5TB working set, ~1M reads/s: many nodes, elastic |
| Routing | Smart client or proxy holds the ring; `hash(key)` → node |
| Hash | Murmur3/xxHash, 2³² space |
| Balance | ~200 vnodes/node; weight by node RAM |
| Scale out | Add node: ~1/N keys remapped, they miss once and refill |
| Node failure | Remove its vnodes; keys spread to survivors; misses refill from DB (throttle with request coalescing) |
| Replication | Optional (RF=2) to avoid cold misses on failure |
| Hot key | Local in-process cache + replicated reads |
| Membership | Gossip or etcd; clients refresh the ring on failure/redirect |

---

## 12. Interview cheat sheet

1. `hash % N` fails because **N is in the formula**: change N → ~all keys move (~`N/(N+1)`).
2. Ring: hash nodes and keys onto the same fixed circle; owner = first node clockwise. Add/remove touches only the neighbour's stretch (~`K/N`).
3. Ring size = hash output range (2³²). Independent of server count. Stored as a sorted list, lookup `O(log N)`.
4. **Vnodes** = many rows per server (`hash(server#i) → server`) → even load, failure spreads over all survivors, weighting possible.
5. Vnodes fix **structural** imbalance; **replicas, salting, caches** fix **hot-key** imbalance.
6. Shard key ≠ position. Shard key is your field; position is its hash; the ring is the servers' hashes.
7. Fault tolerance = **replication** on next R *distinct* nodes, not rehashing.
8. Data moves only on planned membership change; bounded fraction.
9. Ring held by every node / client / router; synced by gossip or etcd.
10. Redis Cluster uses **16384 fixed slots**: know the trade-off.
11. Usually name-drop; go deep only for cache / KV store / broker design.

---

## 13. Self-test

1. Where does the key come from, and what are the roles of the hash function and `%`?
2. Why does `hash(key) % N` hurt when N goes 3 → 4? Roughly what fraction moves?
3. Why does a key's ring position not depend on how many servers exist?
4. Describe the lookup on a ring. What if the hash is larger than every server position?
5. Servers at A(1), B(16), C(40): where do keys at 5, 16, 30, 45 go?
6. Who decides the ring size, and why doesn't it depend on server count?
7. One-point-per-server ring: a server dies. Who absorbs its load and why is that dangerous? How do vnodes fix it?
8. How is a vnode created, and what makes it "belong" to a physical server?
9. How would you give a server with 2x RAM a fair share?
10. Shard key vs position vs server token: define each.
11. Ring with R = 3: why must copies be on distinct physical servers? Does a node failure force a reshuffle?
12. Why don't vnodes help a celebrity key? Give two fixes and the cost of salting.
13. Ring vs Redis's 16384 slots: pick one for a new cache cluster and justify.
14. "Design a distributed cache": where does consistent hashing appear? Say it in 60 seconds.
