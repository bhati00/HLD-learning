# 14 — Dealing with Contention

Spine: Hello Interview's [Dealing with Contention](https://www.hellointerview.com/learn/system-design/patterns/dealing-with-contention) (the body is Premium; only the outline is public: *the race condition → conditional writes → pessimistic locking → optimistic concurrency control → isolation levels → distributed locks → choosing an approach → interview signals → deep dives on deadlocks, the ABA problem, and performance under heavy demand*). Everything below follows that outline; the depth is standard industry knowledge. Figures marked *(approx)* are ballparks.

Shape per step: Problem, Mechanism, Trade-off, When, Anchor.

---

## 0. The one idea

**Contention = many requests fighting over the same piece of data at the same time. The bug is never "two writes happened". The bug is "two requests both *looked* at the data, both *decided* based on what they saw, and both acted, even though only one of them should have won."**

Picture a single cookie left in the jar. You and your sister both peek in, both see one cookie, both think "mine", and both reach in. One hand grabs the cookie, the other grabs air (or, in a database, grabs a *second* cookie that doesn't exist). The fix is never "look faster". The fix is to make **look + decide + grab** one indivisible move, or to make one of you wait, or to make the loser notice and back off.

Every technique in this note is one of those three ideas:

1. **Make check-and-update atomic** (conditional writes).
2. **Make the second person wait** (pessimistic locks, distributed locks).
3. **Let both try, and make the loser notice and retry** (optimistic concurrency, isolation levels with conflict detection).

Interview framing: *"Two buyers can race for the last seat. I'll make the reservation a single conditional update so the database decides the winner, and the loser gets a clean 'sold out'."*

---

## 1. The race condition (the story)

One seat left for a concert. Alice and Bob both click "Buy" in the same millisecond. The naive code is:

```sql
SELECT available_seats FROM concerts WHERE concert_id = 'weeknd_tour';   -- app checks > 0
UPDATE concerts SET available_seats = available_seats - 1 WHERE concert_id = 'weeknd_tour';
```

Timeline:

| Time | Alice | Bob | `available_seats` |
|---|---|---|---|
| t1 | reads 1 | | 1 |
| t2 | | reads 1 | 1 |
| t3 | "1 > 0, sell it" | "1 > 0, sell it" | 1 |
| t4 | UPDATE (-1) | | 0 |
| t5 | | UPDATE (-1) | **-1** |

Both cards are charged, both confirmation emails go out, two people turn up for Row 5, Seat 12.

The name for this is **check-then-act** (or **read-modify-write**) race: there's a *gap* between the read and the write, and the world can change inside that gap. The classic flavours:

- **Lost update:** two requests read balance = 100, one adds 10, one adds 20, both write; final is 110 or 120 instead of 130.
- **Double booking / oversell:** the concert case above.
- **Write skew:** two requests read overlapping data, each updates a *different* row, and together they break a rule (two doctors both go off-call because each saw the other still on-call).

**Important:** more servers make this *worse*, but one server doesn't save you. Even a single app server with multiple threads has the same gap. And you can't fix it with an `if` in app code, because the gap is *between* your `if` and the write.

---

## 2. Solutions on a single database

Start here. In an interview, most contention problems are solved at this level and you only escalate when the data is split across machines.

### 2.1 Conditional writes (the first thing to reach for)

**Problem.** The gap between read and write.

**Mechanism.** Delete the gap. Push the check *into* the write so the database does check-and-update as one atomic step:

```sql
UPDATE concerts
SET available_seats = available_seats - 1
WHERE concert_id = 'weeknd_tour'
  AND available_seats > 0;
-- rows affected = 1 → you got the seat.  rows affected = 0 → sold out.
```

The database takes a row lock for the duration of the single statement, so Alice's statement fully finishes before Bob's begins. Bob's `WHERE available_seats > 0` is now evaluated against 0 and matches nothing. No explicit lock in your code, no retry loop.

Other flavours of the same idea:
- **Constraints:** `CHECK (available_seats >= 0)`, `UNIQUE (concert_id, seat_id)`. The DB rejects the second writer. A unique constraint is the cleanest way to say "only one booking per seat".
- **Compare-and-set in NoSQL:** DynamoDB `ConditionExpression`, Redis `SET key val NX`, Cassandra lightweight transactions (`IF NOT EXISTS`), MongoDB `findOneAndUpdate` with a filter.
- **Atomic increments** (`INCR`, `UPDATE x = x + 1`) instead of read-then-write.

**Trade-off.** Works only when the rule fits in one statement on one row (or a few rows in one DB). Doesn't help when the decision needs app logic between read and write, or spans several rows/services.

**When.** Counters, inventory, "first one wins" claims, unique usernames. **Default answer.**

**Anchor.** `UPDATE ... WHERE qty > 0`, DynamoDB conditional writes, Redis `SETNX`.

### 2.2 Pessimistic locking ("assume a fight, so take the lock first")

**Problem.** The decision needs several steps (read a few rows, run business logic, write a few rows), so one conditional statement isn't enough.

**Mechanism.** Lock the rows when you *read* them so nobody else can touch them until you're done:

```sql
BEGIN;
SELECT * FROM seats WHERE seat_id = 12 FOR UPDATE;   -- Bob's identical query now WAITS here
-- ...check it, run logic...
UPDATE seats SET status = 'sold', buyer = 'alice' WHERE seat_id = 12;
COMMIT;                                              -- lock released, Bob proceeds, sees 'sold'
```

Think of it as taking the bathroom key from the hook. Anyone else wanting in has to wait for the key to come back.

Useful variants: `FOR UPDATE NOWAIT` (fail immediately instead of waiting), `FOR UPDATE SKIP LOCKED` (skip rows someone else holds; perfect for job queues: "give me any unclaimed job"), `FOR SHARE` (many readers, no writers).

**Common failure modes** (these are what interviewers poke at):
- **Deadlock.** Alice locks seat A then wants B; Bob locks B then wants A. Both wait forever. DBs detect it and kill one transaction. Prevent it by always locking in a **consistent order** (e.g. sorted by ID), keeping transactions short, and using lock timeouts.
- **Holding locks too long.** Never keep a lock across a slow thing (payment API call, user "think time", an HTTP request). Everyone else queues behind it and throughput collapses. A lock held while the user decides whether to pay is how a site dies during an on-sale.
- **Lock scope too wide.** Locking a whole table or a whole concert when you only need one seat serializes everyone. Lock the narrowest row possible.
- **Forgotten release.** A crash mid-transaction. For DB row locks the DB releases on connection drop; for hand-rolled locks you need a TTL (see section 3).

**Trade-off.** Correct and simple to reason about, but waiting costs throughput and latency, and you can deadlock. Under *high* contention everyone queues on one row, so that row's throughput is limited to roughly 1 / (transaction time).

**When.** Contention is frequent, conflicts are expensive to retry, or the transaction touches multiple rows. Payment/bank transfer.

**Anchor.** `SELECT ... FOR UPDATE` in Postgres/MySQL.

### 2.3 Optimistic concurrency control (OCC) ("assume no fight, check at the end")

**Problem.** Locking makes everyone wait even when 99% of the time nobody conflicts.

**Mechanism.** Don't lock. Read the row *along with a version number*, do your work, then write back **only if the version hasn't changed**:

```sql
SELECT seats_left, version FROM concerts WHERE concert_id = 'x';   -- got (1, version=7)
-- ...do work...
UPDATE concerts
SET seats_left = seats_left - 1, version = version + 1
WHERE concert_id = 'x' AND version = 7;
-- rows affected = 1 → we won.   rows affected = 0 → someone changed it; re-read and retry (or give up).
```

It's like a Google Doc "someone else edited this, reload" warning. You don't block anyone; the *loser* finds out at commit time.

Version can be an integer counter, a timestamp, or an ETag/hash of the row. HTTP `If-Match` + ETag is the same idea over an API.

**Trade-off.** No waiting and no deadlocks, so great throughput when conflicts are rare. But when conflicts are common, most attempts fail and retry; wasted work, and under heavy load you get **retry storms** (add backoff + jitter, cap the retries). Also the work you did before the failed commit is thrown away, so don't use it when that work has side effects (charging a card).

**When.** Read-heavy, low-contention, multi-step edits (profile updates, document editing, shopping-cart edits, wiki pages).

**Anchor.** `version` column (JPA `@Version`), DynamoDB conditional write on a version attribute, HTTP ETags.

Note that 2.1 is really a special case of OCC where the "version" is the value itself (`seats > 0`). This leads to the ABA problem, in section 6.

### 2.4 Isolation levels (let the database do it for you)

**Problem.** Instead of hand-writing locks or versions, you can ask the database to make concurrent transactions behave *as if* they'd run one after another.

**Mechanism.** Isolation level is the dial for "how much of other people's in-flight work can I see or be affected by":

| Level | What it prevents | What can still go wrong |
|---|---|---|
| **Read committed** (Postgres/Oracle default) | Reading uncommitted ("dirty") data | Non-repeatable reads, lost updates on read-modify-write, write skew |
| **Repeatable read / snapshot** (MySQL default) | Your reads stay stable during the transaction | Write skew; (Postgres aborts a concurrent write to the same row; MySQL may not) |
| **Serializable** | Everything: outcome equals some one-at-a-time order | Cost: more aborts/blocking; you must **retry** failed transactions |

Serializable is the "just make it correct" button (Postgres uses SSI: it runs optimistically and aborts a transaction with a serialization error if it detects a dangerous conflict; others use locks). The big gotcha: **it doesn't remove retries, it moves them**. Your code must catch the serialization failure and re-run the transaction.

**Trade-off.** Strongest guarantee with the least custom code, but lower throughput, more aborts, and it only protects what happens inside **one database**.

**When.** Rules spanning multiple rows where write skew is a risk (on-call scheduling, "at most N active bookings per user"), and you can afford the throughput hit. In interviews, naming "serializable, with retries" and its cost is enough; don't recite all four levels.

**Anchor.** Postgres `SERIALIZABLE`, MySQL `REPEATABLE READ`, `SET TRANSACTION ISOLATION LEVEL`.

---

## 3. Solutions across multiple machines

Everything in section 2 relied on one database being the referee. When the data being fought over lives on **different shards or different services** (move money from an account on shard 1 to one on shard 2; reserve a seat in the Inventory service and charge in the Payment service), no single DB can make the whole thing atomic.

### 3.1 Distributed transactions: two-phase commit (2PC)

**Mechanism.** A coordinator asks every participant **"can you commit?"** (prepare, each locks its data and promises). If all say yes, it sends **"commit"**; if anyone says no, **"abort"**.

**Trade-off.** Gives atomicity across nodes, but it's **blocking** (locks held during the whole dance; a coordinator crash can leave participants stuck holding locks), slow, and a poor fit across independent services. Use it inside one system that supports it (Spanner, CockroachDB, XA between DBs), avoid designing your own.

### 3.2 Sagas (the usual microservice answer)

**Mechanism.** Break the big transaction into local steps, each with a **compensating action**: reserve seat → charge card → issue ticket. If charging fails, run "release seat". No global lock; consistency is eventual, and each step must be idempotent. (Full treatment in topic 17, Multi-step processes.)

### 3.3 Distributed locks

**Problem.** Many app servers, one shared resource, no shared database lock to lean on (or you want to avoid long DB transactions).

**Mechanism.** A lock stored in a shared system everybody can reach. Typical Redis version:

```
SET lock:seat:12 <unique-token> NX PX 30000     -- NX: only if absent.  PX: auto-expire in 30s
... do the work ...
release only if the stored value == my token    -- (Lua script, so check+delete is atomic)
```

Pieces you must get right:
- **TTL (lease).** If the holder crashes, the lock expires on its own. Without it, one crash locks the seat forever.
- **Unique token.** So you only release *your* lock, never one that expired and was re-taken by someone else.
- **The GC-pause / expired-lease problem.** Alice gets the lock, then freezes (GC pause, slow network) past the TTL. The lock expires, Bob gets it, then Alice wakes up and *still thinks she holds it*. Two writers again. The real fix is a **fencing token**: each lock grant carries a monotonically increasing number, and the *resource* (DB) rejects any write with a token lower than one it has already seen. A distributed lock alone is **never** enough for correctness without the protected resource also checking.
- **Where to store it.** Single Redis (simple, fast, but if it fails over you can lose the lock; accept it only for "efficiency" locks), Redlock across several Redis nodes (controversial for correctness-critical use), or a consensus store like **ZooKeeper/etcd** (proper leases, fencing, session-bound locks; slower).
- **Efficiency vs correctness locks.** If the lock only prevents duplicate *work* (two workers both sending the same email), a Redis lock is fine. If it protects *money or inventory*, back it with a DB constraint or fencing token.

**Trade-off.** Flexible and works across services, but adds a network hop, a new failure point, lease-timing bugs, and more code. Locks held across network calls are fragile.

**When.** Cross-service coordination, leader election, "only one worker processes this job", rate-limiting a shared resource. Prefer a DB conditional write whenever the data already lives in one DB.

**Anchor.** Redis `SET NX PX`, Redlock, ZooKeeper/etcd, Postgres advisory locks (`pg_advisory_lock`).

### 3.4 The reservation pattern (a workhorse for bookings)

Locking for the whole checkout (minutes!) is terrible, so don't. Instead model it as a short-lived state:

```
available  --reserve (conditional write)-->  reserved(user, expires_at)  --payment succeeds-->  sold
                                                   |
                                          TTL expires / payment fails
                                                   v
                                               available
```

The *reserve* step is a single conditional update (`WHERE status = 'available'`), so only one buyer gets the hold. The hold times out by itself (Redis TTL, or a sweeper job, or `expires_at` checked on read). Nobody holds a lock while a human types a credit card number. This is how Ticketmaster-style seat holds work.

### 3.5 Serialize through a queue (single writer per key)

Another way to remove contention is to remove concurrency: route all requests for the same resource through one **partitioned queue** (partition key = `concert_id`/`item_id`) with one consumer per partition. Requests for one item are processed strictly one at a time, in order, with no locks. Good for hot, high-volume items (flash sale on one SKU, an auction). The cost: async responses (the user gets "accepted" and a result later), and a hot partition is a throughput ceiling.

---

## 4. Choosing the right approach

Ask these questions in order:

1. **Is it one row / one DB, with a simple rule?** → **Conditional write** (atomic `UPDATE ... WHERE`, unique constraint). Done.
2. **Multi-step logic on one DB?**
   - Conflicts **frequent or expensive to retry** → **pessimistic lock** (`FOR UPDATE`), with short transactions and ordered locking.
   - Conflicts **rare** → **optimistic** (version column + retry).
   - Rule touches many rows and write skew is a risk → **serializable isolation** with retries.
3. **Spans several shards or services?**
   - Need all-or-nothing in one system that supports it → **2PC / distributed SQL** (Spanner, Cockroach).
   - Independent services → **saga** with compensations.
   - Need mutual exclusion on a shared resource → **distributed lock + fencing token** (or a DB constraint as the real referee).
4. **User-facing hold that takes minutes?** → **Reservation with TTL**, never a long lock.
5. **One extremely hot item?** → **Queue per key** / shard or split the hot resource (section 6.3).

| Approach | Waits? | Retries? | Scope | Best when |
|---|---|---|---|---|
| Conditional write | No | No | 1 row/DB | Simple rule, **default** |
| Pessimistic lock | Yes | No | 1 DB | High conflict, multi-step |
| Optimistic (version) | No | Yes | 1 DB (or API) | Low conflict, multi-step |
| Serializable | Some | Yes | 1 DB | Many-row invariants |
| 2PC | Yes | No | Multi-node, one system | Strong atomicity, accept the cost |
| Saga | No | Compensate | Multi-service | Microservices, eventual consistency |
| Distributed lock | Yes | Maybe | Cross-service | Cross-service mutual exclusion |

---

## 5. When to use it (and when not to)

**Recognition signals (say "contention" out loud when you hear):**
- "Only one winner": last ticket, last item, one driver per ride, one bidder wins.
- "Never oversell / never double-book / never go negative."
- Many users hitting the **same** record (hot item, auction, counter).
- Money or inventory moving between accounts.
- "What if two requests come in at the same time?" from the interviewer.
- Multiple workers could claim the same job.

**Common interview scenarios:** Ticketmaster (seats), flash sale / inventory, online auction (highest bid), payment system / bank transfer, ride matching (Uber: one driver, one ride), job scheduler (one worker per job), unique username/URL alias (Bitly custom alias), rate limiter counters, hotel/Airbnb booking.

**When NOT to overcomplicate:**
- **Low traffic.** If conflicts are practically impossible, a single `UPDATE ... WHERE` or a unique constraint is plenty. Don't draw Redlock and ZooKeeper for 10 requests/minute.
- **Data nobody fights over** (each user edits only their own row).
- **Commutative operations** (counters, likes, set-add) need no locks. Use atomic increments or CRDT-style merges.
- **Eventual consistency is fine** (view counts): skip locking, use batching/aggregation (topic 13).
- Don't reach for a distributed lock when the data is in one DB. The DB can do it better.

---

## 6. Common deep dives

### 6.1 "How do you prevent deadlocks with pessimistic locking?"

**Problem.** Circular wait: A holds X wants Y; B holds Y wants X.

**Answers:**
- **Lock ordering.** Everyone acquires locks in the same global order (sort IDs ascending). For a transfer from account 7 to 3, lock 3 first, then 7. Circular waits become impossible.
- **Lock everything up front** in one statement (`SELECT ... WHERE id IN (3,7) ORDER BY id FOR UPDATE`) rather than one at a time.
- **Short transactions;** no network or user waits inside a lock.
- **Timeouts and `NOWAIT`** so a stuck waiter gives up and retries rather than hanging.
- **Deadlock detection:** databases spot cycles and abort a victim; your code must catch that error and retry.
- **Avoid multi-row locking** altogether if you can: conditional writes or optimistic checks don't deadlock.

### 6.2 "How do you handle the ABA problem with optimistic concurrency?"

**Problem.** OCC checks "has it changed?" by comparing a value. If the value changed and then changed **back**, the check passes even though things happened in between. Stock goes 5 → 4 → 5 (a sale then a restock), your "if still 5" check succeeds although the world moved on. Harmless for pure counters, dangerous when the intermediate state mattered (a record was deleted and re-created, ownership changed A → B → A).

**Fix.** Compare a **monotonically increasing version** (or `updated_at` + a counter, or a content hash/ETag), not the business value itself. Every write increments it, so "5, v7" and "5, v9" are different. DynamoDB/etc.: condition on a `version` attribute. Distributed locks: fencing tokens serve the same purpose.

### 6.3 "What about performance when everyone wants the same resource?"

**Problem.** A hot item (the last PS5, a Taylor Swift ticket, a viral auction) makes one row the whole world's bottleneck. Locks queue up, OCC retries pile up, throughput of that row is capped around 1 / (tx time).

**Answers (use as many as fit):**
- **Shrink the critical section.** Do the slow work (validation, payment) *outside* the lock; hold the lock only for the tiny reserve step.
- **Fail fast.** Reject with "sold out" immediately once the count hits zero (check a cached/approximate counter first), so losers don't queue on the DB at all.
- **Serialize via a queue per key** (3.5): one consumer processes a hot item's requests in order, no lock fighting.
- **Split the resource.** Divide 10,000 tickets into 100 buckets of 100 (`item#0..99`), spread requests randomly, and fall back to other buckets when one is empty. Throughput scales ~100x; the price is that "exactly how many are left" becomes a sum, and the last few units need a careful final-allocation step.
- **Virtual waiting room / rate-limit entry** so only a controlled number of users reach checkout at once (Ticketmaster queue).
- **Move the hot counter to Redis** (atomic `DECR`, single-threaded, 100K+ ops/s *(approx)*) as a gatekeeper, with the DB as the durable record.
- **Prefer commutative ops** where possible so ordering doesn't matter.
- **Backoff with jitter** on retries to avoid a thundering herd.

State the trade-off: **you trade strict, instant global accuracy for throughput.**

---

## 7. Interview script

1. **Name the race:** "Two users can read 'available' at once and both buy. That's a check-then-act race."
2. **Simplest fix first:** "I'll make the claim a single conditional update, `UPDATE seats SET status='reserved' WHERE id=? AND status='available'`, and treat 0 rows affected as 'already taken'. The DB is the referee."
3. **Escalate only if needed:** "If the booking spans several rows, I'd use `SELECT FOR UPDATE` with consistent lock ordering, or a version column with retry if conflicts are rare."
4. **Don't lock across the human:** "Checkout takes minutes, so the seat gets a reservation with a 10-minute TTL, not a held lock. If payment fails or the TTL expires, it returns to the pool."
5. **Across services:** "Inventory and payments are separate services, so a saga: reserve, charge, confirm, with compensation (release) on failure, all idempotent. If I need a distributed lock, it's a lease with a fencing token, and the DB still enforces the invariant."
6. **Hot item:** "For a flash sale on one SKU, I'd gate with a Redis atomic decrement, queue the winners, and shard the stock across buckets."
7. **Close with trade-offs:** "Optimistic is faster when conflicts are rare but retries explode when they're not; pessimistic is safer under heavy conflict but serializes throughput and can deadlock."

---

## 8. Worked example: Ticketmaster seat booking

| Concern | Decision |
|---|---|
| Invariant | A seat is sold to at most one person |
| Claim step | `UPDATE seats SET status='reserved', user=?, expires_at=now()+10m WHERE seat_id=? AND (status='available' OR expires_at < now())`; rows affected tells you who won. A unique constraint on `(event_id, seat_id)` in the `tickets` table is the final safety net |
| Hold | 10-minute reservation (DB `expires_at`, or Redis key with TTL). No lock held while the user types a card |
| Payment | Payment provider call happens **outside** any DB lock. On success, `UPDATE ... SET status='sold' WHERE status='reserved' AND user=?` |
| Failure | Payment fails or the user wanders off, TTL lapses, seat goes back to available. A sweeper job cleans expired holds |
| Hot event | Virtual waiting room throttles how many users reach seat selection; seat map reads served from cache (stale OK), but the **claim always hits the primary** |
| Multi-seat orders | Lock/claim seats in sorted order to avoid deadlock, all in one transaction, or all-or-nothing via a single statement `WHERE seat_id IN (...) AND status='available'` and verify rows affected = N |
| Cross-service | Saga across Booking, Payment, Email, idempotency key per order |
| Consistency | Seat availability display is eventually consistent; **the claim** is strongly consistent |

---

## 9. Interview cheat sheet

1. **Contention** = concurrent check-then-act on shared data. The bug is the gap between read and write.
2. **First tool: conditional write** (`UPDATE ... WHERE cond`, unique constraint, DynamoDB condition, Redis `NX`). Atomic, no lock code, no retries.
3. **Pessimistic** (`SELECT FOR UPDATE`): wait for the lock. Good under heavy conflict. Risks: deadlock, long-held locks, throughput cap.
4. **Optimistic** (version column + retry): no waiting. Good when conflicts are rare. Risks: retry storms, wasted work.
5. **Isolation levels:** serializable makes concurrent look sequential but you must retry aborted transactions; only works within one DB.
6. **Multi-node:** 2PC (blocking, rarely hand-rolled), sagas (compensations), or distributed locks.
7. **Distributed lock = lease + unique token + fencing token.** Redis is fine for efficiency locks; for money/inventory, the resource itself must enforce correctness.
8. **Never hold a lock across a slow or human step.** Use a reservation with a TTL.
9. **Deadlocks:** consistent lock ordering, short transactions, timeouts, retry on abort.
10. **ABA:** compare a monotonic version, not the value.
11. **Hot resource:** shrink the critical section, fail fast, queue per key, split into buckets, waiting room, Redis gatekeeper.
12. Don't over-engineer: low-conflict, commutative, or eventually consistent data doesn't need locks.

---

## 10. Self-test

1. Walk through exactly how Alice and Bob both buy the last seat with read-then-write code. Where is the gap?
2. Why does `UPDATE ... SET seats = seats - 1 WHERE seats > 0` fix it, and how does your code know who won?
3. Pessimistic vs optimistic: which would you pick for a hot auction item, and which for editing a user profile? Why?
4. Name three ways pessimistic locking goes wrong and one fix for each.
5. How do you prevent a deadlock when transferring money between two accounts?
6. Explain the ABA problem and how a version number fixes it.
7. Why can serializable isolation still throw errors at your code, and what must you do?
8. What is write skew? Give an example where a row-level lock on one row doesn't prevent it.
9. Why can't you just use a transaction when inventory and payment are separate services? What do you use instead?
10. Describe a Redis lock with `SET NX PX`. Why the TTL, why the unique token, and what bug remains after a long GC pause?
11. What's a fencing token and who checks it?
12. Why is "hold the seat lock while the user pays" a bad design, and what replaces it?
13. 100K users hit one flash-sale SKU. List four techniques to survive, and the trade-off of each.
14. When is a distributed lock the wrong tool?
15. When should you NOT bring up this pattern?
