# 04 — Networking Essentials

Spine: Hello Interview's [Networking Essentials](https://www.hellointerview.com/learn/system-design/core-concepts/networking-essentials). This file goes deeper: the parts a surface read skips but interviewers probe (connection cost, HOL blocking, L4 vs L7 traps, WebSocket scaling, retry amplification, tail latency). Go specifics are included because that is your anchor. Figures marked *(approx)* are commonly quoted ballparks, not guarantees.

How to use it: read §0-§2 once for the mental model, then treat §3-§8 as per-topic mini-notes in the 5-step shape (Problem, Mechanism, Trade-off, When, Anchor). §9 is the interview cheat sheet. §10 is self-test.

---

## 0. The one idea behind everything

**Every network interaction costs round trips (RTTs), and RTT is bounded by physics.** Almost every protocol and pattern here is a way to *avoid paying RTTs* (connection reuse, multiplexing, CDNs, regional data) or to *survive when an RTT never returns* (timeouts, retries, circuit breakers).

```
Light in fiber ≈ 200,000 km/s  →  1 ms per 200 km, one way
NY ↔ London  5,600 km  →  ≥ 56 ms RTT (real: ~70-80 ms)
Same AZ < 1 ms · cross-AZ 1-2 ms · cross-region 50-150 ms  (see 03-numbers-to-know)
```

You cannot optimize away distance. You can only (a) make fewer trips, (b) move data closer.

---

## 1. Layers, and what each layer *gives* you

```
 L7 Application   DNS, HTTP/1.1, HTTP/2, HTTP/3, gRPC, WebSocket, SSE, WebRTC
 L4 Transport     TCP (reliable stream) · UDP (datagrams) · QUIC (reliable streams over UDP)
 L3 Network       IP  (addressing + best-effort routing, no delivery promise)
 L2/L1            Ethernet/Wi-Fi/fiber (ignore in interviews)
```

| Layer | Unit | Promise | You identify a peer by |
|---|---|---|---|
| L3 IP | packet | none: may drop, duplicate, reorder | IP address |
| L4 TCP | byte stream | reliable, ordered, flow + congestion controlled | (src IP, src port, dst IP, dst port) |
| L4 UDP | datagram | none beyond checksum | same 4-tuple, but no connection state |
| L7 HTTP | request/response | semantics (methods, status, headers) | URL + headers + cookies |

Why this matters later: **a load balancer's "layer" is what it can see.** L4 sees the 4-tuple. L7 sees URL/headers/cookies. Everything in §6 follows from that.

**Kernel vs user space:** L3/L4 run in the OS kernel (fast, hard to change). L7 runs in your process (flexible, slower, can be changed per deploy). That is why QUIC is built on UDP and implemented in user space: you cannot wait for every OS kernel on Earth to ship a new transport.

---

## 2. Life of a request, with the costs the diagram hides

```
Client                                              Server
  | -- DNS lookup (resolver, maybe several hops) -->  (0 ms if cached; 10s-100s ms if not)
  | ---------- SYN ------------------------------->|
  | <--------- SYN-ACK ---------------------------|   1 RTT   (TCP)
  | ---------- ACK + TLS ClientHello ------------>|
  | <--------- ServerHello, cert, Finished -------|   1 RTT   (TLS 1.3; TLS 1.2 = 2 RTT)
  | ---------- HTTP GET ------------------------->|
  | <--------- HTTP 200 + body -------------------|   1 RTT + server time
```

**Cold HTTPS request ≈ DNS + 3 RTT** (TCP + TLS 1.3 + request). With a 150 ms cross-region RTT that is ~450 ms before the first byte, versus ~150 ms on a warm connection. This is the single biggest "hidden" latency in client-server designs.

Consequences you should say out loud:

1. **Reuse connections.** Keep-alive (HTTP/1.1), multiplexing (HTTP/2), connection pools between services. A pool turns 3 RTT into 1.
2. **Terminate TLS close to the user** (CDN / edge). The handshake RTTs then run over a short path; the edge keeps a *warm* long-lived connection to your origin. This is how CDNs speed up even *uncacheable* dynamic content.
3. **TCP slow start:** a new connection begins with a small congestion window (initial cwnd ≈ 10 segments ≈ 14 KB *(approx)*) and roughly doubles each RTT. A fresh connection is *slow for the first few RTTs*, not just slow to open. Warm, long-lived connections are faster per byte.
4. **Teardown state:** the side that closes first sits in `TIME_WAIT` (~60 s on Linux *(approx)*). A service that opens a new short-lived connection per call can exhaust ephemeral ports (~28K usable by default *(approx)*) toward one destination. Symptom: random connect failures under load. Fix: pooling/keep-alive, not "more retries".

