# 17 — Multi-step Processes

Spine: Hello Interview's [Multi-step Processes](https://www.hellointerview.com/learn/system-design/patterns/multi-step-processes) (the body is Premium; only the intro and outline are public: *the problem → solutions: single server primitives, the saga pattern, event-driven choreography, workflow orchestration (durable execution engines, how durable execution works, managed workflow systems, implementations) → when to use in interviews → deep dives on a crashed saga process, workflow updates (versioning, migrations), workflow state size, external events, and exactly-once steps*). Everything below follows that outline; the depth is standard industry knowledge. Figures marked *(approx)* are ballparks.

Shape per step: Problem, Mechanism, Trade-off, When, Anchor.

---

## 0. The one idea

**A multi-step process is a recipe that has to survive a kitchen fire. Somebody must remember which step you're on, even if everyone forgets.**

Imagine you hire a wedding planner. The job has many steps: book the venue, book the caterer, book the band, send invitations, confirm the headcount a week before. Each step is a *different company*. Any of them can say no, go silent, or double-charge you.

What goes wrong if there's no planner and no checklist?

- The venue is booked, the caterer says "sorry, that date is full". Now you hold a **non-refundable venue** for a wedding that can't happen. Someone has to *cancel* the venue (an **undo**).
- Halfway through, you get a phone call and forget which steps are done. Did you pay the band or not? If you pay again, you lose money (a **duplicate**).
- The caterer says "call me back in 3 days with the headcount". You need something that **waits** for days and then wakes up on its own.

A good planner keeps one **notebook** with: the list of steps, which are done, which failed, and how to undo each. If the planner collapses, a replacement reads the notebook and carries on from the exact line.

That notebook is the entire pattern. Everything below is just different ways of keeping the notebook:

| Wedding | System |
|---|---|
| Notebook | **Persisted workflow state** (DB or event history) |
| Planner | **Orchestrator** / workflow engine |
| Each company | A **service** (payment, inventory, shipping, email) |
| "Cancel the venue" | **Compensating action** |
| "Call me in 3 days" | **Durable timer / external event** |

Interview framing: *"This is a multi-step process spanning several services that can each fail. I'll model it as a saga with an orchestrator that persists its progress, so a crash resumes mid-flow and a late failure triggers compensations."*

---

## 1. The problem (six little lines of fail)

Consider order fulfillment:

```
charge_payment(order)
reserve_inventory(order)
create_shipping_label(order)
wait_for_warehouse_pick(order)   # human, could take hours
send_confirmation_email(order)
```

Looks like six lines of code. In a single process on a single machine with a single database, it *would* be easy: wrap it in a DB transaction and either everything happens or nothing does.

Distributed, here's what actually breaks:

- **No shared transaction.** Payment lives at Stripe, inventory in another service's DB, shipping at a carrier API. You can't `BEGIN ... COMMIT` across them. After step 1 succeeds and step 2 fails, you are in a **half-done state** and nobody rolls it back for you.
- **Crashes mid-flow.** Your server dies after charging but before reserving. When it restarts, it has no idea it already charged. Retry from the top = **double charge**. Don't retry = customer paid for nothing.
- **Deploys.** A deploy is a *planned* crash. If a process runs for 3 days, you will deploy 10 times while it is in flight.
- **Slow and waiting steps.** A human picking an item, a customer clicking an email link, a payment webhook arriving in 2 days. Holding a thread or a connection open for that is impossible.
- **Failures that need *business* decisions.** "Item out of stock" isn't a retry, it's a refund. System-level concerns (retry, timeout, crash) get tangled with business logic (refund, notify, backorder), and the code becomes a mess of flags and cron jobs.
- **Changing the recipe.** Marketing wants a fraud check inserted between steps 1 and 2. What happens to the 50,000 orders already in flight?

**The core difficulty:** you need **durable progress** across unreliable parts with **no distributed transaction**.

---

## 2. Solutions, from simple to serious

Think of it as a ladder. Climb only as high as the problem forces you.

### 2.1 Single server primitives (the "just use your database" rung)

**Problem.** Maybe you don't need anything fancy. The steps could all be inside *one* service and one DB.

**Mechanism.**

