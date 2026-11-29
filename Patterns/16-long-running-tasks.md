# 16 — Long-Running Tasks

Spine: Hello Interview's [Managing Long-Running Tasks](https://www.hellointerview.com/learn/system-design/patterns/long-running-tasks) (the body is Premium; only the intro and outline are public: *the problem (sync processing) → the solution (acknowledge now, work later) → trade-offs → implementation (message queue, workers) → when to use in interviews → deep dives on handling failures, repeated failures, duplicate work, queue backpressure, mixed workloads, and job dependencies*). Everything below follows that outline; the depth is standard industry knowledge. Figures marked *(approx)* are ballparks.

Shape per step: Problem, Mechanism, Trade-off, When, Anchor.

---

## 0. The one idea

**Don't make the user wait for slow work. Take the order, hand them a receipt, and do the work in the back.**

Think of a busy restaurant. You walk up, order a pizza, and the cashier doesn't stand frozen in front of you for 15 minutes while it bakes. She takes your order in 10 seconds, gives you a **ticket number**, and pins your order on the kitchen rail. The cooks (workers) pick tickets off the rail whenever they're free. You sit down, and when the number is called (or you glance at the screen), you collect your pizza.

Map it:

| Restaurant | System |
|---|---|
| Cashier | Web/API server |
| Ticket number | **Job ID** |
| Order rail | **Message queue** |
| Cooks | **Workers** |
| "Order status" screen | **Job status** in a DB, polled or pushed |
| Pizza | The result (PDF, video, import report) |

The whole pattern is: **split one slow request into two fast ones**: (1) "start this" returns immediately with a job ID, (2) "how's it going / give me the result" is checked later.

Interview framing: *"Encoding takes minutes, so I won't do it in the request. The API validates, enqueues a job, and returns a job ID in milliseconds. Workers pull from the queue, do the work, and write status to the DB. The client polls or gets pushed an update."*

---

## 1. The problem (why synchronous breaks)

A profile page takes 100 ms: one query, format, return. Life is good. Now the user clicks "Download my annual report (PDF)". It aggregates millions of rows, renders charts, builds a document. **45 seconds.**

If you do that inside the request:

- **Timeouts.** Load balancers, API gateways, and browsers cut requests off around 30-60 s *(approx; ALB default idle is 60 s)*. The work might finish but nobody is listening anymore.
- **Terrible UX.** A spinner with no progress and no way to leave the page.
- **Wasted server capacity.** Each request pins a thread or connection for 45 s. 200 threads = 200 concurrent reports and then your site is **down for everyone**, even people just viewing profiles.
- **No retry story.** Server crashes at second 44? The user starts over and has no idea what happened.
- **Spikes kill you.** 1,000 users click at once and you're trying to run 1,000 heavy jobs on machines sized for light requests.

It isn't only PDFs: video transcoding (minutes), image thumbnails, bulk email/newsletters, big CSV imports, ML inference/batch scoring, report/export generation, web scraping, data migrations, sending a notification to 10M followers.

**Rule of thumb:** if the work can take **more than a few seconds** (say > 1-2 s *(approx)*) or its duration is **unpredictable**, it doesn't belong in the request path.

---

## 2. The solution (acknowledge now, work later)

**Problem.** The request is both "accept the order" and "do the slow work", glued together.

**Mechanism.** Split them:

1. **Client** sends `POST /reports`.
2. **API server** validates input (auth, size limits, params), creates a **job record** (`status = PENDING`) in a DB, pushes a message `{job_id, params}` onto a **queue**, and returns **`202 Accepted` + `{job_id}`** within milliseconds.
3. **Workers** (separate processes, separate machines) pull messages off the queue, run the heavy work, and update the job record (`RUNNING → SUCCEEDED/FAILED`), writing the output (e.g. a PDF in S3) somewhere durable.
4. **Client** learns the outcome by **polling** `GET /reports/{job_id}`, or by being **pushed** a notification (WebSocket, SSE, webhook, email).

```
Client ──POST──▶ API ──┬─▶ DB   (job: PENDING)
   ▲                   └─▶ Queue (job_id, params)
   │ 202 + job_id                    │
   │                                 ▼
   │                            Workers (N) ──▶ do heavy work ──▶ S3 / result store
   │                                 │
   └──GET status / push◀── DB (job: RUNNING → SUCCEEDED / FAILED)
```

