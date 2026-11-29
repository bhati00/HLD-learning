# 15 — Realtime Updates

Spine: Hello Interview's [Realtime Updates](https://www.hellointerview.com/learn/system-design/patterns/realtime-updates) (the body is Premium; only the outline is public: *the problem → two hops (client-server protocols, server-side push/pull) → simple polling → long polling → SSE → WebSockets → WebRTC → pulling with polling → pushing via consistent hashing → pushing via pub/sub → when to use → deep dives on reconnection, celebrity fan-out, ordering*). Everything below follows that outline; the depth is standard industry knowledge. Figures marked *(approx)* are ballparks.

Shape per step: Problem, Mechanism, Trade-off, When, Anchor.

---

## 0. The one idea

**HTTP is a phone where only the client can dial. The server can never call you; it can only answer when you call. Realtime updates are all the tricks for making the server *feel* like it can call you.**

Think of waiting for a pizza. You can:

1. Call the shop every minute: "Is it ready?" (**polling**).
2. Call once and stay on hold until they say "ready" (**long polling**).
3. Give them your number and they send you texts as things change (**SSE**: one-way stream, server to you).
4. Keep an open two-way walkie-talkie (**WebSocket**).
5. Skip the shop, talk to your friend directly (**WebRTC**, peer to peer).

That's only half the story. When the pizza is ready, *somebody in the shop has to tell the person holding your line*. In a big system there are 500 shops (servers) and your line is attached to only one of them, but the news happens at a different one. That's the **second hop**.

So every realtime design has **two hops**:

```
 Source of the event  ──(hop 2: server-side push/pull)──▶  Server holding your connection  ──(hop 1: client-server protocol)──▶  Client
```

- **Hop 1:** how does the server reach the client? (polling, long polling, SSE, WebSocket, WebRTC)
- **Hop 2:** how does the event get to the *right server* that holds that client's connection? (DB polling, consistent hashing, pub/sub)

Interview framing: *"There are two hops. For the client hop I'll use X because Y. For the server hop, once I have more than one server, I'll use pub/sub / consistent hashing so an event lands on whichever server owns that user's connection."*

---

## 1. The problem (the story)

Google Docs. Alice types "H". Bob, looking at the same doc, must see it within ~100 ms. If Bob's browser asks "anything new?" every 100 ms, and there are 1M open docs with 3 viewers each, that is **30M requests per second** just to be told "no, nothing" 99% of the time. The servers melt for nothing.

The pain has two parts:
- **Plain HTTP is request-response.** The server can't speak first.
- **Naively asking often is wasteful.** Most polls return empty.

So we want *persistent* or *cleverly held* connections so that the server sends data **only when something happens**, and the data arrives fast.

Anchor problems (from Hello Interview): chat (WhatsApp), live ride location (Uber), ticket maps (Ticketmaster), collaborative docs, live comments, auctions, online chess, stock tickers, notifications, ChatGPT token streaming.

---

## 2. Hop 1: client ↔ server protocols

A quick layer refresher so the words mean something (more in [Networking essentials](../Core/04-networking-essentials.md)): **IP** moves packets with no guarantees, **TCP** makes a reliable ordered connection on top (setup costs a handshake, and every open connection costs the server memory), **UDP** is fire-and-forget. HTTP, SSE, WebSocket run on TCP. WebRTC runs mostly on UDP.

Now the five tools, from simplest to fanciest.

### 2.1 Simple polling (the baseline)

**Problem.** Server can't push.

**Mechanism.** Client runs a timer: every N seconds `GET /updates?since=<last_id>`. Server answers immediately with whatever is new, or "nothing".

**Trade-off.**
- Dead simple, stateless, works with every load balancer, cache, proxy and firewall.
- **Latency up to N seconds** (average N/2). Cut N to cut latency and you multiply load.
- Mostly-empty responses burn bandwidth, battery, and server capacity.

**When.** Updates are infrequent or a few seconds of delay is fine (order status page, "export finished?" job status, dashboards refreshing every 10 s). **Say this first in an interview**: it's the honest baseline, and for many problems it's enough. Don't reach for WebSockets reflexively.

**Anchor.** `setInterval(fetch, 5000)`.

### 2.2 Long polling (the easy upgrade)

**Problem.** Simple polling wastes requests and still has delay.

**Mechanism.** Client sends a request, and the server **holds it open** without answering until either there is new data or a timeout (~30-60 s) hits. Then it responds, and the client immediately sends the next request. Back to the phone analogy: you call the shop and stay on hold until the pizza is ready.