- **A single ACID transaction.** If all the writes go to the same database, wrap them: order row + inventory row + payment row. All or nothing. The best fix is the one that makes the problem disappear.
- **A state column + a retry loop.** `orders.status` goes `NEW → PAID → RESERVED → SHIPPED → DONE`. A background job periodically scans for orders stuck in a state for too long and pushes them to the next step. Crude, but works.
- **Transactional outbox.** Write the business row **and** an "outbox" row (a message to send) in the *same* transaction. A separate relay reads the outbox and publishes to the queue. This kills the classic bug "DB updated, but the message never got sent".
- **Queues + retries + idempotency.** Each step is a queue consumer that does its work and enqueues the next (see topic 16, section 5.6).

**Trade-off.** Doesn't cross service boundaries cleanly. The state machine ends up smeared over cron jobs, flags, and consumers, and the flow becomes impossible to see. Fine for 2-3 steps; painful at 8 with branches and waits.

**When.** Few steps, all in one service/DB, or short and simple flows.

**Anchor.** Postgres transactions, status columns, outbox pattern, SQS retries.

### 2.2 The saga pattern (undo instead of rollback)

**Problem.** Steps span services; there's no global transaction. If step 4 fails, steps 1-3 already committed for real.

**Mechanism.** A **saga** is a sequence of **local transactions**, each paired with a **compensating transaction** that semantically undoes it.

```
Step                      Compensation
charge_payment        →   refund_payment
reserve_inventory     →   release_inventory
create_shipping_label →   void_label
send_email            →   (usually none; can't unsend)
```

Run forward: T1, T2, T3, ... If Tk fails, run compensations backward: C(k-1), ..., C1.

Back to the wedding: the caterer said no, so you cancel the venue and tell the band. You don't "un-happen" the booking; you do an **opposite action**.

Important truths, which interviewers poke at:

- **Compensation is not rollback.** The refund is a *new* transaction. The customer sees a charge and then a refund. Other people may have seen the intermediate state (the stock was briefly reserved). Sagas give **eventual consistency, not isolation**.
- **Compensations must be idempotent and retried until they succeed.** A compensation that fails leaves you stuck, so it needs the same reliability as forward steps.
- **Some steps can't be undone** (email sent, package shipped). Put them **last**, or make them "pivot" steps: once you pass the pivot, you only move forward.
- **Order the steps by risk.** Do the steps most likely to fail (or hardest to undo) first, so you fail cheaply.
- **Semantic locks.** Mark the order `PENDING` so nobody else acts on the half-finished state.

**Trade-off.** Compensating logic is real code to write and test for every step; intermediate states are visible; and *who* drives the sequence is still unanswered. That's the next two choices.

**When.** Multi-service business processes where you can define an "undo": payments, bookings, orders.

**Anchor.** Booking flights + hotel + car; checkout; Uber ride matching and payment.

### 2.3 Event-driven choreography (no boss, everyone reacts)

**Problem.** Who runs the saga? One option: nobody. Each service listens for events and does its part.

**Mechanism.** Services communicate through events on a broker (Kafka, SNS/SQS, RabbitMQ):

```
Order Service     → publishes  OrderCreated
Payment Service   → hears it, charges, publishes  PaymentSucceeded (or PaymentFailed)
Inventory Service → hears PaymentSucceeded, reserves, publishes  InventoryReserved
Shipping Service  → hears InventoryReserved, makes label, publishes  LabelCreated
```

On failure, a service publishes a failure event (`InventoryFailed`), and others listening (Payment) react by compensating (refund).

Picture a **relay race with no coach**. Each runner knows only "when I get the baton, I run, then pass it". It's loosely coupled and nice, until you ask "who's winning? where's the baton?"

**Pros.** Loose coupling; no central bottleneck; services are independently deployable; natural for simple linear flows.

**Cons (the reason interviewers prefer orchestration for complex flows).**

- **The flow is implicit.** The "recipe" exists nowhere; it's spread across the subscriptions of five services. Finding out why order #123 is stuck means chasing events across logs.
- **Cyclic dependencies and ordering bugs** creep in as flows grow.
- **Hard to add a step, a branch, a timeout, or a wait.**
- **Compensation logic is scattered**, and everyone must know about everyone's failure events.
- Hard to answer "what is the state of this process *right now*?" (needs a separate projection/tracing).

**When.** Short, simple, mostly linear flows; teams that need independence; a few services.

**Anchor.** Kafka topics per domain event; AWS EventBridge; simple order flows.