### 2.1 HTTP versions: what actually changed

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | QUIC (UDP) |
| Concurrency | 1 request in flight per connection; browsers open ~6 connections per host | many **streams multiplexed** on one connection | same, per-stream independent |
| Head-of-line (HOL) blocking | at the HTTP level | fixed at HTTP level, **still exists at TCP level**: one lost packet stalls *all* streams | removed: loss only stalls its own stream |
| Handshake | TCP + TLS separate | same | transport + TLS combined, 1 RTT; 0-RTT resumption possible |
| Headers | text, repeated | HPACK compressed | QPACK compressed |

Interview-grade summary: **HTTP/2 fixes the app-level problem, HTTP/3 fixes the transport-level one, and both mainly buy fewer RTTs and better behaviour on lossy mobile networks.** Mention HTTP/3 only briefly, as a "nice for mobile" aside.

---

## 3. Transport: TCP vs UDP vs QUIC

**Problem.** IP alone gives best-effort packets. Apps want either a reliable ordered pipe (most things) or raw speed with their own loss policy (real-time).

**Mechanism.**
- **TCP:** sequence numbers + ACKs + retransmission (reliability, ordering); receiver window (**flow control**: don't overrun the receiver); congestion window (**congestion control**: don't overrun the network). Ordering is *per connection*: two messages on the same connection arrive in order; across connections, no guarantee.
- **UDP:** stamps ports + checksum on a datagram and sends it. No handshake, no state, no retransmit, no ordering, 8-byte header (TCP: 20-60).
- **QUIC:** TCP-like reliability and congestion control, but implemented over UDP in user space, with independent streams and built-in TLS 1.3.

**The subtle bit people miss: TCP's reliability becomes a *liability* for real-time.** If packet 5 is lost, TCP holds packets 6, 7, 8 (already arrived) until 5 is retransmitted. For a live call or a game, the *latest* frame is useful and the old one is garbage; waiting is worse than skipping. That is the real reason for UDP, not just "lower overhead".

**Trade-off.** TCP: you pay handshake RTT, HOL blocking, per-connection state at both ends. UDP: you re-implement whatever you need (ordering, dedup, pacing) or accept loss; and **browsers can't send raw UDP** (WebRTC/WebTransport only).

**When.**
- Default **TCP** for everything you don't have a strong reason otherwise. No need to defend it.
- **UDP** for: live audio/video, games, high-volume lossy telemetry, DNS. State the *browser fallback* (batched HTTP/WebSocket) or you've only done half the answer.
- Mixed is normal: video call = HTTPS/WebSocket for signaling + UDP (WebRTC) for media.

**Anchor (Go).** `net.Dial("tcp", ...)` gives you a `net.Conn` stream; `net.ListenPacket("udp", ...)` gives datagrams with no connection object at all, which is the whole difference in two API shapes. Go sets `TCP_NODELAY` by default (no Nagle batching), so small writes go out immediately.

---

## 4. Application protocols: pick by communication *shape*

Decide by two questions: **who initiates** and **how many messages per interaction**.

```
Client asks, server answers (1:1)        → REST / gRPC unary / GraphQL
Server pushes many, client just listens  → SSE  (or long polling as fallback)
Both talk freely, low latency, long-lived→ WebSocket
Browser ↔ browser media, direct          → WebRTC
Service ↔ service, perf-sensitive        → gRPC
```

### 4.1 HTTP/HTTPS essentials worth knowing precisely