**Trade-off.**
- Near-instant delivery, still plain HTTP, so works everywhere (old proxies, firewalls).
- Each client always has one request parked on the server, so you hold many open connections. Needs a server that handles lots of idle connections cheaply (async I/O, not thread-per-request).
- After every message the client must **reconnect**, so a burst of events means a burst of re-requests and a small gap in which events can be missed (fix: send `since=<last_id>` so nothing is lost).
- Load balancers and proxies may kill idle connections, so you need timeouts and retries.

**When.** You need near-realtime but want minimal infra change; low-to-moderate message rates per client. Fallback when WebSockets are blocked.

**Anchor.** Early Facebook chat, many "notification bell" implementations.

### 2.3 Server-Sent Events (SSE) (the efficient one-way street)

**Problem.** Long polling reconnects after every message. We just want the server to *stream* events down.

**Mechanism.** Client opens one normal HTTP request. Server replies with `Content-Type: text/event-stream` and **never closes it**; it keeps writing lines like `id: 42\ndata: {...}\n\n`. Browser's `EventSource` API handles it and **auto-reconnects**, sending `Last-Event-ID` header so the server can resume from where you left off.

**Trade-off.**
- **One-way only** (server to client). Client-to-server stays regular HTTP POSTs.
- Plain HTTP, so load balancers, auth, and compression work; built-in reconnect + resume is a gift.
- Text only (no binary), and browsers limit concurrent connections per domain on HTTP/1.1 (~6; fine on HTTP/2).
- Still a long-lived connection per client, so the same server-memory and LB-timeout concerns apply.
- Real-world gotcha: proxies and corporate networks that buffer responses can stall the stream. (Hello Interview themselves say they've spent a *lot* of time on SSE networking edge cases.)

**When.** Server pushes, client rarely talks back: live feeds, notifications, stock tickers, **LLM token streaming (ChatGPT)**, live scores, progress bars.

**Anchor.** `new EventSource('/stream')`.

### 2.4 WebSockets (the full-duplex champion)

**Problem.** We need *both* sides to send at any time with minimal overhead (chat, games, collaborative editing).

**Mechanism.** Start as an HTTP request with `Upgrade: websocket`. Server agrees (`101 Switching Protocols`) and from then on the same TCP connection becomes a **two-way message pipe**. No HTTP headers on each message, just small frames, so it's low latency and low overhead.

**Trade-off.**
- Truly bidirectional, lowest latency, efficient for high message rates.
- **Stateful**: the connection is pinned to one server. That breaks the usual "any server can handle any request" comfort, so scaling, deploys, and failures get harder:
  - Load balancer needs to support WebSocket (L4, or L7 with upgrade support).
  - Deploying a server drops its connections, and a reconnect storm hits the rest. Use graceful drain and **jittered backoff**.
  - You must build your own: heartbeats/pings, reconnect, resume, auth refresh, backpressure.
- Each connection costs memory (tens of KB); one box handles roughly **tens of thousands to ~1M** idle connections with tuning *(approx)*. So 10M concurrent users means **hundreds of gateway servers**.
- Some proxies/firewalls still hate it (hence fallbacks).

**When.** Two-way, frequent, low-latency: chat, multiplayer, collaborative editing, trading UIs. Chat/WhatsApp is the textbook case.

**Anchor.** Slack, WhatsApp Web, Figma, online chess.

**Interview tip.** Common pattern: **WebSocket for the "realtime" connection, plain REST for everything else** (login, history, uploads). Don't push everything through the socket.

### 2.5 WebRTC (the peer-to-peer solution)

**Problem.** For video/audio or direct data, routing everything through your servers is costly and slow.

**Mechanism.** Browsers connect **directly to each other** (usually over UDP). They still need help to *find* each other: a **signaling server** (can be a WebSocket) swaps connection info; **STUN** discovers each side's public address; **TURN** relays traffic when a direct path is impossible (strict NATs, firewalls).

**Trade-off.**
- Lowest latency, offloads bandwidth from you, great for media.
- Complex: signaling, NAT traversal, TURN costs. P2P doesn't scale to big rooms (N people means N² links), so group calls use an **SFU** server that forwards streams.

**When.** Video calls, screen sharing, voice, peer file transfer. Mention it only if the problem is *really* about calling or media. For nearly everything else it's overkill.

**Anchor.** Zoom, Google Meet, Discord voice.

### 2.6 Overview: which one?

| Need | Pick |
|---|---|
| Updates rare, delay OK | **Simple polling** |
| Want near-realtime, minimal change, or restrictive network | **Long polling** |
| Server to client stream only | **SSE** |
| Two-way, frequent, low latency | **WebSocket** |
| Audio/video, direct peer data | **WebRTC** |

Decision flow to say out loud: *"Do I need realtime at all? If a few seconds is fine, poll. If not, does the client talk back often? No: SSE. Yes: WebSocket. Is it media? WebRTC."*

---

## 3. Hop 2: getting the event to the right server

If you have **one** server, this hop is trivial: the event happens on that server, and it writes to the connection it holds. The moment you have **many** gateway servers, you hit the real puzzle:

> Alice is connected to Server 3. Bob is connected to Server 7. Alice sends Bob a message. Alice's message lands on Server 3. How does Server 3 know that Bob is on Server 7?

Three answers.

### 3.1 Pulling with simple polling (the no-magic option)

**Mechanism.** Don't push between servers at all. Events are written to a shared store (DB, Redis, a log). Clients (or their connected server) **poll that store** periodically: "anything new for user Bob since cursor X?" Any server can answer, so it's stateless.

**Trade-off.** Simplest and most robust, but latency = poll interval and load grows with number of listeners even when idle. Fine for low-frequency updates; poor for chat-grade latency.

**When.** Updates are infrequent, a few seconds of lag is OK, or you want to avoid new infra. (E.g. a "job status" endpoint reading from the DB.)

### 3.2 Pushing via consistent hashing (route the user to a known server)

**Problem.** We want to know *deterministically* which server holds user Bob, without a lookup that can go stale.

**Mechanism.** Hash the key (user id, or doc id / chat room id) onto a [consistent hash ring](../Core/10-consistent-hashing.md) of gateway servers. **Everyone agrees**: "Bob's connection lives on server hash(Bob)". So:
- The client connects through a router that sends it to the owner server (or gets redirected).
- Any producer that wants to notify Bob hashes Bob's id and sends the event **straight to that server**.

Variant used for collaborative docs: **all users of the same doc are hashed to the same server**, so that server holds all editors in memory and can fan out and order edits locally. That also solves ordering (see section 6.3).

**Trade-off.**
- Very efficient: event goes to exactly one place, no broadcast.
- Needs a **coordination layer** (ZooKeeper/etcd or gossip) so everyone shares the same view of the ring.
- When servers are added/removed, some users must move: connections get dropped and reconnect (consistent hashing keeps that to ~1/N of users, not everyone). You need a clean handoff.
- Hot keys: one giant doc or room lands on one machine.

**When.** Per-entity state lives in memory and you want all users of an entity together (docs, game rooms, chat rooms).

**Anchor.** Google Docs-style collaborative editing, game servers per match, Discord guilds mapped to nodes.

### 3.3 Pushing via pub/sub (the common answer)

**Problem.** Avoid the hash ring and the coordination; let servers say what they care about.

**Mechanism.** Put a pub/sub system in the middle (Redis Pub/Sub, Kafka, NATS, SNS...). Each gateway server **subscribes to the topics** for the users/rooms currently connected to it:

```
 Bob connects to Server 7  ──▶  Server 7 SUBSCRIBEs "user:bob"
 Alice sends msg           ──▶  Server 3 PUBLISHes to "user:bob"
 Pub/sub delivers          ──▶  Server 7 (only subscriber)  ──▶  Bob's socket
```

Topic = user, or chat room / channel. When a client disconnects, the server unsubscribes. Producers don't need to know who is where. The **pub/sub is the directory**.

**Trade-off.**
- Easy to scale and reason about; producers and gateways are decoupled; any server can accept any connection.
- The broker becomes critical infrastructure. Redis Pub/Sub is **fire-and-forget** (no persistence, no replay: if a server is briefly disconnected, messages are lost). Kafka gives durability and replay but is heavier and not designed for millions of tiny per-user topics.
- Extra hop of latency (few ms).
- Many subscriptions per broker: scale by **sharding topics across broker nodes**.
- Fan-out explosions for huge audiences (see 6.2).

**When.** Default for chat, notifications, live comments, presence, anything where "who is connected where" changes constantly.

**Anchor.** WhatsApp/Slack style gateways with a pub/sub backbone; Redis Pub/Sub for lightweight cases.

### 3.4 Pub/sub vs consistent hashing (the quick pick)

| | Pub/sub | Consistent hashing |
|---|---|---|
| Who knows where a user is? | The broker (subscriptions) | The hash function (everyone computes it) |
| Extra infra | A broker | Coordination service for ring membership |
| Cost per event | One publish, delivered to subscribers | Direct send to one server |
| Good for | Fan-out, dynamic membership | Stateful entities kept in memory (docs, rooms) |
| Pain | Broker durability and capacity | Rebalancing, hot keys |

In interviews, **pub/sub is the safe default**; reach for consistent hashing when the entity's state must live in one place.

---

## 4. Putting both hops together (one picture)

Chat app, 10M concurrent users:

```
 Client ◀══ WebSocket ══▶ Gateway servers (stateless apart from sockets, ~100s of them)
                                │  ▲
              subscribe/publish │  │ deliver
                                ▼  │
                         Pub/Sub (user:<id> / room:<id>)
                                ▲
                                │ publish
                         Chat service ──▶ DB (messages, durable)
```

Flow: Alice sends msg over her socket → gateway hands it to the chat service → service **writes to the DB first** (durability) → publishes to `user:bob` → Bob's gateway delivers over his socket → client ACKs. If Bob is offline, the message simply stays in the DB, and on reconnect Bob's client asks "give me everything after message id X".

**Golden rule:** the realtime channel is a *delivery optimization*, not the source of truth. The DB is the truth; the push just makes it fast. That single idea makes reconnection, ordering, and failures much easier.

---

## 5. When to use it (and when not to)

**Use** when users must see changes within ~1 second and polling would be wasteful: chat, collaboration, live location, auctions/bids, tickets/seat maps, live scores, dashboards, notifications, token streaming.

**Don't** (or downgrade) when:
- A few seconds' delay is fine → **simple polling** is cheaper and more robust.
- Data only changes on user navigation → plain request-response.
- Updates are server-to-client only → don't pay for WebSocket complexity; **SSE** is enough.
- You'd be pushing at huge fan-out for little value → batch/coalesce updates (e.g. send live location every 3-5 s, not every GPS tick).

Interview signal: the strong candidate **names the two hops**, picks the *least powerful* protocol that meets the requirement, and explains how events reach the right server. The weak one says "WebSockets" and stops.

---

## 6. Common deep dives

### 6.1 "How do you handle connection failures and reconnection?"

Assume connections **will** drop (mobile networks, deploys, LB timeouts). Design so a drop is boring:

- **Heartbeats / pings** both ways so each side notices a dead connection quickly (TCP can stay "open" long after the peer is gone).
- **Auto-reconnect with exponential backoff + jitter.** Without jitter, a server restart makes 100k clients reconnect at the same instant and knocks over the fleet (**thundering herd**).
- **Resume from a cursor.** Every event has a monotonically increasing ID (per user/room). On reconnect the client says "last I saw was 1042"; the server replays 1043+ from a durable store (DB or Kafka). SSE bakes this in via `Last-Event-ID`.
- **Idempotency.** Replays can duplicate; clients dedupe by message ID.
- **Graceful deploys.** Drain: stop accepting new connections, tell clients to reconnect elsewhere gradually.
- **Presence cleanup.** Use TTLs/heartbeat expiry so crashed servers don't leave users "online" forever.

One line: *"Durable log + per-stream sequence numbers + client resumes from last seen + jittered backoff."*

### 6.2 "What happens when a single user has millions of followers who all need the same update?"

The **celebrity / fan-out** problem. One post must reach 10M connected followers.

- **Fan-out on write (push):** for each follower, publish to their personal topic. Cost = followers per event. Fine for normal users, brutal for celebrities (10M publishes for one tweet).
- **Fan-out on read (pull):** don't push; followers fetch the celebrity's recent posts when they open the feed. Cheap for the celebrity, slower reads.
- **Hybrid (the real answer):** push for normal users; for celebrities **don't fan out per follower**. Instead have one **topic per celebrity** that gateway servers subscribe to *once per server* (not per user), and each gateway then loops over its own local connected followers. So the broker sends 1 message per gateway (say 500), not 10M. Combine with pull for offline followers.
- **Coalesce/throttle** updates and **shard the topic** across brokers if it's very hot.

Key insight: **fan out as late as possible**, at the edge gateways, since that's where the connections actually are.

### 6.3 "How do you maintain message ordering across distributed servers?"

Different servers have different clocks and different network delays, so "arrival order" is unreliable.

- **Per-conversation ordering is enough**; global ordering is almost never needed (and is very expensive).
- **Single writer per key:** route all messages of one chat/doc to the same partition or server (Kafka partition keyed by chat id, or consistent hashing). That one owner stamps a **monotonic sequence number**; clients render by sequence.
- **Client-side:** buffer out-of-order arrivals and wait for the gap, or ask for the missing range.
- **Don't trust timestamps** from clients or servers; use sequence numbers or logical clocks.
- For true concurrent editing (Google Docs), ordering isn't enough: you need **OT or CRDTs** to merge simultaneous edits. Mention by name, no need to go deep unless asked.

---

## 7. Interview script

1. **Clarify latency.** "How fresh must updates be: milliseconds, seconds, or minutes? Is it one-way or two-way? How many concurrent connections?"
2. **State the two hops.** "I'll split this into getting updates to the client and getting them to the right server."
3. **Hop 1, pick the weakest sufficient tool.** "Updates are server-to-client only, so SSE. If the client also sends frequently, WebSocket."
4. **Estimate.** "10M concurrent connections at ~100K per box, so ~100+ gateway servers."
5. **Hop 2.** "Gateways subscribe to per-user/per-room topics in pub/sub; publishers just publish."
6. **Durability.** "Messages are written to the DB first; the push is best effort and clients resume from the last sequence number."
7. **Failure handling.** "Heartbeats, jittered reconnect, replay from cursor."
8. **Proactively mention** celebrity fan-out and ordering per conversation.

---

## 8. Worked example: live ride tracking (Uber-style)

Requirements: rider sees the driver's car move on the map; drivers send GPS every ~4 s; 1M active rides.

- **Hop 1 (to rider):** only the server needs to push to the rider's app → **SSE or WebSocket**. Drivers already send location via periodic `POST` (or a WebSocket since they send constantly). We don't need WebRTC.
- **Throttle:** driver location every 3-5 s is enough; interpolate on the client for smoothness. 1M rides / 4 s = ~250K location writes/s *(approx)*, so ingest via a queue or Redis, not straight to a relational DB.
- **Hop 2:** the location service publishes to `ride:<id>`; the gateway holding the rider's connection is subscribed to `ride:<id>` and pushes the update.
- **Durability:** latest position is a tiny overwritten value in Redis (with TTL); we don't need history for the live view. Trip history goes to a separate store asynchronously.
- **Reconnect:** rider's app reconnects and immediately reads the **latest** position (no need to replay everything, since only the newest matters).
- **Ordering:** include a per-ride sequence/timestamp so an old update never overwrites a newer one.

---

## 9. Interview cheat sheet

- **Two hops:** (1) server to client protocol, (2) event source to the right server.
- **Hop 1 ladder:** poll → long poll → **SSE** (one-way) → **WebSocket** (two-way) → WebRTC (media/P2P). Choose the lowest rung that works.
- **WebSocket = stateful.** Needs sticky routing, heartbeats, reconnect, graceful drain. ~100K connections per box *(approx)*.
- **Hop 2:** poll a store (simple), **consistent hashing** (entity pinned to a server), **pub/sub** (default).
- **DB is the truth; the push is an optimization.** Persist first, push second, resume from a cursor.
- **Reconnect:** exponential backoff + jitter, `last_seen_id`, dedupe by ID.
- **Celebrity fan-out:** subscribe gateways once per hot topic, then fan out locally; hybrid push/pull.
- **Ordering:** per-key single owner + sequence numbers; no global order; OT/CRDT for concurrent editing.
- **Throttle/coalesce** updates; don't push every tiny change.

---

## 10. Self-test

1. Why can't a plain HTTP server notify a client, and what are the five ways around it?
2. When is simple polling the *right* answer?
3. Long polling vs SSE: what does SSE remove, and what does it give for free on reconnect?
4. Why are WebSockets harder to scale than REST? Name three operational problems.
5. Alice is on Server 3 and Bob on Server 7. Describe two ways Server 3 gets Alice's message to Bob.
6. Pub/sub vs consistent hashing: when do you prefer each?
7. A server restarts and 200k clients reconnect at once. What goes wrong and how do you prevent it?
8. A celebrity with 10M followers posts. Why is per-follower publish bad, and what is the better design?
9. How do you keep messages in order in a distributed chat, and why not use timestamps?
10. A client was offline for an hour. How does it catch up without missing or duplicating messages?