### 2.4 Workflow orchestration (a planner with a notebook)

**Problem.** Choreography hides the recipe; hand-rolled state machines are fragile. We want the recipe in **one place** and the progress **saved automatically**.

**Mechanism.** A central **orchestrator** runs the process. You write the flow as code (or a declarative definition); the engine calls each service, records the result, and decides what's next. Services stay dumb: "charge this card" → done. The orchestrator owns sequencing, retries, timeouts, branching, waiting, and compensations.

```
workflow processOrder(order):
    pay = activity.chargePayment(order)          # retried automatically
    try:
        activity.reserveInventory(order)
        label = activity.createLabel(order)
        pick = await signal("warehouse_picked", timeout=3 days)   # durable wait
        activity.sendEmail(order)
    catch:
        activity.refund(pay)                     # compensation
        activity.releaseInventory(order)
```

That reads like the six simple lines, but with failure handling in the *business* language and the system-level mess hidden by the engine. That's the whole sell.

**Trade-off.** Another piece of infrastructure to run (or pay for); one more thing that must be highly available; developers must learn determinism rules (below); the orchestrator can become a coupling point if it grows business logic that belongs in services.

**When.** Many steps, branching, waiting on humans/external events, long durations (hours to months), strong need for visibility and compensation.

#### 2.4.1 Durable execution engines (what makes it magic)

**Durable execution** = the engine makes your function **survive crashes**, as if the process never died. The code looks like normal sequential code, but the engine guarantees it will eventually run to completion.

Engines: **Temporal** (and its ancestor **Cadence**), **Azure Durable Functions**, **Restate**, **Inngest**, **DBOS**.

#### 2.4.2 How durable execution works

Back to the notebook. The engine keeps an **event history** (an append-only log) per workflow:

```
1. WorkflowStarted(order=123)
2. ActivityScheduled(chargePayment)
3. ActivityCompleted(chargePayment → "ch_abc")
4. ActivityScheduled(reserveInventory)
5. ActivityCompleted(reserveInventory)
6. TimerStarted(3 days) ...
```

Now the worker running your workflow code crashes after event 5. A new worker picks the workflow up and **replays** the code from the beginning, but whenever the code reaches a step that already has a recorded result in the history, the engine **returns the saved result instead of running it again**. `chargePayment` isn't called a second time; replay just fast-forwards to the first unfinished step and continues live from there.

Consequences you should be able to state:

- **Workflow code must be deterministic.** Replay must reach the same decisions. So no `random()`, no `now()`, no direct network calls, no threads inside workflow code. Use the engine's APIs for time, random numbers, and timers.
- **Side effects go in "activities".** Activities are the non-deterministic, retryable units (call Stripe, send email). The engine retries them with backoff, timeouts, and heartbeats.
- **Activities run at-least-once**, so they must be **idempotent** (pass an idempotency key to Stripe).
- **Durable timers and signals.** `sleep(30 days)` costs nothing while it waits (state is in the DB, no thread held), and external events (`signal`) wake it up.
- **State lives in the engine's store** (Temporal on Cassandra/Postgres/MySQL), not in your service's memory.

#### 2.4.3 Managed workflow systems

**AWS Step Functions** lets you define the flow as a state machine (JSON/ASL) rather than code: states for tasks, choices, parallel branches, waits, retries, and catch blocks. Fully managed, integrates with Lambda and other AWS services, pay per transition. Others: **Google Workflows**, **Azure Logic Apps**. **Airflow** is for scheduled batch/data DAGs, not request-driven business flows.

| Option | Flow defined in | Good for | Watch out |
|---|---|---|---|
| **Temporal** | Real code (Go/Java/Python/TS) | Complex, long-lived, code-heavy flows; testable | You run (or buy) the cluster; determinism rules |
| **Step Functions** | JSON state machine | AWS-native glue, low ops | Verbose for complex logic; vendor lock-in; payload size limits (~256 KB *(approx)*); cost at high transition volume |
| **Choreography (Kafka)** | Spread across services | Simple linear, decoupled flows | Invisible recipe, hard compensation |
| **Queues + DB state** | Hand-rolled | Tiny flows | Becomes a tangled mini workflow engine |

**Interview tip:** you don't need to know Temporal internals. Say *"I'd use a durable-execution/workflow engine like Temporal or Step Functions"*, explain **why** (persisted progress, retries, timers, compensation, visibility), and move on.