**Trade-off.** More moving parts (queue, workers, status store) and the user no longer gets the answer in the same response. See section 3.

**When.** Any time work is slow, bursty, or heavy enough to starve the request path.

**Anchor.** HTTP `202 Accepted`, SQS / RabbitMQ / Redis-based queues (BullMQ, Sidekiq, Celery), Kafka (when you need a log, see 5.4), AWS Step Functions / Temporal (when it's a multi-step workflow, see 5.6).

---

## 3. Trade-offs

### What you gain

- **Fast, predictable API.** The request path is tiny; latency doesn't depend on how heavy the job is.
- **No timeouts.** A job can run 10 seconds or 10 hours.
- **Independent scaling.** API servers and workers scale separately. Heavy work = more workers (GPU workers for video, say) without touching the web tier.
- **Absorbs spikes.** The queue is a **shock absorber**. 10,000 jobs arrive in a minute and workers chew through them at their own pace instead of falling over.
- **Resilience.** If a worker dies mid-job, the job isn't lost; it stays in the queue (or returns to it) and another worker picks it up.
- **Retries, scheduling, prioritization** become easy to add.

### What you lose

- **Complexity.** Queue + workers + status store + monitoring, where before you had one function call.
- **Eventual results.** The user has to wait/poll or be notified. UI must handle "pending", "failed", "done".
- **At-least-once semantics.** Queues usually deliver a message *at least once*, so a job can run twice. You must make jobs **idempotent** (5.3).
- **Harder debugging.** The failure happens somewhere else, later, on another machine. Need job IDs in logs, tracing, a dead-letter queue.
- **Operational burden.** Queue depth, worker health, stuck jobs, poison messages: someone has to watch them.

---

## 4. How to implement

### 4.1 The message queue (the order rail)

**Problem.** API and workers must be decoupled in time. The API can't call a worker directly (what if it's busy or dead?).

**Mechanism.** A durable queue sits between them. The API **produces**, workers **consume**.

Key behaviours to know:

- **Durability.** Messages are persisted (and ideally replicated) so a queue restart doesn't lose jobs.
- **Acknowledgements and visibility timeout (the crucial one).** A worker *receives* a message, but the queue doesn't delete it yet. It just **hides** it for N seconds (visibility timeout in SQS). If the worker finishes, it **acks** and the message is deleted. If the worker crashes and never acks, the timeout expires, the message **reappears**, and another worker takes it. This is how you survive crashes without losing work.
- **Competing consumers.** Many workers read the same queue; each message goes to one of them. Add workers to go faster.
- **Retry count / redelivery** and a **dead-letter queue** (5.2).
- **Delay and priority** options (some queues; otherwise use separate queues).

Which queue?

| Option | Good for | Watch out |
|---|---|---|
| **SQS** | Managed, durable, scales on its own, visibility timeout, DLQ built in | At-least-once; standard queues don't guarantee order (FIFO queues do, with a throughput cap) |
| **RabbitMQ** | Rich routing, priorities, acks | You run it; scaling is on you |
| **Redis-based (BullMQ, Sidekiq, Celery on Redis)** | Easy, fast, great for app-level jobs | Durability depends on config; Redis is memory-bound |
| **Kafka** | Huge throughput, replay, ordering per partition, many independent consumers | A *log*, not a task queue: no per-message ack/visibility; one slow job blocks its partition (5.4) |

Interview default: **"a managed durable queue like SQS"** unless you need ordering/replay, in which case Kafka.

**Trade-off.** One more piece of infrastructure to run and monitor.

**When.** Always, in this pattern.

**Anchor.** SQS visibility timeout, DLQ, RabbitMQ acks.

### 4.2 Workers (the cooks)

**Problem.** Something must actually run the job, reliably, and report back.

**Mechanism.** A pool of stateless processes in a loop:

```
loop:
    msg = queue.receive()              # hidden from others, timer starts
    job = db.get(msg.job_id)
    if job.status is already SUCCEEDED: ack; continue   # idempotency guard
    db.update(job, RUNNING)
    try:
        result = do_the_work(job.params)   # heartbeat / extend timeout while running
        store(result)                      # e.g. upload PDF to S3
        db.update(job, SUCCEEDED, result_url)
        queue.ack(msg)
    except Exception:
        db.update(job, FAILED or leave PENDING for retry)
        # no ack → message reappears later → retry
```