- **Stateless request** is *the* property that makes horizontal scaling easy: any server can serve any request. Every piece of server-side state you add (session, connection) constrains routing.
- **Idempotency by method** (matters for retries, §8): GET, PUT, DELETE, HEAD are idempotent by definition. **POST is not.** PATCH is not guaranteed. This table is what makes "safe to retry?" answerable.
- **Status codes that signal *whose fault / retry or not*:**

  | Code | Meaning | Retry? |
  |---|---|---|
  | 400/401/403/404/409/422 | client problem or conflict | No (retrying won't change it) |
  | 429 | rate limited | Yes, **after** `Retry-After` / backoff |
  | 500 | server bug/failure | Maybe, if idempotent |
  | 502 | proxy got a bad answer from upstream | Yes |
  | 503 | overloaded/unavailable | Yes, with backoff (and it's a hint to shed load) |
  | 504 | proxy timed out waiting on upstream | Yes if idempotent; **the work may still have completed** |

  The 504 line is important: a timeout does *not* mean the operation failed. It means *you don't know*. That is the entire motivation for idempotency keys.
- **TLS** gives confidentiality + integrity + server authentication in transit. It says nothing about whether the *content* is trustworthy. **Never take identity from the request body** (`{"userId": 42}`); derive it from the authenticated session/token server-side. A classic IDOR bug, and an easy senior-signal in an interview.
- **Content negotiation / headers** (`Accept-Encoding: gzip, br`) are the model for evolvable APIs: optional key/values that old peers ignore.

### 4.2 REST

**Problem.** Ad-hoc RPC-style endpoints (`/updateUser`, `/startGame`) don't compose, cache, or scale organizationally.
**Mechanism.** Model **resources** (nouns); use HTTP verbs on them. `GET /users/{id}`, `PUT /users/{id}`, `POST /users`, nested `GET /users/{id}/posts`. Operations that are not CRUD become state changes: `startGame` → `PATCH /games/{id} {"status":"started"}`.
**Trade-off.** Simple, cacheable (GET), tooling everywhere. Costs: JSON is verbose/slow to parse; over/under-fetching; no built-in streaming or strict schema.
**When.** Default for public APIs and most internal ones. **When not:** extreme throughput service-to-service, or you need streaming.
**Anchor.** `net/http` + `http.ServeMux` (Go 1.22 supports `GET /users/{id}` patterns). Your Core Entities from the delivery framework map ~1:1 to resources.

### 4.3 GraphQL

**Problem.** Frontend teams iterate faster than backend endpoints can follow: under-fetching (many round trips, each costing RTTs) or over-fetching (fat payloads), or a new endpoint per screen.
**Mechanism.** One endpoint, the client sends a query naming exactly the fields/nesting it wants; a server resolver tree assembles the response.
**Trade-off, the parts the intro skips:**
- **N+1 problem** moves server-side: a resolver per nested field can trigger one DB query per parent row. Needs batching (DataLoader pattern).
- **Caching is harder:** typically `POST /graphql`, so HTTP/CDN caching by URL doesn't work; need persisted queries or field-level caching.
- **Unbounded cost:** a client can send an arbitrarily deep/wide query; you need depth/complexity limits.

**When.** Many clients/teams with wide, overlapping, shifting data needs (mobile + web). **When not (interviews):** fixed requirements and an interviewer who wants query-pattern optimization; GraphQL just hides it. Mention only if flexibility/uncertain requirements is the stated theme.
**Anchor.** `gqlgen` (Go). Batching resolvers is the same idea as `singleflight`/request coalescing.

### 4.4 gRPC

**Problem.** JSON over HTTP/1.1 between your own services wastes CPU and bytes, and loose contracts cause runtime breakage.
**Mechanism.** `.proto` file defines messages + services; codegen produces typed client/server stubs. Wire format is **Protocol Buffers** (binary, field-number tagged) over **HTTP/2**. Supports unary, server-stream, client-stream, bidirectional streaming. First-class **deadlines** (propagate across hops) and client-side load balancing hooks.
**Schema evolution rule to remember:** field *numbers* are the contract. Add new fields with new numbers; never reuse or renumber a field. Old and new peers keep working. (Same idea as ignoring unknown headers.)
**Trade-off.** Faster and smaller than JSON; compile-time contracts. Costs: binary and harder to debug by hand (`curl` doesn't work), **browsers can't call it natively** (needs grpc-web/proxy), less friendly for third parties.
**When.** Internal service-to-service, especially latency/throughput sensitive or polyglot. **When not:** public APIs and browser clients → REST outside, gRPC inside is the standard split.

> **Trap worth knowing (links to §6):** gRPC multiplexes all calls onto one long-lived HTTP/2 connection. Behind an **L4** load balancer that one connection is pinned to **one** backend, so *all* of that client's traffic lands on a single server. You need an **L7 (HTTP/2-aware)** balancer or **client-side** balancing.

**Anchor.** `google.golang.org/grpc` (+ `protoc-gen-go-grpc`). `context.Context` deadlines *are* gRPC deadlines. gRPC-Go ships `pick_first` and `round_robin` client-side balancers.

### 4.5 Real-time: long polling → SSE → WebSocket

**Problem.** HTTP is client-initiated. How does the server tell the client "something happened"?

| Option | How | Direction | Notes |
|---|---|---|---|
| Polling | client asks every N s | pull | simple, wasteful, latency up to N |
| Long polling | request hangs until there's data, then client re-asks | pull-ish | works everywhere, L7-LB friendly, a request setup per message |
| **SSE** | one HTTP response that never ends; server writes `data: ...` lines | server → client | auto-reconnect with `Last-Event-ID`; text only; plain HTTP |
| **WebSocket** | HTTP `Upgrade` → raw bidirectional message channel over the same TCP connection | both | binary or text; **you define the app protocol** |

**SSE details that come up when you've actually used it:**
- Server must **replay missed events** after reconnect (use `Last-Event-ID`) → you need a short-lived event log, not just fire-and-forget.
- Proxies/LBs/idle timeouts kill quiet connections → send periodic **heartbeat comments**. Some middleboxes *buffer* the stream, defeating the point.
- Over HTTP/1.1, browsers cap ~6 connections per host, and each SSE stream consumes one; HTTP/2 multiplexing removes that pressure.

**WebSocket scaling: the part interviewers love.** A WebSocket is a **stateful connection pinned to one server**. That breaks the "any server can serve any request" property.

```
User A ──ws──> Server 1            User B ──ws──> Server 2
A sends "hi to B". Server 1 does NOT hold B's socket. How does it get there?
```

Answers, in order of typical use:
1. **Pub/Sub backplane** (Redis pub/sub, Kafka, NATS): each server subscribes to channels for its connected users; Server 1 publishes, Server 2 delivers.
2. **Connection registry** (`userID → serverID` in Redis) + direct server-to-server forward.
3. **Sticky routing by key** (e.g. consistent hash on room ID) so everyone in a room lands on one server; simple but creates hot rooms.

Operational realities worth naming:
- **Connection count is the capacity metric**, not RPS. Each idle connection costs memory (tens of KB *(approx)*) + a file descriptor; one tuned box can hold hundreds of thousands. Plan fleet size = concurrent users ÷ connections per box.
- **Reconnect storms (thundering herd):** a deploy or LB failure drops millions of sockets that all reconnect at once. Mitigate with **jittered reconnect backoff** on clients and **connection draining** (graceful close in batches) on deploy.
- **Heartbeats (ping/pong)** detect dead peers that TCP won't notice for minutes (NAT/LB idle timeouts: AWS ALB default 60 s, NLB TCP 350 s *(approx)*).
- Every hop (CDN, proxy, LB, WAF) must support the `Upgrade`. This is the "works locally, dies in prod" class of bug.

**Trade-off.** WebSocket: lowest latency, full duplex; costs stateful servers, harder deploys, harder LB, no built-in reconnect/replay, expensive at scale. SSE: much simpler, one-way, rides on plain HTTP.
**When.** Chat, multiplayer, collaborative editing → WebSocket. Live prices, notifications, progress bars, feeds → **SSE is usually enough**. **When not:** if client→server is just occasional requests, normal HTTP + SSE for the push half. Reaching for WebSocket without a reason is a known thumbs-down.
**Anchor.** Unbuffered streaming handler = `http.Flusher` (`w.(http.Flusher).Flush()`) for SSE. WebSocket via `github.com/coder/websocket` (formerly nhooyr) or `gorilla/websocket`. The pub/sub backplane is conceptually **a buffered channel fan-out** across processes: each server's goroutine-per-connection reads from its own channel; Redis pub/sub is the "channel that spans machines".

### 4.6 WebRTC

**Problem.** Relaying video through your servers is costly and adds latency; peers would rather talk directly. But most clients are behind **NAT** and can't accept inbound connections.
**Mechanism.** (1) both peers talk to a **signaling server** (you build this; plain WebSocket/HTTP) to exchange session info. (2) **STUN** tells each peer its public IP:port (via "hole punching"). (3) peers swap that via signaling. (4) direct UDP path. **TURN** is the fallback: a relay when direct fails (symmetric NAT, strict firewalls), so you still pay for relay bandwidth for a real fraction of users.
**Trade-off.** Lowest latency, offloads media bandwidth from your servers. Costs: complexity, connection failures, you still run signaling + STUN/TURN, and **peer-to-peer doesn't scale to many-to-many** (N peers = N×(N-1) streams), so conferences use an **SFU** (a media server that forwards streams).
**When.** Audio/video calls. **When not:** anything else; most "needs P2P" ideas don't.
**Anchor.** `pion/webrtc` (pure-Go WebRTC). No stdlib anchor; say so.

---

## 5. IP, NAT, DNS (the plumbing interviewers assume)

### IP / addressing
- Public IPs are globally routable and allocated by registries; private ranges (`10/8`, `172.16/12`, `192.168/16`) are only meaningful inside a network. Cloud design maps to this: **VPC → subnets (per AZ) → private IPs**, with a **NAT gateway** for outbound-only internet access and a **LB/public subnet** for inbound.
- **NAT** rewrites addresses and keeps a **connection table**. Two consequences: inbound connections can't reach private hosts (why WebRTC needs STUN/TURN), and idle entries expire (why you need keepalives).

### DNS
**Problem.** Humans use names; IP addresses change.
**Mechanism.** Client → recursive resolver → root → TLD → authoritative nameserver; answers are cached at every level for the record's **TTL**.
**What this means for design:**
- **DNS is slow to change.** A TTL of 300 s means up to 5+ minutes (and more with resolvers that ignore TTL) before everyone sees a new IP. It's *not* instant failover. Lower the TTL *before* a planned migration.
- **DNS round-robin = crude client-side LB**: returns multiple IPs / rotates order. It has **no health awareness** and clients cache, so a dead server keeps getting traffic until TTL expires. Use it for spreading across *load balancers*, not for spreading across app servers.
- **GeoDNS / latency-based routing** returns different IPs by client location (regionalization, §7).
- **Anycast:** the *same* IP is announced from many locations via BGP; the network routes you to the nearest. CDNs and public DNS use it. It gives locality and automatic failover without DNS TTL waiting.

**Trade-off.** Cheap, universal, global; but coarse, cached, eventually consistent.
**Anchor.** `net.LookupHost`, and note Go's `http.Transport` does **not** re-resolve DNS for an already open pooled connection; long-lived connections can outlive a DNS change. That's a real operational gotcha.

---

## 6. Load balancing

**Problem.** One server is a capacity limit and a single point of failure; clients need to know *which* of N servers to use.

### 6.1 Two places to decide

```
CLIENT-SIDE:  client ──(1) ask registry──> list
                     ──(2) pick one itself──> server            (no extra hop)
SERVER-SIDE:  client ─────> [ load balancer ] ──> server        (extra hop, central control)
```

- **Client-side** (gRPC balancers, Redis Cluster client, service meshes): zero extra hop; but every client needs the logic and must receive membership updates. Good for **a small number of clients you control** (internal microservices). Redis Cluster: client hashes key → slot → node; a wrong node answers `MOVED`.
- **Server-side / dedicated:** transparent to clients, instant changes, rich control; costs a hop and the LB itself must not become the SPOF or bottleneck.
- **Who balances the balancers?** Run several LBs; spread across them with **DNS or anycast**, or use active-passive with a floating virtual IP. State this when you draw an LB box.

### 6.2 L4 vs L7: the real differences

```
L4:  client ═══ TCP connection passes straight through (or is NATed) ═══ one backend
     LB sees: IP + port. Same connection → always the same backend.

L7:  client ══TCP/TLS══ [ LB terminates ] ══separate pooled TCP══ backend A/B/C
     LB sees: URL, headers, cookies. Each *request* can go to a different backend.
```

| | L4 | L7 |
|---|---|---|
| Sees | IP/ports | full HTTP request |
| Routing granularity | per **connection** | per **request** |
| TLS | usually passes through (or terminates) | **terminates** (needs certs, CPU) |
| Cost | very cheap/fast; scales to huge connection counts | more CPU; more latency |
| Can do | fast forwarding, WebSockets, any TCP/UDP protocol | path/host routing, header/cookie stickiness, retries, rate limit, auth, compression, metrics |
| Gotcha | **long-lived connections are pinned** (gRPC, WebSocket) → uneven load | extra capacity cost; must understand the protocol |

Consequences that make you sound experienced:
- **gRPC/HTTP2 behind L4 → one backend gets everything** from that client (see §4.4).
- **WebSockets**: L4 is the simple, cheap fit (the connection *is* the unit). L7 works if it supports `Upgrade`, and gives you path routing during the handshake.
- **An L7 LB pools backend connections**, so thousands of client connections become far fewer backend ones. It also **offloads TLS** from your app.
- **L7 can retry on another backend**; L4 mostly can't (it doesn't know a "request" happened).
- A typical real stack is **both**: an L4 (NLB) in front for cheap, huge fan-in and static IPs, with L7 (ALB/Envoy/NGINX) behind for routing.

### 6.3 Algorithms: choose by workload, and know the failure mode

| Algorithm | Good when | Failure mode |
|---|---|---|
| Round robin / random | stateless, uniform-cost requests | ignores real load; a slow server still gets its share |
| Weighted RR | heterogeneous servers | static weights go stale |
| **Least connections** | **long-lived/uneven** connections (WS, SSE, slow requests) | a **new server gets flooded** (zero connections) unless you add slow-start |
| Least response time / EWMA | variable latency | needs good measurement; can herd onto one "fast" node |
| **Power of two choices (P2C)** | big fleets, many LBs without shared state | picks 2 random servers, sends to the less loaded; near-optimal and avoids herding |
| IP hash / **consistent hashing** | cache affinity, session stickiness | hot keys → hot node; consistent hashing limits reshuffle when nodes change (see topic 10) |

**Sticky sessions** (cookie or IP) are a code smell: they re-introduce server state. Prefer stateless servers + shared session store; use stickiness only for caches/connections where locality really pays.

### 6.4 Health checks and the failure window
- **L4 check:** can I open a TCP connection? (cheap, shallow). **L7 check:** `GET /healthz` returns 200 (checks the process is actually serving).
- Distinguish **liveness** (restart me) from **readiness** (don't send me traffic yet, e.g. cache cold). A readiness check that fails because the *database* is down will pull **every** server out at once. Keep deep dependency checks out of the LB path.
- Detection isn't instant: interval × unhealthy-threshold means there is always a window of failed requests; **retries + idempotency (§8) cover that window.**
- Pair with **connection draining**: stop new requests, let in-flight ones finish before killing a node.

**Scale note.** Software LBs (HAProxy, NGINX, Envoy) handle very large loads; hardware (F5) or cloud-managed LBs go higher. LB throughput is rarely the interview bottleneck. If it is, say "managed/hardware LBs plus multiple LBs via DNS/anycast."

**Anchor (Go).** A round-robin LB is a **slice + atomic counter** feeding `httputil.ReverseProxy` (L7). An L4 proxy is `net.Listen` + `net.Dial` + two `io.Copy` goroutines. gRPC-Go's `resolver` + `balancer` packages are the client-side model.

---

## 7. Geography: latency, CDNs, regional partitioning

**Problem.** Distance is physics. A cross-region call costs 50-150 ms; five **sequential** ones cost ~750 ms.

### 7.1 Rules of thumb
- **Count sequential cross-region round trips** in your design. Parallelize them or eliminate them.
- **Data locality:** put compute next to the data and both next to the user. App in NY querying a DB in LA pays ~tens of ms *per query*, and an N+1 query pattern multiplies it.
- **Fan-out amplifies tail latency.** If one call is slow 1% of the time (p99), a request that makes 100 parallel calls is slow with probability `1 - 0.99^100 ≈ 63%`. Mitigations: fewer fan-out hops, timeouts, **hedged requests** (send a duplicate after a delay, take the first answer; only for idempotent calls), caching.

### 7.2 CDN
**Problem.** Static/cacheable content served from one origin is far from most users and hammers the origin.
**Mechanism.** Edge servers worldwide cache responses. Hit → served from nearby. Miss → edge fetches from origin (optionally via an **origin shield**, a mid-tier cache that collapses many edge misses into one origin request) and stores per the cache headers.
**Details that separate a deep answer from a shallow one:**
- **Cache key** (URL + chosen headers/query params) decides what's one object vs many.
- Control with `Cache-Control: max-age` (browser), `s-maxage` (shared caches/CDN), `stale-while-revalidate`, and `Vary`.
- **Invalidation is the hard part.** Prefer **versioned/fingerprinted URLs** (`app.3f9a.js`) with long TTLs; purge only as a last resort (slow, rate-limited, eventually consistent).
- **Cache stampede** on expiry of a hot object: many edges miss at once → use origin shield, request coalescing, stale-while-revalidate.
- Even **uncacheable dynamic traffic** benefits: TLS terminates at the edge (short handshake RTTs) and the edge reuses a warm connection to the origin.
- Don't cache personalized or auth-gated content in a shared cache by accident (`Cache-Control: private`/`no-store`; check `Vary`/cookies).

**Trade-off.** Big latency and origin-load win; costs staleness, invalidation complexity, and cost per GB egress.
**When.** Read-heavy, globally distributed, cacheable (images, video, JS/CSS, public API/search results). **When not:** per-user or rapidly changing data with strict freshness, or writes.
**Anchor.** A CDN is a distributed, TTL-based `groupcache`/`sync.Map`-style cache in front of the origin; `singleflight` is the request-coalescing idea inside it.

### 7.3 Regional partitioning
Partition data and serving stacks by **geographic locality of the *workload***, not just of the user. Uber example: a Miami rider never matches a New York driver, so shard by city/region and co-locate services with their regional DB. Trade-offs: cross-region operations (traveling user, global search) get hard; data-residency laws can *force* it; rebalancing a region is painful; failover capacity must exist in another region. Tie-in: sharding (topic 9) by region key.

---

## 8. Failure handling: the network is not reliable

The fallacy: *"the network is reliable."* Real behaviours: **slow, dropped, duplicated, reordered, partially delivered, and "succeeded but you never heard back."** The toolkit, in the order you'd apply it:

```
timeout  →  retry (with backoff + jitter, idempotent, budgeted)  →  circuit breaker  →  fallback / shed load
```

### 8.1 Timeouts (the thing everybody forgets)
No timeout = a hung dependency holds your threads/goroutines/connections forever, then *you* are the outage. Layers:
- **Connect timeout** (short, 1-3 s), **per-call/read timeout**, and an **overall deadline** for the user request.
- **Propagate the deadline** downstream: if the user's request has 800 ms left, the call to the next service must not wait 5 s. (gRPC does this natively; in HTTP pass a header/budget.)
- Set each downstream timeout **below** the caller's so you fail before your caller gives up and retries.

**Anchor (Go): `http.Client{}` has *no* timeout by default.** Always set `Client.Timeout` or use `http.NewRequestWithContext(ctx, ...)` with `context.WithTimeout`. Also `http.Transport.MaxIdleConnsPerHost` defaults to **2**, which silently throttles connection reuse to a hot backend; raise it.

### 8.2 Retries, backoff, jitter
**Problem.** Transient failures are common; most succeed on retry.
**Mechanism.** Retry, waiting longer each time, with randomness. "Full jitter" form: `sleep = random(0, min(cap, base * 2^attempt))`. Without jitter, thousands of clients that failed together retry together in synchronized waves ("jackhammer").
**What a senior answer adds:**
- **Retry only what is safe and useful:** idempotent operations; failure classes that can change (timeouts, 502/503/504, 429 after `Retry-After`); **not** 4xx logic errors.
- **Retry amplification:** retries *multiply* across layers. 3 layers each retrying 3 times → up to 3³ = 27 calls to the bottom dependency during an outage, exactly when it is least able to cope. Rules: **retry at one layer** (usually closest to the caller or at the edge), and use a **retry budget** (e.g. retries ≤ ~10% of recent requests) so retries can't more than marginally increase load.
- Have a **max attempts + total deadline**; never retry forever.

**Trade-off.** Higher success rate and resilience vs added latency and possible overload and duplicate side-effects.
**Anchor.** `cenkalti/backoff` or a few lines with `math/rand` and `time.After` in a `select` against `ctx.Done()`.

### 8.3 Idempotency
**Problem.** A timeout means "unknown outcome." Retrying a non-idempotent `POST /charge` can double-charge.
**Mechanism.** Client generates a unique **idempotency key** per *logical* operation (a UUID created once, reused on every retry) and sends it (`Idempotency-Key: <uuid>`). Server atomically records `key → status/response` **before** doing the work (insert-if-absent; unique constraint or `SET NX`). Duplicates return the stored result (or wait for the in-flight one). Keys expire after a TTL (hours-days).
**Details:**
- The check-and-claim must be **atomic**, otherwise two concurrent retries both pass the check.
- Store the *result*, so a retry after success returns the same answer.
- The key identifies the **operation**, not the user+date. (userID+date, as in the source article, works only if the business rule is literally "one per day"; a client-generated UUID is the general solution.)
- For queue consumers the same idea is **dedup by message ID** (at-least-once delivery + idempotent consumer ≈ effectively-once).

**Trade-off.** Safe retries; costs a store lookup per write, key storage/TTL management, and careful concurrent-request handling.
**Anchor.** A `map[string]result` guarded by a mutex + `singleflight.Group` (collapse concurrent identical requests) is the in-process version; Redis `SET key val NX EX` or a DB unique index is the distributed one.

### 8.4 Circuit breakers (and friends)
**Problem.** A dependency is failing. Naive retry + timeouts pile up waiting calls, exhaust your own resources, and the failure **cascades** upstream. A recovering service also gets crushed by the backlog of retries (**thundering herd**) and can't come back.
**Mechanism.** A small state machine **per dependency**:

```
CLOSED ──failures > threshold──> OPEN ──after cool-down──> HALF-OPEN
  ^                                ^   (fail fast, no call)     |
  |                                +────── probe fails ─────────+
  +──────────────── probe(s) succeed ──────────────────────────+
```
OPEN fails immediately (fast failure instead of waiting for a timeout), shedding load and giving the dependency room to recover; HALF-OPEN lets a few probes through.

**Companions you should name:**
- **Fallback:** cached/stale data, default value, degraded feature.
- **Bulkheads:** separate pools/limits per dependency so one slow one can't eat all your threads/connections.
- **Load shedding:** reject excess work early (503/429) to protect latency for what you accept.
- **Rate limiting & backpressure** to stop overload at the source (see topic 26).

**Trade-off.** Stability and fast failure vs risk of *false opens* (tripping on a blip and rejecting good traffic) and needing tuned thresholds, plus a fallback story you must define.
**When.** Any remote call that can be slow/failing: third-party APIs, DB, internal services. **When not:** calls you must always attempt (e.g. critical writes with no fallback), where failing fast just converts a slow failure into a fast one. Use queues/outbox there instead.
**Anchor.** `sony/gobreaker` (matches the states above 1:1).

---

## 9. Interview cheat sheet

### Defaults (don't over-think; justify only deviations)
| Decision | Default | Deviate when |
|---|---|---|
| Transport | TCP | live media/games/lossy telemetry → UDP (+ browser fallback) |
| API (external) | REST + JSON over HTTPS | flexibility theme → GraphQL |
| API (internal) | REST is fine; gRPC if perf/typing matters | |
| Server → client push | SSE | needs client→server high frequency → WebSocket |
| Persistent connections | L4 LB (or L7 with Upgrade support) | |
| General HTTP | L7 LB | |
| Global static/cacheable | CDN | |
| Calls to dependencies | timeout + retry w/ exponential backoff + jitter + idempotency key | |
| "What if service X is down?" | circuit breaker + fallback + shed load | |

### Phrases that signal depth (use when they apply)
- "A cold HTTPS request is about three round trips, so I'll reuse connections and terminate TLS at the edge."
- "A timeout means *unknown outcome*, so writes carry an idempotency key."
- "Retries multiply across layers, so I retry at one layer with a budget and jitter."
- "gRPC through an L4 LB pins a client to one backend, so I'd use an L7 or client-side balancing."
- "WebSockets make servers stateful; I need a pub/sub backplane or connection registry, jittered reconnects, and connection draining on deploys."
- "Fan-out amplifies tail latency; I'd bound fan-out and use timeouts/hedging."

### Where this shows up later in the plan
Realtime updates (#15), API design (#5), Redis (#20, client-side LB, pub/sub), Kafka (#22), WhatsApp (#28, WebSockets), Notification system (#29, retries/idempotency), Uber (#32, regional partitioning), Payment system (#33, idempotency), Distributed rate limiter (#26), Distributed cache (#34, consistent hashing).

---

## 10. Self-test

Answer in interview style (decision → why → trade-off). Answers not included; attempt them, then ask for a check.

1. A user in Mumbai opens an HTTPS API hosted only in Virginia (RTT ~220 ms). The first request takes ~900 ms but later ones ~250 ms. Account for the numbers, and list three ways to cut the first-request latency, with the cost of each.
2. You front a gRPC service with an L4 load balancer and notice one backend at 90% CPU while the other nine idle. Why? Give two fixes and the trade-off of each.
3. Design the delivery path for a live-score feature (10M concurrent viewers, ~1 update/sec per match). SSE or WebSocket? How do updates reach the right server, what happens on deploy, and what is the capacity metric?
4. A payment API call times out at the client. Walk through exactly what can have happened server-side, why a naive retry is dangerous, and how an idempotency key (including the race between two concurrent retries) fixes it.
5. Service A → B → C, each layer retries 3 times, and C goes down. What load does C see, and what is the fix? What does a retry budget do?
6. When would you choose UDP, and what do browser-based users get instead?
7. Explain why DNS round-robin is not a substitute for a health-checked load balancer, and how you'd make the LB tier itself highly available.
8. Your design fans out to 50 backend shards in parallel per request, each with p99 = 200 ms. What fraction of requests will see ≥ 200 ms, and what would you do about it?