---

## 3. Trade-offs of the whole pattern

### What you gain

- **Survives crashes and deploys.** Progress is persisted, not in memory.
- **Failure handling is explicit**: retries, timeouts, compensation live in one place.
- **Visibility.** Ask the engine "where is order 123?" and get an answer.
- **Long waits are cheap** (days, weeks) with no held resources.
- **Business logic is readable**; system-level concerns are separated out.

### What you lose

- **Infrastructure and operations** (cluster, history store, upgrades) or a vendor bill.
- **Latency.** Every step round-trips through the engine (milliseconds to tens of ms *(approx)*). Not for hot paths needing microseconds.
- **Eventual consistency**, not isolation: intermediate states are visible.
- **Determinism and versioning discipline** (see deep dives).
- **Engine becomes a critical dependency.** If it's down, no workflows advance (though already-running state is safe).

---

## 4. Common deep dives

### 4.1 "What happens if the process running your saga crashes partway through?"

**Problem.** The orchestrator or worker dies between step 2 and step 3.

**Answer by approach:**
- **Durable execution engine:** nothing is lost. The history has events 1-5. Another worker picks up the workflow, **replays**, skips completed steps using recorded results, and continues. An in-flight activity whose result wasn't recorded is retried, hence **activities must be idempotent**.
- **Hand-rolled state machine:** progress is the `status` column plus a **recovery sweeper** that finds workflows stuck too long and resumes them. Each step must be idempotent because the sweeper may re-run it.
- **Choreography:** the *broker* is the memory. An un-acked event is redelivered; consumers must be idempotent and dedupe by event ID.

The unifying statement: **persist before you act, make every step idempotent, and have something that notices stuck work.**

### 4.2 "How will you handle updates to the workflow?"

**Problem.** You change the recipe (insert a fraud check) while 50,000 workflows are mid-flight. With replay, the new code might make *different decisions* than the recorded history, which breaks determinism.

#### Workflow versioning

Keep old and new logic side by side and branch on a version marker. The engine records the version in history when a workflow first passes that point: **old workflows keep following the old path, new ones follow the new path.** (Temporal: `patched()` / `getVersion`; Step Functions: new state machine version; alternative: deploy a new workflow *type/name* and route new starts to it, letting the old one drain.) Delete the old branch only after all old executions finish.

#### Workflow migrations