Points worth saying out loud:

- **Stateless and disposable.** Any worker can run any job; kill one and nothing is lost. That's what lets you autoscale.
- **Visibility timeout must exceed the job's expected duration**, or the queue thinks the worker died and hands the job to a second worker while the first is still going (duplicate work!). For long jobs the worker **heartbeats**/extends the timeout periodically.
- **Autoscale on queue depth (or age of oldest message),** not CPU. If 5,000 messages are waiting, add workers; if empty, scale to near zero.
- **Update status as you go** (and optionally `progress: 40%`) so the UI can show something real.
- **Store big results outside the queue and DB.** Put the PDF/video in object storage (S3) and save only its URL in the job record. Never put large payloads in the message either; send a pointer (job ID, S3 key).

**Trade-off.** Workers need deploy/monitoring/scaling like any service; a bad deploy can silently stop all processing (queue depth alarm!).

**When.** Always.

**Anchor.** Celery/Sidekiq/BullMQ workers, ECS/K8s worker deployments with queue-depth autoscaling, Lambda triggered by SQS.

### 4.3 Putting it together (including how the client finds out)

**The job record** (your source of truth for status):

```
jobs(job_id PK, user_id, type, params, status, progress, result_url,
     error, attempts, created_at, updated_at)
status ∈ PENDING | RUNNING | SUCCEEDED | FAILED | CANCELLED
```

**API:**

```
POST /reports          → 202 Accepted  { "job_id": "abc123" }
GET  /reports/abc123   → 200 { "status": "RUNNING", "progress": 40 }
GET  /reports/abc123   → 200 { "status": "SUCCEEDED", "result_url": "https://..." }
```

**How the client gets the answer: three ways**

| Method | How | Good for | Cost |
|---|---|---|---|
| **Polling** | Client calls `GET /jobs/{id}` every few seconds (back off over time) | Simplest; default answer | Wasted requests; delay up to poll interval |
| **Push** (WebSocket / SSE) | Server pushes "done" on an open connection | Interactive UIs wanting instant feedback | Long-lived connections to manage (see topic 15) |
| **Webhook / email / notification** | Server calls the client's URL or sends an email when done | Server-to-server, or very long jobs (hours) | Client must expose an endpoint / you need delivery retries |