For very long-lived workflows, you may not want to wait months for drain. Options: **migrate** by terminating and restarting with a translated state (carry the completed steps' outputs into a new workflow), or use **continue-as-new** at a natural checkpoint and start the new version with the carried state. Harder, riskier, and needs testing against real histories (replay tests).

Interview line: *"For short flows, I'd version and let old ones drain. For flows lasting months, I'd use continue-as-new at checkpoints to hop to the new code."*

### 4.3 "How do we keep the workflow state size in check?"

**Problem.** Every activity result is stored in the history. A workflow that loops 100,000 times, or passes a 5 MB payload between steps, bloats history. Engines cap this (Temporal warns at ~10k events / 50 MB *(approx)*; Step Functions has a ~256 KB payload limit *(approx)*), and replay gets slower with a long history.

**Answers:**
- **Pass references, not data.** Store the big payload in S3/DB; the workflow carries the ID/key.
- **Continue-as-new / chunk long loops.** After N iterations, finish the run and start a fresh one with the carry-over state, resetting history.
- **Child workflows.** Fan out heavy sub-work into child workflows with their own histories.
- **Keep workflow state small and domain-level** (order ID, status), and fetch details inside activities.
- Archive or expire completed workflow histories.

### 4.4 "How do we deal with external events?"

**Problem.** The process must wait for something outside: a webhook from the payment gateway, a human approval, a warehouse scan, a customer click, possibly days later.

**Answers:**
- **Signals / events into the workflow.** The workflow calls `await signal("approved", timeout=7d)`. When the webhook hits your API, the API sends a signal to that workflow ID. The workflow wakes and continues. No polling, no held thread.
- **Timeouts with a fallback.** If no event within 7 days, a **durable timer** fires and the workflow takes the "expired" path (cancel + refund).
- **Callback tokens** (Step Functions "wait for task token"): hand a token to the external system and it calls back with it.
- **Correlation.** Use a business key (order ID) as the workflow ID so that events route to the right instance. Dedupe duplicate webhooks (idempotent signal handlers).
- Contrast: in a hand-rolled design you'd write a DB row `WAITING_FOR_APPROVAL` and a cron that checks timeouts. The engine does that for you.

### 4.5 "How can we ensure X step runs exactly once?"

**Problem.** Charging a card twice is unacceptable.

**The honest answer: you can't get true exactly-once across a network. You get *at-least-once execution* plus *idempotency*, which behaves like exactly-once.**

Why: the activity calls Stripe, Stripe charges, and your worker crashes before recording success. The engine can't tell whether Stripe ran, so it retries. Fix it on the receiving side:

- **Idempotency key.** Send a stable key (e.g. `order_123_charge`) with the request. The provider returns the original result for a repeated key instead of charging again. Derive it from the workflow/business ID, not from a random value generated at retry time.
- **Dedupe table / conditional write.** `INSERT ... ON CONFLICT DO NOTHING` or compare-and-set on a version number, so a repeat is a no-op.
- **Check-then-act with a unique reference** where the downstream supports lookup ("is there already a charge with this reference?").
- **Make the effect naturally idempotent** (set status = SHIPPED rather than increment a counter).
- For things you can't make idempotent (sending an email), accept the rare duplicate or track "sent" state before sending and tolerate the tiny crash window.

Say: *"The engine gives at-least-once with deterministic replay of recorded results; I get effectively-once by passing an idempotency key to the payment provider."*

---

## 5. When to use it (and when not to)

**Recognition signals (say "multi-step process / saga" out loud when you hear):**
- "Order fulfillment", "checkout", "booking" (flight + hotel + car), "onboarding".
- "Payment then ship/deliver", "refund if X fails", "undo".
- "Wait for approval / human / webhook / for days".
- "Several services must all succeed or none".
- Long-running business flow with lots of state and failure cases.
- AI agent pipelines: long chains of flaky, stateful LLM and tool calls that need retries and resumability.

**Common interview scenarios:** Uber (match driver → payment → trip lifecycle), **Payment system** (authorize → capture → ledger → payout, reconciliation), **Notification system** (multi-channel with retries and fallback), Ticketmaster (reserve → pay → confirm, release on timeout), Flash sale/checkout, Job scheduler (DAG workflows), Airbnb booking, Dropbox/YouTube processing pipelines.

**When NOT to use it:**
- **A single DB transaction can do it.** If all writes are in one database, use ACID. Don't invent a saga.
- **One or two simple steps.** A queue with retries and idempotency is enough (topic 16).
- **Needs strict isolation** (nobody may ever see an intermediate state). Sagas don't give that; consider one datastore or a real distributed transaction (2PC) in a narrow context, knowing its blocking and availability costs.
- **Very high-throughput hot path with microsecond budgets.** The engine round-trips are too slow; use plain events for the hot part and workflows for the slow business part.
- **Pure data-batch scheduling.** That's Airflow/cron territory (topic 35 job scheduler).

**Why not just two-phase commit (2PC)?** 2PC locks resources across participants while a coordinator decides; if the coordinator dies, participants block. It scales and tolerates failures poorly, and external APIs (Stripe) don't support it anyway. That's why sagas exist.

---

## 6. Interview script

1. **Name the problem:** "Checkout spans payment, inventory, and shipping across services, some waiting on humans. There's no distributed transaction, and any step or the process itself can fail."
2. **Pick the model:** "I'll model it as a saga: each step is a local transaction with a compensating action (refund, release stock, void label)."
3. **Orchestrate, don't choreograph:** "With this many steps, waits, and compensations I want the recipe in one place, so a workflow orchestrator, using a durable execution engine like Temporal (or Step Functions on AWS)."
4. **How it survives crashes:** "The engine persists an event history; on a crash another worker replays the workflow, skips completed steps using recorded results, and continues. Activities are retried with backoff."
5. **Idempotency:** "Activities run at-least-once, so each is idempotent: idempotency keys on the payment call, conditional writes in our DBs."
6. **Waiting:** "The warehouse pick is a signal with a timeout. A durable timer handles expiry and triggers compensation."
7. **Ordering:** "Risky and hard-to-undo steps go first or last; the email goes after the pivot point."
8. **Evolution:** "Workflow versioning so in-flight orders finish on the old path; continue-as-new and S3 references keep history small."
9. **Close with trade-offs:** "We trade simplicity and strict isolation for durability, visibility, and clean failure handling, at the cost of running an engine and eventual consistency."

---

## 7. Worked example: e-commerce order fulfillment

| Concern | Decision |
|---|---|
| Trigger | `POST /orders` writes the order (`PENDING`), starts a workflow with `workflowId = order_id` (also dedupes double-clicks), returns `202` + order ID |
| Engine | Temporal (code-first, long waits, testable) or Step Functions (AWS-native, low ops) |
| Step 1: payment | Activity `chargePayment` with idempotency key `order_id:charge`; retried on transient errors; permanent decline ends the flow with `FAILED` (nothing to undo yet) |
| Step 2: inventory | Activity `reserveInventory` (a reservation with TTL, not a decrement). Failure → compensation `refund` |
| Step 3: shipping | `createLabel`; failure → `releaseInventory` then `refund` |
| Step 4: warehouse | `await signal("picked", timeout=2d)` driven by a webhook/scan event. Timeout → compensate everything and notify |
| Step 5: notify | `sendEmail` last (pivot, can't undo); dedupe by order ID |
| Compensations | Run in reverse order; idempotent; retried until success; alert if stuck |
| Visibility | Query workflow state by order ID for support; expose `status` via the API |
| Crash safety | Event history in the engine's DB; workers are stateless and replay |
| Evolution | Version the workflow when adding a fraud check; old orders finish on the old branch |
| State size | Workflow carries IDs only; full order in the DB |

---

## 8. Interview cheat sheet

1. **Problem:** a business process across several services, with no distributed transaction, where any step or the orchestrator can fail.
2. **Simplest first:** one DB transaction, or status column + retry sweeper, or transactional outbox + queues.
3. **Saga** = sequence of local transactions + a **compensating** action for each. Compensation is a new opposite action, not a rollback; the result is **eventually consistent, not isolated**.
4. **Compensations must be idempotent and retried to success.** Put irreversible steps last (pivot).
5. **Choreography** (events, no boss): loose coupling but an invisible recipe, hard to debug and to compensate. Fine for simple linear flows.
6. **Orchestration** (a central workflow): the recipe lives in one place, with explicit retries, timeouts, waits, compensation. Default for complex flows.
7. **Durable execution** (Temporal, Step Functions, etc.): persists an event history; on a crash another worker **replays**, using recorded results to skip completed steps.
8. **Determinism rule:** workflow code has no random/now/network; side effects go in retryable **activities**.
9. **Activities are at-least-once, so use idempotency keys.** "Exactly-once" = at-least-once + idempotency.
10. **External events:** signals + durable timers (timeouts → compensate). Correlate by business ID.
11. **Updates:** version the workflow (old finish on old path); continue-as-new for very long flows.
12. **State size:** pass references (S3 keys/IDs), not payloads; chunk loops with continue-as-new; use child workflows.
13. **Not 2PC:** blocks on coordinator failure; external APIs don't support it.
14. **Don't over-engineer:** one transaction or a queue with retries often suffices.

---

## 9. Self-test

1. Why can't you wrap "charge card, reserve stock, create label" in one transaction? What do you do instead?
2. Define a saga. What is a compensating transaction, and why is it *not* the same as a rollback?
3. A saga's step 4 fails. Walk through exactly what runs and in what order. What if a compensation itself fails?
4. Which steps would you put first and last in an order saga, and why? What is a pivot step?
5. Compare choreography and orchestration for a 6-step flow with a 2-day human wait. Which do you choose and why?
6. Explain how a durable execution engine resumes a workflow after the worker crashes. What is stored, and what does replay do?
7. Why must workflow code be deterministic? Give three things you must not call directly inside it, and where that code goes instead.
8. The payment activity ran at Stripe, but the worker crashed before recording success. What happens on retry, and how do you avoid a double charge?
9. How does a workflow wait three days for a warehouse scan without holding a thread? What if the scan never comes?
10. You need to add a fraud-check step while 50,000 orders are in flight. How do you ship it safely?
11. A workflow loops over 200,000 items and its history is huge and slow. Give three fixes.
12. Why is "exactly-once" unrealistic, and what do you do instead?
13. Why not use two-phase commit instead of a saga?
14. When would you NOT use a workflow engine at all?
15. Temporal vs Step Functions: when do you pick each?