Interview default: **polling** (say it's simple and robust), and mention push as an upgrade if "real-time" matters.

**Write order matters.** Create the DB row *and* enqueue. If you enqueue first and the DB write fails, a worker gets a message for a job that doesn't exist. If you write the DB first and the enqueue fails, you have a `PENDING` job nobody will run. Fixes: **transactional outbox** (write the job row and an "outbox" row in one transaction; a relay publishes to the queue), or a **sweeper** that re-enqueues `PENDING` jobs older than N minutes. Name this if asked about consistency.

---

## 5. Common deep dives

### 5.1 "How do you handle failures?" (a worker crashes mid-job)

**Problem.** Servers die, deploys kill processes, OOM happens. You can't promise a worker finishes.

**Answers:**
- **Ack only after success.** The message stays hidden while the worker runs. Crash → no ack → visibility timeout expires → message reappears → another worker retries.
- **Heartbeats / lease extension** for long jobs so "slow" isn't mistaken for "dead", and a truly dead worker is detected quickly (short timeout + heartbeat beats one giant timeout).
- **Checkpoint progress** for very long jobs (process in chunks and save "done through row 4.2M") so a retry **resumes** instead of restarting at zero.
- **Job status sweeper.** A background process finds jobs stuck in `RUNNING` with a stale heartbeat and puts them back to `PENDING`/re-enqueues them.
- **Graceful shutdown.** On SIGTERM, stop pulling new jobs, finish or release the current one.

**Trade-off.** Retries mean jobs can run more than once (see 5.3).

### 5.2 "What about jobs that keep failing?" (poison messages)

**Problem.** A malformed file or a bug makes a job fail *every time*. If you retry forever, it burns workers, blocks capacity, and floods logs. This is a **poison message**.

**Answers:**
- **Limit retries** (e.g. 3-5 attempts) tracked via the queue's receive count or `attempts` in the DB.
- **Exponential backoff with jitter** between retries (1 s, 2 s, 4 s … plus random noise) so you don't hammer a struggling dependency and don't retry in sync.
- **Dead-letter queue (DLQ).** After max attempts, move the message to a separate queue for humans/tools to inspect. Alert on DLQ depth > 0. Support **redrive** (push them back after the bug is fixed).
- **Classify errors:** *transient* (network blip, 503) → retry; *permanent* (invalid input, 400) → fail immediately, don't retry; mark the job `FAILED` with a clear error for the user.
- **Circuit breaker** if a downstream dependency is fully down: pause consumption rather than burning every job's retry budget.

**Anchor.** SQS `maxReceiveCount` + DLQ, exponential backoff + jitter.

### 5.3 "How do you prevent duplicate work?"

**Problem.** Queues are **at-least-once**: a retry, a visibility timeout that was too short, or a client double-click can make the same job run twice. Charging a card twice or sending the email twice is bad.

Two separate duplicates to handle:

1. **Duplicate submissions** (user double-clicks, client retries after timeout).
   - Client sends an **idempotency key** (or you derive one: `user_id + report_type + params hash`). API does `INSERT ... ON CONFLICT DO NOTHING` on a unique key and returns the **existing job_id** instead of creating a second job.
2. **Duplicate execution** (same job picked up twice).
   - **Make the work idempotent.** Same input → same end state. Write output to a deterministic path (`reports/{job_id}.pdf`, overwriting is harmless); use upserts, not blind inserts.
   - **Claim the job atomically** with a conditional update: `UPDATE jobs SET status='RUNNING', worker=? WHERE job_id=? AND status='PENDING'`. Rows affected = 0 → someone else has it, skip (this is the contention topic 14 in action).
   - **Dedupe side effects with keys.** Pass `job_id` as the idempotency key to the payment/email provider so *they* ignore repeats.
   - Skip if the job is already `SUCCEEDED` (the guard in the worker loop above).

Say the phrase: **"exactly-once is a myth in distributed systems; I'll use at-least-once delivery plus idempotent processing to get the same effect."**

### 5.4 "How do you manage queue backpressure?"

**Problem.** Producers add jobs faster than workers finish. The queue grows without bound: latency climbs from seconds to hours, memory/disk fills, old jobs go stale.

**Answers:**
- **Monitor** queue depth *and* age of the oldest message (age tells you the user-visible delay). Alert on both.
- **Autoscale workers** on those metrics (bounded by downstream limits; 500 workers don't help if the DB behind them melts).
- **Cap and shed load at the front door.** Rate-limit per user/tenant, or **reject with `429`/`503`** when the queue is too long, rather than accept work you can't do soon. A bounded queue turns an infinite wait into a fast, honest "try later".
- **Per-tenant fairness.** One customer's 1M-job import shouldn't starve everyone. Use per-tenant queues or quotas.
- **Prioritise.** Separate queues for urgent vs bulk (see 5.5).
- **Drop or expire stale jobs** (TTL on messages) if the result is useless after some time (a "live" report nobody is waiting for).
- **Smooth the producer.** Batch or throttle submission, accept in bulk then drip-feed.

**Kafka note.** If you used Kafka as the "queue", remember parallelism is capped by the number of partitions, and one slow job blocks everything behind it in that partition (head-of-line blocking). For independent long-running tasks, a real task queue (SQS/RabbitMQ) usually fits better. Kafka shines when you need replay, ordering, or many consumers of the same stream.

### 5.5 "How do you handle mixed workloads?" (short jobs and huge jobs together)

**Problem.** One queue holds 2-second thumbnail jobs *and* 40-minute video encodes. The big ones occupy all workers and the tiny ones wait behind them (head-of-line blocking). Also, different jobs need different hardware (GPU vs CPU) and different timeouts.

**Answers:**
- **Separate queues + separate worker pools per job class** (`thumbnails`, `video-encode`, `emails`). Each pool is sized, scaled, and given a visibility timeout that fits its jobs.
- **Priority queues** for the same worker pool: interactive/paid-tier jobs first, bulk/backfill later. Guard against **starvation** of low priority (age-based boost, or reserve some capacity).
- **Right-size workers.** GPU instances for encoding, tiny containers for emails.
- **Split giant jobs into chunks** (fan-out): a 2-hour video becomes 120 one-minute segments processed in parallel, then a final "stitch" job (see 5.6). Shorter jobs = faster retries, less lost work on failure.

### 5.6 "How do you orchestrate jobs with dependencies?" (step B needs step A)

**Problem.** Real tasks are pipelines: *upload → virus-scan → transcode → thumbnail → publish → notify*. Or fan-out/fan-in: process 120 chunks, then merge. A single queue + worker doesn't know the order or what to do when step 3 of 5 fails.

**Answers (escalating):**
- **Chaining via queues.** Step A's worker, when done, enqueues step B's message. Simple and loosely coupled, but the flow is scattered across code and hard to see or debug.
- **Job table with dependencies / a DAG.** Store steps and `depends_on`; a scheduler enqueues a step when all its parents succeed. Fan-in uses a counter ("120 chunks done?" → atomic decrement; at 0 enqueue stitch).
- **Workflow engine** (**Temporal**, **AWS Step Functions**, Airflow for batch, Cadence). The engine persists workflow state, handles retries/timeouts per step, branching, waiting on human approval, and **compensation** when a late step fails. This is the grown-up answer when logic is complex or must survive for days.
- **Saga-style compensation** if earlier steps have side effects that must be undone on failure.

This is the doorway to topic 17 (Multi-step processes); in an interview, name the options, pick the simplest one that fits, and explain the trade-off (chaining = easy but opaque; workflow engine = visible, durable, more infra).

---

## 6. When to use it (and when not to)

**Recognition signals (say "long-running tasks" out loud when you hear):**
- "Upload a video/image and process it" (transcode, thumbnails, moderation).
- "Generate a report/export/PDF/CSV" for the user.
- "Bulk import/export", "send to millions of users".
- "Takes minutes", "user shouldn't wait", "processing pipeline".
- ML inference or batch processing over big inputs.
- Any request whose work is slow, unpredictable, or spiky.

**Common interview scenarios:** YouTube/Netflix (transcoding), Dropbox (sync/processing), Web crawler (fetch jobs), Notification system (fan-out sending), Job scheduler (this *is* the pattern), Instagram uploads (resizing), payment reconciliation/report generation, email campaign sender.

**When NOT to use it:**
- **Fast work** (< ~1 s). Just do it synchronously; a queue adds complexity and latency for nothing.
- The user truly **needs the answer inline** and it can be made fast (cache, precompute, index) instead.
- You can **precompute** (a nightly job that makes the report ahead of time): that's scheduling, not on-demand async.
- **Tiny scale.** For a handful of jobs a day, an in-process background thread or cron may be enough; don't draw Kafka for 10 jobs/hour.

---

## 7. Interview script

1. **Name the problem:** "Encoding a video takes minutes. Doing it in the request would time out and tie up web servers, so I'll make it asynchronous."
2. **Describe the split:** "The API validates, writes a `jobs` row as PENDING, enqueues a message with the job ID, and returns `202` + job ID in milliseconds."
3. **Queue and workers:** "A durable queue like SQS holds the work. A pool of stateless workers pulls jobs, processes them, stores the output in S3, and updates the job row."
4. **Status to the client:** "The client polls `GET /jobs/{id}`; if we need instant feedback we upgrade to WebSocket/SSE push."
5. **Reliability:** "Workers ack only after success, so a crash makes the message reappear after the visibility timeout. Retries use exponential backoff with a cap, then go to a dead-letter queue."
6. **Idempotency:** "Delivery is at-least-once, so jobs are idempotent: deterministic output paths, an atomic claim on the job row, idempotency keys on submission and external calls."
7. **Scale:** "Autoscale workers on queue depth and message age, separate queues per job class so slow jobs don't block fast ones, and rate-limit/shed load at the API if we're backed up."
8. **Close with trade-offs:** "We trade synchronous simplicity for resilience and scalability: more infrastructure and eventual results, but no timeouts, spike absorption, and independent scaling."

---

## 8. Worked example: video upload and transcoding

| Concern | Decision |
|---|---|
| Upload | Client uploads the raw file **directly to S3 via a presigned URL** (never through the API server; see large blobs, topic 18). An S3 event or a `POST /videos/{id}/complete` call triggers the job |
| Accept | API writes `videos`/`jobs` row (`PENDING`), enqueues `{job_id, s3_key}` to the `transcode` queue, returns `202` + `job_id` |
| Queue | SQS (or similar) `transcode` queue with a DLQ; separate queues for `thumbnail` and `notify` |
| Workers | GPU/CPU-heavy pool, autoscaled on queue depth; visibility timeout sized for the longest expected encode, with heartbeats |
| Big jobs | Split the video into ~1-minute segments, transcode segments in parallel (fan-out), then a stitch/manifest job (fan-in) |
| Outputs | Multiple renditions (1080p/720p/480p) written to S3 at deterministic keys, so retries overwrite safely |
| Status | `PENDING → PROCESSING (progress%) → READY / FAILED`; client polls, or gets a push/email when `READY` |
| Failures | Retry transient errors with backoff (max 3-5); corrupt file = permanent failure, mark `FAILED` with a reason, no retry; poison messages to the DLQ and alert |
| Duplicates | Atomic claim on the job row; skip if `READY`; deterministic output keys |
| Backpressure | Alert on queue age; autoscale; per-user upload quotas; priority lane for paid users |
| Pipeline | Virus scan → transcode → thumbnails → publish → notify, orchestrated by chained queues or a workflow engine (Step Functions/Temporal) |

---

## 9. Interview cheat sheet

1. **Pattern:** slow work leaves the request path. API acks fast (`202` + job ID); queue + workers do the work; status lives in a DB.
2. **Use it when** work is slow (> a second or two), unpredictable, heavy, or spiky. Don't use it for fast work.
3. **Queue** = durable buffer between API and workers (SQS default; Kafka only if you need replay/ordering).
4. **Workers** = stateless, competing consumers, autoscaled on queue depth/age. Large results go to object storage; messages carry pointers.
5. **Visibility timeout + ack-after-success** is how crashes are survived. Heartbeats for long jobs; timeout must exceed job time.
6. **Client finds out** by polling (default), push (WebSocket/SSE), or webhook/email.
7. **Retries:** cap attempts, exponential backoff + jitter, separate transient vs permanent errors, **DLQ** for poison messages, alert on it.
8. **At-least-once delivery means idempotent jobs:** idempotency key on submit, atomic claim (`WHERE status='PENDING'`), deterministic outputs, idempotency keys on external calls.
9. **Backpressure:** watch depth and oldest-message age, autoscale, rate-limit or `429` at the edge, per-tenant fairness, TTL for stale jobs.
10. **Mixed workloads:** separate queues and worker pools per job class, priority lanes, chunk giant jobs.
11. **Dependencies:** chain via queues for simple flows; workflow engine (Temporal / Step Functions) for complex, durable, compensating flows.
12. **Consistency of write + enqueue:** transactional outbox or a sweeper for stuck `PENDING` jobs.

---

## 10. Self-test

1. Why does a 45-second PDF generation break when done inside the HTTP request? List at least three distinct problems.
2. Walk through the lifecycle of one job from `POST` to the user downloading the result. What does each component do?
3. What does `202 Accepted` mean and why use it instead of `200`?
4. Explain the visibility timeout. What goes wrong if it's shorter than the job's run time? Longer than needed?
5. A worker crashes halfway through a 20-minute job. Exactly what happens next, and how would you avoid redoing all 20 minutes?
6. Polling vs WebSocket/SSE vs webhook: pick one for (a) a report download, (b) a live progress bar, (c) a partner's backend.
7. A job fails every single time because the input file is corrupt. How do you stop it from retrying forever, and where does it end up?
8. Why is exactly-once delivery unrealistic, and what do you do instead?
9. The user double-clicks "Generate". How do you avoid two jobs? Separately, how do you avoid one job running on two workers?
10. Queue depth is growing without bound. List four responses and the trade-off of each.
11. Thumbnails take 2 s and video encodes take 30 min. Why is a single shared queue a problem, and how do you fix it?
12. When would you pick Kafka over SQS for this pattern, and when would it be the wrong choice?
13. You write the job row, then crash before enqueuing. What breaks, and what two fixes exist?
14. Describe how you'd run a pipeline (scan → transcode → thumbnail → publish) reliably. When do you reach for Temporal/Step Functions?
15. When should you NOT make something asynchronous?
