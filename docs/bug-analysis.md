# Bug Analysis and Prevention

**Companion to:** `docs/interview-notes.md`. That file explains the system. This file explains how each bug was found, how to prove it, and how to stop the whole class from coming back.
**Repo read:** `tenant-control-plane-go`, commit `6b161b1`.
**Written:** 27 Nov 2026.

## The honest headline

**No tool caught B1.** I found it by reading: I saw a network wait, followed its context to `main`, and saw no deadline. A linter cannot prove "this wait is bounded" without whole-program dataflow, and no common Go linter does that.

That is fine, and it is the answer to give in an interview. If you name a linter that cannot fire on this bug, a good interviewer will ask you to run it, and the story collapses. What they actually want to hear is:

> "I found it by asking one question of every blocking call: what is the worst-case wall time? Then I made the fix structural so a new caller cannot repeat it, and I added the test and the alert that would have caught it."

So this file is not a list of linters. It is a **detection ladder**, and the goal for every bug is to push it one rung lower than where it was found.

---

# 1. The detection ladder

Each rung is cheaper and faster than the one above it. A bug found at rung 1 costs minutes. The same bug found at rung 5 costs a customer.

| Rung | Where | What it catches | Cost to add | Time to detect |
|---|---|---|---|---|
| 0 | API and type design | A class of bug cannot be written | minutes | never happens |
| 1 | Code review question | Reasoning errors, missing deadlines, wrong flags | minutes | before merge |
| 2 | Static analysis | Known shapes: missing `cancel`, context misuse, ignored errors | one config | seconds, in CI |
| 3 | Unit test with a fake | Bounded time, duplicate delivery, error paths | an interface | seconds, in CI |
| 4 | Integration and fault injection | Real broker behaviour, DLQ, redelivery | a compose profile | minutes, in CI |
| 5 | Production telemetry | Everything you did not imagine | a metric and an alert | minutes to hours, after impact |

The rule: **rung 0 beats rung 5 every time.** A check that depends on a human remembering something is not a control. A check that depends on a compiler or a type is a control.

## 1.1 Why rung 0 is the real answer

B1 exists because the deadline lived in the **caller**. The worker remembered it, the relay forgot it. If the deadline lives inside `Broker.Publish`, then no caller can forget it, and the same bug cannot be written again. That is stronger than any linter, and it is the answer a senior interviewer is listening for.

# 2. Bug by bug

Each entry has the same six lines, so you can rehearse one shape:

1. **Found by**: the exact reading path, so you can repeat it live.
2. **Prove it**: the smallest experiment that shows the failure.
3. **RCA**: the root cause in one sentence, then the contributing causes.
4. **Catch it earlier**: the rung and the concrete gate.
5. **Fix**: the code shape.
6. **Regression test**: what fails today and passes after.

## 2.1 B1: no timeout on the publish confirm

**Found by**

1. Read `publishBatch` (`broker.go:240-266`). The only blocking call is `WaitContext(ctx)` at `:130`.
2. Ask: what is the worst-case wall time of this line? Answer: until the broker answers.
3. Follow `ctx` backwards: `publishBatch(ctx)` -> `relay.Run(ctx)` (`main.go:55`) -> `signal.NotifyContext` (`main.go:27`). That gives cancellation only. No deadline anywhere.
4. Compare with the other caller of the same helper: the worker wraps its publish in `context.WithTimeout(..., 5*time.Second)` (`cmd/worker/main.go:158`). One caller remembered, one forgot. That asymmetry is the finding.

**Prove it**

Freeze the broker, do not kill it. A closed socket returns an error and hides the bug.

```powershell
docker pause tenant-control-plane-rabbitmq-1
```

Then check four things:

```sql
-- 1. a transaction is stuck open
SELECT pid, state, now() - xact_start AS age
FROM pg_stat_activity
WHERE state = 'idle in transaction';

-- 2. it still holds a lock on tasks
SELECT relation::regclass, mode FROM pg_locks WHERE pid = <pid above>;
```

3. The control-plane log shows **nothing**. The error branch never runs.
4. `/healthz` still returns 200, because it only pings Postgres (`http.go:162-174`).

If you want the goroutine, send SIGQUIT or add `/debug/pprof`. The stack shows the relay parked in `WaitContext`.

**RCA**

- **Root cause:** the codebase has no rule that every outbound call carries a deadline, and nothing enforces the rule.
- **Contributing 1:** the budget lives at the call site, so each new caller must remember it.
- **Contributing 2:** "we retry and log errors" gives false comfort, because a hang produces no error to log.
- **Contributing 3:** the health check does not include the outbox, which is the product.

The class is **silent hang**: absence of an error was treated as health.

**Catch it earlier**

| Rung | Gate |
|---|---|
| 0 | `publishBatch` sets a batch budget, and `Publish` is bounded by its parent. A caller cannot send without a bound. |
| 1 | Review question: worst-case wall time of every network call. |
| 2 | `forbidigo` bans `WaitContext` outside `broker.go`, so a new direct wait fails the build. |
| 3 | A fake publisher that blocks until `ctx.Done()`; assert `publishBatch` returns with `DeadlineExceeded`. |
| 5 | `tenant_outbox_oldest_unpublished_seconds` alert. |

**Fix**

```go
const batchBudget = 5 * time.Second

func (r *Relay) publishBatch(ctx context.Context) error {
    ctx, cancel := context.WithTimeout(ctx, batchBudget)
    defer cancel()
    // ... claim, publish, mark, commit
}
```

Two details that matter:

- The budget belongs to the **batch**, not the message. Twenty messages at 2 s each is 40 s of held locks and one open transaction.
- On timeout, do not reuse the channel. The confirm may still arrive later. Close the connection (`resetLocked`) so the next publish dials a clean one.
- [General] When a context is cancelled mid-transaction, pgx closes that connection. The pool replaces it. That is expected, not a leak.

**Regression test**

```go
type blockingPublisher struct{}

func (blockingPublisher) Publish(ctx context.Context, _, _ string, _ []byte) error {
    <-ctx.Done()
    return ctx.Err()
}

func TestRelayStopsAtBatchDeadline(t *testing.T) {
    // tenant and task rows already exist and are unpublished
    r := NewRelay(store, blockingPublisher{}, log)
    start := time.Now()
    err := r.publishBatch(context.Background())
    if !errors.Is(err, context.DeadlineExceeded) {
        t.Fatalf("got %v, want deadline exceeded", err)
    }
    if time.Since(start) > batchBudget+time.Second {
        t.Fatalf("batch took %s", time.Since(start))
    }
    // assert published_at is still NULL
}
```

This test needs a `publisher` interface. That is the point: the missing seam is why B1 was untestable, not just unfixed.

## 2.2 B2: an unroutable task message is confirmed, then lost

**Found by**

1. Read the publish call (`broker.go:118`) and decode each argument. `mandatory=false`.
2. Ask what `mandatory` means. [General] On the default exchange, if no queue matches the routing key and `mandatory` is false, RabbitMQ **drops** the message and still sends `basic.ack`.
3. Ask what the code does with the ack. It sets `published_at` (`:262`). So "sent" is written even when nothing holds the message.
4. Ask what would notice. Nothing: no consumer reply, no task age metric.

**Prove it**

```powershell
docker exec <rabbitmq-container> rabbitmqctl delete_queue worker.tasks
```

Create a tenant. The relay logs nothing, `published_at` is set, and the task stays `accepted` forever.

**RCA**

- **Root cause:** the code treats "the broker accepted the message" as "the work will happen". There is no end-to-end proof of delivery.
- **Contributing 1:** the marker is named `published_at`, which sounds like delivery. It is a send marker.
- **Contributing 2:** the queue is normally declared by both binaries (`broker.go:78-106`), so the failure needs an operator action or a one-sided topology change. Low probability, high damage.

**Catch it earlier**

| Rung | Gate |
|---|---|
| 0 | `mandatory=true` plus `NotifyReturn` makes an unroutable message an error by construction. |
| 4 | An integration test that deletes the queue, posts a tenant, and asserts the task does **not** get `published_at`. |
| 5 | Alert on the age of the oldest non-terminal task, not just the outbox. |

**Fix**

```go
if err := ch.Confirm(false); err != nil { return err }
if err := ch.NotifyReturn(returns); err != nil { return err }

dc, err := ch.PublishWithDeferredConfirmWithContext(
    ctx, "", queue, true /* mandatory */, false, msg)
// after the confirm, check that no basic.return arrived for this id
```

**Regression test**

Delete the queue in the test, publish, and assert an error. Then redeclare the queue in cleanup.

## 2.3 B3: the task queue has no DLQ, and a panic loops forever

**Found by**

1. Read `declareQueues` (`broker.go:92-106`). Only `controlplane.task-updates` gets `x-dead-letter-*`. `worker.tasks` is declared with `nil` arguments.
2. Then read the worker's reject paths: bad JSON is `Nack(false, false)` (`cmd/worker/main.go:94`), a panic is `Nack(false, true)` (`:87`).
3. Connect the two: `requeue=false` on a queue with no DLX means **drop**. `requeue=true` with no ceiling means **loop**.

**Prove it**

Publish `not json` to `worker.tasks`. Watch the worker log one line and the message disappear. Publish a task whose body causes a panic (add a temporary panic in a branch, or use a task id that triggers one in your fork). Watch the same message return forever.

**RCA**

- **Root cause:** the reject policy is written at the consumer, but the destination is configured at the queue. One was written without the other.
- **Contributing:** the durable `worker.tasks` queue looks complete, and the README says poison messages are dead-lettered (`README.md:21-22`), which is true for the other queue only.

**Catch it earlier**

| Rung | Gate |
|---|---|
| 0 | One helper declares every queue with the same policy, so a queue cannot be declared bare by accident. |
| 4 | Integration test: publish bad JSON to each queue, then assert the depth of the matching DLQ is 1. |
| 5 | Alert when either DLQ depth is above zero for 5 minutes. |

**Fix**

Declare `worker.tasks` with `x-dead-letter-exchange: ""` and `x-dead-letter-routing-key: worker.tasks.dlq`, then create that DLQ. For infinite panic loops, use a quorum queue with `x-delivery-limit` (RabbitMQ 3.8+), or count attempts in a header and dead-letter after N.

**Regression test**

A loop over the two queues: publish poison, wait, assert the DLQ depth.

## 2.4 B4: a failed tenant move is logged, then acknowledged

**Found by**

1. Read `ApplyUpdate` (`service.go:193-240`) and follow the happy path.
2. Stop at `if !moved { log ...; return nil }` (`:224-231`).
3. Ask: what state is the pair in now? The task update committed. The tenant did not move.
4. Ask: who repairs it? Nothing. The consumer acks, because `ApplyUpdate` returned nil.

**Prove it**

This one is reachable in a test even though the API cannot produce it.

1. Create a tenant and let it become `active`.
2. Insert a task by hand with status `accepted`, or reuse a task row.
3. Move the tenant to `status = 'active'` while the task is still `accepted` for a `deploy` type, so the expected in-flight status is `provisioning`.
4. Publish `done` for that task.
5. Assert: task is `done`, tenant is still `active`, and the message was acked.

**RCA**

- **Root cause:** a guard failing was treated as a business outcome ("nothing to do") instead of an error.
- **Contributing 1:** the only signal is a log line, and logs are not a control.
- **Contributing 2:** there is no invariant check that a terminal task and its tenant agree.

**Catch it earlier**

| Rung | Gate |
|---|---|
| 1 | Review question: when this `UPDATE` matches zero rows, is that a success or a bug? |
| 3 | A test that seeds the inconsistent state and asserts an error, not an ack. |
| 5 | A gauge on mismatched pairs, from a periodic query. |

**Fix**

Return an error when `!moved`, so the message retries and then lands in the DLQ loudly. A reconciler is the stronger fix: a query that finds terminal tasks whose tenant is still in flight, and repairs or reports them.

The invariant, written as SQL you can run on a schedule:

```sql
SELECT t.id, t.type, t.status, ten.status
FROM tasks t JOIN tenants ten ON ten.id = t.tenant_id
WHERE t.status IN ('done','failed')
  AND ten.status IN ('provisioning','updating','destroying');
```

**Regression test**

Seed the mismatch, publish the terminal update, assert `ApplyUpdate` returns an error and the outcome is not "ack". After the fix, the same test asserts the retry path.

## 2.5 B5: no lease on the task, so a dead worker parks the tenant

**Found by**

1. Read the worker's ack rule: it acks after both updates are confirmed (`cmd/worker/main.go:150`).
2. Ask: what happens if the worker never reaches that line and never comes back?
3. Check the schema for a lease or a deadline column (`schema.sql:17-28`). There is none.
4. Check the consumer for a reaper. There is none.

**Prove it**

```powershell
docker compose up -d
# create a tenant, then kill the worker while it holds the task
docker kill -s KILL tenant-control-plane-worker-1
docker compose stop worker
```

Wait. The task stays non-terminal and the tenant stays `provisioning`. Start the worker again and it recovers, because RabbitMQ redelivers. Leave it stopped and the tenant never moves.

**RCA**

- **Root cause:** the design covers message redelivery but not work ownership. Nobody owns an in-flight task.
- **Contributing:** the task row has no concept of "until when".

**Catch it earlier**

| Rung | Gate |
|---|---|
| 1 | Design question: who owns a task in flight, and how does that ownership expire? |
| 4 | A chaos test: kill the worker, assert recovery within the lease. |
| 5 | Alert on the age of the oldest non-terminal task. |

**Fix**

Add `lease_expires_at timestamptz` and a `lease_owner`. A worker takes the lease before the work and renews it. A reaper runs every minute and returns expired tasks to `accepted`, or marks them `failed` after N attempts.

**Regression test**

Start a worker, kill it mid-task, run the reaper, assert the task is claimable again within the lease plus one reaper interval.

## 2.6 B6: a redelivered task repeats the work

**Found by**

1. The outbox is at-least-once (section 2.1 and `broker.go:240-266`).
2. The worker is a free function: unmarshal, sleep, publish (`cmd/worker/main.go:82-151`). Nothing records "I have done this task".
3. Ask: if the same task runs twice, what is the second side effect? Here it is only duplicate updates, which the consumer absorbs. In real provisioning it is a second database.

**Prove it**

Kill the worker after `task received` is logged but before the ack, then restart it. The log shows two `task received` lines for the same task id. That is the duplicate work, before any database effect.

**RCA**

- **Root cause:** at-least-once was chosen for delivery, and the work was assumed to be repeatable without making it so.
- **Contributing:** the only dedup is on the update, one step too late.

**Catch it earlier**

| Rung | Gate |
|---|---|
| 1 | Review question: if this message is delivered twice, which side effect happens twice? |
| 3 | A test that delivers the same task twice and counts handler calls or side effects. |
| 4 | The kill test from B5, with a counter. |

**Fix**

Claim the task before the work:

```sql
INSERT INTO task_claims (task_id, owner, expires_at)
VALUES ($1, $2, now() + interval '5 minutes')
ON CONFLICT (task_id) DO NOTHING
RETURNING task_id;
```

Zero rows means someone else has it, so skip. That is the same idea as the outbox claim, applied to the work.

**Regression test**

Deliver twice, assert exactly one claim wins and one side effect happens.

## 2.7 B7: the consumer ignores cancellation

**Found by**

1. Grep for `context.Background()`.
2. Find `consumer.go:46`, inside the retry loop.
3. Ask: which shutdown does this ignore? The consumer's own, because `Handle` does not take a context at all (`consumer.go:24`).

**Prove it**

Pause Postgres, send SIGTERM to the control plane, and time the exit.

```powershell
docker pause tenant-control-plane-postgres-1
docker kill -s TERM tenant-control-plane-controlplane-1
```

The process takes up to about 16 s to exit: three 5 s attempts plus two sleeps. Instead, the process reports shutting down, then keeps retrying a dependency it is about to lose.

**RCA**

- **Root cause:** the function signature has no context, so the per-attempt timeout had to invent one.
- **Contributing:** `go vet` catches a missing `cancel`, not a missing parent.

**Catch it earlier**

| Rung | Gate |
|---|---|
| 2 | `contextcheck` flags `context.Background()` inside a function that should receive one. |
| 3 | A test that cancels the parent and asserts an early return. |

**Fix**

```go
func (c *Consumer) Handle(ctx context.Context, d amqp.Delivery) {
    attemptCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()
    ...
}
```

**Regression test**

Call `Handle` with a cancelled context and a service that blocks; assert it returns within 100 ms.

## 2.8 B8: the outbox is not first in, first out

**Found by**

1. Read the claim query (`store.go:235-241`). `ORDER BY id`.
2. Look at how `id` is made: `uuid.New()` (`service.go:53`), which is random.
3. Ask: does anything depend on order? The state machine does not, because of the conditional `UPDATE`. So this is a documentation bug, not a correctness bug, until someone assumes FIFO.

**Prove it**

Create three tenants in a row and log the publish order. It will not match the create order.

**RCA**

- **Root cause:** ordering was never an invariant, and the `ORDER BY id` was chosen to match the partial index, not to mean anything.

**Catch it earlier**

| Rung | Gate |
|---|---|
| 1 | Write the invariant down: "order is not guaranteed; the consumer is order tolerant". Then no one assumes it. |
| 3 | If order ever becomes required, a test that inserts out of order and asserts the publish order. |

**Fix**

Leave it, and say why. If order matters later, use `ORDER BY created_at, id` and add `tasks (created_at, id) WHERE published_at IS NULL`.

**Regression test**

None today. A comment and a README line are the correct control.

## 2.9 B9: thin HTTP server settings and no body limit

**Found by**

1. Read the server literal (`cmd/controlplane/main.go:43-47`). Only `ReadHeaderTimeout` is set.
2. Ask: what are the other Go defaults? [General] `ReadTimeout`, `WriteTimeout` and `IdleTimeout` default to zero, which means no limit.
3. Read `decode` (`http.go:184-190`). It decodes the body with no size cap.

**Prove it**

Open a socket, send the headers with a large `Content-Length`, then send one byte every 10 seconds. The handler waits. For the body, post 200 MB of JSON and watch memory grow.

**RCA**

- **Root cause:** one timeout was added from memory, and a zero value that means "unlimited" looks like a sensible default.
- **Contributing:** there is no constructor that sets safe defaults, so every new server has to remember four fields.

**Catch it earlier**

| Rung | Gate |
|---|---|
| 0 | One `newServer(handler)` constructor sets all four timeouts. A new server cannot be created without them. |
| 2 | `gosec` G112/G114 flags a bare `ListenAndServe`. A struct literal with missing fields is not flagged, so this is partial. |
| 3 | A config test asserts all four fields are non-zero. Cheap and exact. |

**Fix**

```go
server := &http.Server{
    Addr:              addr,
    Handler:           handler,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       15 * time.Second,
    WriteTimeout:      30 * time.Second,
    IdleTimeout:       60 * time.Second,
}
// and in the handler: r.Body = http.MaxBytesReader(w, r.Body, 1<<20)
```

**Regression test**

`TestServerTimeouts` fails if any field is zero. `TestOversizedBody` posts 2 MB and expects 413.

## 2.10 B10: the schema is applied at startup by splitting on semicolons

**Found by**

1. Read `Open` (`store.go:30-44`) and see `applySchema`.
2. Read `applySchema` (`:48-58`). It splits a string on `;` and runs each piece.
3. Ask: what breaks the split? A semicolon inside a function body, a string, or a dollar-quoted block. What happens on two instances starting at once? Both run the DDL. What happens on a rename? Nothing; `IF NOT EXISTS` silently keeps the old shape.

**Prove it**

Add a migration that creates a function with a `;` inside, restart, and watch startup fail on a partial statement.

**RCA**

- **Root cause:** the shortest path to a runnable demo was chosen, and a demo shortcut was never replaced.
- **Contributing:** `IF NOT EXISTS` makes the omission invisible, because a wrong existing schema still "applies".

**Catch it earlier**

| Rung | Gate |
|---|---|
| 3 | A CI job that applies migrations to an empty database and to the previous version. |
| 2 | `forbidigo` bans `applySchema` outside a test or a migration command. |

**Fix**

`goose` or `golang-migrate`, run as a separate step before the new binary rolls out. Every change expand/contract.

**Regression test**

CI step `migrate up` on an empty DB, then `migrate down` to the previous version, then `up` again.

## 2.11 B11: any unique violation becomes `tenant_already_exists`

**Found by**

1. Read `CreateTenant`'s error mapping (`service.go:65-70`). Any `23505` becomes `tenant_already_exists`.
2. Read `isUniqueViolation` (`store.go:81-84`). It checks the SQLSTATE only, not the constraint.
3. Ask: what else can raise `23505` in this transaction? Today only the slug index. Tomorrow, any new unique index on `tenants` or `tasks`.

**Prove it**

Add `CREATE UNIQUE INDEX ON tenants (lower(name))` in a scratch database, insert a duplicate name, and read the response. It says the slug is taken, which is false.

**RCA**

- **Root cause:** the error was classified by error class instead of by the object that failed.
- **Contributing:** there is exactly one unique index today, so the shortcut works, which is the most dangerous kind of correctness.

**Catch it earlier**

| Rung | Gate |
|---|---|
| 3 | A table-driven unit test that feeds `pgconn.PgError` values with different `ConstraintName`s and asserts the mapping. |

**Fix**

```go
func isUniqueViolationOn(err error, constraint string) bool {
    var e *pgconn.PgError
    return errors.As(err, &e) && e.Code == "23505" && e.ConstraintName == constraint
}
```

**Regression test**

Unknown constraint must map to 500 `internal_error`, not 409.

---

# 3. The prevention system

The eleven bugs are not eleven unrelated mistakes. They are three classes:

| Class | Bugs | The invariant that ends it |
|---|---|---|
| Unbounded wait | B1, B5, B7, B9 | Every wait has a deadline, and the deadline is set by the code that waits, not by its caller |
| Silent failure | B2, B3, B4, B6 | Every "I sent it" has an end-to-end proof, and every rejection has a named destination |
| Unproven guard | B8, B10, B11 | Every guard has a test that fails when the guard is removed |

So the system is three invariants, each with a mechanism. A checklist alone is not a system.

## 3.1 Rung 0: make the bug impossible

This is the part an interviewer remembers. Each row removes a place where a human can forget.

| Change | Bug it prevents | Shape |
|---|---|---|
| Move the deadline into `publishBatch` | B1 | The batch owns the budget, because the transaction wraps the batch. `Publish` derives from it. |
| One `declareQueues` policy function | B2, B3 | Every queue is declared through one helper that always sets a DLX and a delivery limit. |
| `Handle(ctx, delivery)` | B7 | The signature makes the parent context mandatory. A caller cannot forget it. |
| `newServer(handler)` constructor | B9 | All four timeouts are set in one place. There is no other way to build the server. |
| `claimTask(...)` before the work | B5, B6 | Ownership is a row with an expiry, not an assumption. |
| Migration command, not `applySchema` | B10 | The binary has no DDL path at all. |

The pattern: **remove the decision from the caller.** Every row above turns "remember to do X" into "X is the only thing you can do".

## 3.2 Rung 1: the review checklist

This is the cheapest gate and the one that actually found B1. Post it in the pull request template, not in a wiki.

1. What is the worst-case wall time of every call that touches the network or the disk?
2. Who sets the deadline for each of those calls, and what happens at the deadline?
3. If the dependency accepts the connection and then never answers, what happens?
4. If the process dies at this line, what state is left, and who repairs it?
5. If this message is delivered twice, which side effect happens twice?
6. If this `UPDATE` matches zero rows, is that success or a bug?
7. Which lock is held across which wait?
8. What does the health check **not** check, and is that the thing that breaks?
9. What is the reject policy, and where is the destination configured?
10. Which test fails if I delete this guard? Run it and see.

Question 10 is the one people skip. A guard with no failing test is a comment.

## 3.3 Rung 2: static gates

One config, run in CI and in the editor. The linters that map to these bugs:

```yaml
# .golangci.yml
linters:
  enable:
    - contextcheck    # B7: context not propagated, Background() inside a call chain
    - containedctx    # context stored in a struct, which hides its lifetime
    - fatcontext      # new context per loop iteration
    - noctx           # outbound HTTP request with no context
    - bodyclose       # response body never closed
    - gosec           # G112/G114: server timeouts
    - forbidigo       # bans a wait outside the one wrapper that owns it
    - errcheck        # ignored errors, B4's cousin
    - rowserrcheck
    - sqlclosecheck

linters-settings:
  forbidigo:
    forbid:
      - p: 'WaitContext'
        msg: 'call app.Broker.Publish; it owns the deadline'
      - p: 'applySchema'
        msg: 'use the migration command'
```

Two honest caveats:

- If you run golangci-lint v2 or later, the settings block is `linters.settings`, not `linters-settings`. The linter names are stable; the placement changed. Check the version before you paste this.
- **None of these catch B1.** `contextcheck` sees a context, and the relay does pass one. The context is just unbounded, and that is a dataflow property no common linter proves. Say that out loud if asked. The mechanism that catches B1 is the forbidden direct wait plus the test in 3.4, not the linter.

`go vet` is still worth running: its `lostcancel` analyser catches the common follow-up mistake, where someone adds a `WithTimeout` and forgets `defer cancel()`.

## 3.4 Rung 3: the small interface that makes faults testable

The relay takes a concrete `*amqp.Channel`, so nothing can be faked. One interface fixes that for every fault test at once:

```go
// publisher is the only way the relay sends a task.
type publisher interface {
    Publish(ctx context.Context, queue, messageID string, body []byte) error
}

type Relay struct {
    store *Store
    pub   publisher   // *Broker satisfies this
    log   *slog.Logger
}
```

Now each fault is a ten-line fake:

| Fake | Behaviour | Test asserts |
|---|---|---|
| `blockingPublisher` | waits for `ctx.Done()` | the batch returns `DeadlineExceeded` in time |
| `failingPublisher` | returns an error on message k | the transaction rolled back; `published_at` NULL for all 20 |
| `countingPublisher` | records every call | no duplicates inside one successful batch |
| `returningPublisher` | simulates `basic.return` | the batch fails on an unroutable message (B2) |

A fault suite is a table, so adding a bug story is adding a row:

```go
func TestRelayFaults(t *testing.T) {
    cases := []struct {
        name    string
        pub     publisher
        wantErr error
    }{
        {"blocked confirm", blockingPublisher{}, context.DeadlineExceeded},
        {"publish rejected", failingPublisher{}, errPublishRejected},
    }
    // ...
}
```

**Guard tests are not enough on their own.** Prove a test is real by breaking the guard on purpose and watching it fail. That is mutation testing; `gremlins` is the Go tool for it. Running it nightly on `internal/app` is enough, and it is the only way to answer "which test would have caught this?" with evidence instead of belief.

## 3.5 Rung 4: fault injection you can run on a laptop

Two ways, and you should know both.

**The zero-tool way.** `docker pause` freezes a container's processes. The TCP connection stays open, nothing is reset, and nothing answers. That is a truer hang than killing the process, and it reproduces B1 in one command. Do the same on Postgres to reproduce B7 and B4-style timeouts.

**The repeatable way.** `toxiproxy` sits between the app and the broker, and you switch faults on and off without touching the app:

```yaml
  toxiproxy:
    image: ghcr.io/shopify/toxiproxy:2.11.0
    ports: ["8474:8474", "5673:5673"]
    profiles: ["faults"]
```

```sh
toxiproxy-cli create rabbit -l 0.0.0.0:5673 -u rabbitmq:5672
toxiproxy-cli toxic add rabbit -t timeout -a timeout=0   # data stops, socket stays open
# run the app with AMQP_URL=amqp://tenants:tenants@toxiproxy:5673/
```

[General] With `timeout=0` the toxic delays data until you remove it and does not close the connection. That is exactly the B1 scenario, and it is reproducible in CI.

A small matrix is enough:

| Fault | Where | Bug it exercises | Expected result |
|---|---|---|---|
| `timeout=0` | relay to broker | B1 | batch deadline fires; `published_at` unchanged |
| `reset_peer` | worker to broker | B5, B6 | socket closes; task is redelivered; one duplicate is possible |
| `timeout=0` | app to Postgres | B7, B4 | attempts fail; retry then DLQ; shutdown still bounded |
| delete queue | broker | B2 | publish fails loudly after the `mandatory` fix |
| poison body | task queue | B3 | message lands in `worker.tasks.dlq` |

Run the top three in CI on a nightly schedule, not on every push. They take minutes, and a slow gate gets bypassed.

## 3.6 Rung 5: the metrics that turn a silent hang into a page

Every bug above was silent. Silence is a metric problem, not a logging problem. Export these:

| Metric | Type | Source |
|---|---|---|
| `tenant_outbox_oldest_unpublished_seconds` | gauge | `SELECT COALESCE(EXTRACT(EPOCH FROM now() - min(created_at)),0) FROM tasks WHERE published_at IS NULL` |
| `tenant_outbox_unpublished_total` | gauge | `SELECT count(*) FROM tasks WHERE published_at IS NULL` |
| `tenant_task_oldest_nonterminal_seconds` | gauge, by status | `SELECT status, EXTRACT(EPOCH FROM now() - min(created_at)) FROM tasks WHERE status IN ('accepted','in_progress') GROUP BY status` |
| `tenant_publish_confirm_seconds` | histogram | around `Publish` |
| `tenant_update_apply_total` | counter, by outcome | `applied` / `stale` / `error` |
| `tenant_task_mismatch_total` | gauge | the B4 query |
| `tenant_dlq_messages` | gauge, by queue | RabbitMQ exporter or the management API |
| `pg_idle_tx_seconds` | gauge | `SELECT COALESCE(max(EXTRACT(EPOCH FROM now()-xact_start)),0) FROM pg_stat_activity WHERE state='idle in transaction'` |

Alerts, with a reason for each `for`:

```yaml
- alert: OutboxStalled
  expr: tenant_outbox_oldest_unpublished_seconds > 30
  for: 2m          # one slow batch is not a page; two minutes is a stall

- alert: ConfirmsStopped
  expr: (increase(tenant_publish_confirm_seconds_count[5m]) or vector(0)) == 0
        and tenant_outbox_unpublished_total > 0
  for: 5m          # B1: work exists, no confirm returned

- alert: TaskStuck
  expr: tenant_task_oldest_nonterminal_seconds > 600
  for: 10m         # B5: a worker took it and never came back

- alert: DLQNotEmpty
  expr: tenant_dlq_messages > 0
  for: 5m          # B3, B4: a named destination that nobody drains

- alert: TaskTenantMismatch
  expr: tenant_task_mismatch_total > 0
  for: 15m         # B4: task terminal, tenant still in flight
```

Why these and not CPU: every one of them is an **absence** detector. `ConfirmsStopped` fires when a signal that should always be there disappears. That is the shape of a hang, and it is invisible to a CPU graph.

## 3.7 Rung 2 to 4 in CI, cheapest first

Order matters, because a slow pipeline gets bypassed.

| Stage | Time budget | Command | Catches |
|---|---|---|---|
| 1. Format | 2 s | `gofmt -l .` | style, merge noise |
| 2. Vet and lint | 15 s | `go vet ./...` + `golangci-lint run` | B7, B9 partly, ignored errors |
| 3. Unit and fault tests | 10 s | `go test -race ./...` including the fake publisher suite | B1, B2 logic, B11 |
| 4. Integration | 90 s | `docker compose --profile tools run --rm check` | real broker, duplicates, DLQ |
| 5. Nightly faults | 10 min | toxiproxy matrix from 3.5 | B1 end to end, B5, B6 |
| 6. Mutation (weekly) | 20 min | `gremlins unleash ./internal/app` | guards with no failing test |

Stages 1 to 4 are already in `scripts/check.sh` except the linter and the fault suite. Stages 5 and 6 are the new work, and they are the ones that answer "how would you have caught it earlier".

---

# 4. Coverage scorecard

Where each bug was found, where it *could* have been found, and what is still not covered.

| Bug | Found at | Could be caught at | Automated gate | Residual risk |
|---|---|---|---|---|
| B1 no publish timeout | Rung 1, reading | Rung 0 | budget inside `Publish` + forbidigo + blocking fake | a slow broker now fails batches instead of hanging; tune the budget |
| B2 unroutable message | Rung 1, flag semantics | Rung 0 | `mandatory` + `NotifyReturn` | a queue deleted mid-flight still loses that one message |
| B3 no DLQ on tasks | Rung 1, comparing two declares | Rung 0 | one queue-policy helper + DLQ depth test | a quorum delivery limit needs RabbitMQ 3.8+ |
| B4 swallowed move | Rung 1, reading the branch | Rung 3 | return error + seeded-state test + mismatch alert | a reconciler is still the real fix |
| B5 no lease | Rung 1, design | Rung 4 | kill test + reaper | reaper interval sets the worst recovery time |
| B6 duplicate work | Rung 1, design | Rung 3 | duplicate-delivery test with a counter | only as good as the work's own idempotency |
| B7 ignored cancellation | Rung 2 | Rung 2 | `contextcheck` + signature change | in-flight DB calls still take up to 5 s |
| B8 non-FIFO outbox | Rung 1 | Rung 1 | a written invariant | someone may assume order anyway |
| B9 HTTP settings | Rung 2 | Rung 3 | constructor + config test | slow-loris through the body is still possible under 1 MB |
| B10 schema at startup | Rung 1 | Rung 3 | migration CI job | a bad migration still needs a rollback plan |
| B11 error mapping | Rung 1 | Rung 3 | constraint-name unit test | new constraints need the same discipline |

Note the shape: **nine of eleven are findable at rung 1**, by reading with the right questions. Two are caught by a static tool. Only one needs chaos. That is why a review checklist is the highest-value artefact here, and why "we would add monitoring" is a weak answer on its own.

# 5. Build order, by risk per hour

Do not build all of section 3. Build these five, in this order.

| Step | Effort | Work | Kills |
|---|---|---|---|
| 1 | Half day | `publisher` interface, batch budget, three fake-based fault tests | B1, and it unlocks every later fault test |
| 2 | Half day | `mandatory` publish, one queue-policy helper, DLQ for `worker.tasks` | B2, B3 |
| 3 | One day | `Handle(ctx, ...)`, migration tool, server constructor, body limit | B7, B9, B10 |
| 4 | One day | `lease_expires_at`, claim before work, reaper | B5, B6 |
| 5 | Half day | The eight metrics and five alerts from 3.6 | all of them, after the fact |
| 6 | Nightly | toxiproxy matrix, weekly mutation run | regressions in all of the above |

Step 1 is deliberately first: it is the smallest change that makes the invisible visible, and it turns "I would test it" into a test that runs in ten seconds.

# 6. The interview script

## 6.1 When they ask "which tool caught it?"

> "None caught it. I found it by reading: for every call that can block, I ask for the worst-case wall time. This wait took the process context, which only carries the shutdown signal, so the ceiling was 'until the broker answers'. I proved it by freezing the broker with `docker pause` instead of killing it, because a killed broker closes the socket and returns an error. With the broker frozen, the transaction sat idle for minutes, no error was logged, and `/healthz` still returned 200.
>
> The root cause is that the deadline lived at the call site, and only one of the two callers remembered it. So I moved the budget into `publishBatch`, banned direct waits with `forbidigo`, and added a fake publisher that blocks, so the test fails if the batch exceeds its budget. No linter catches an unbounded context; the fix has to be structural."

That is about 30 seconds. It has a method, a proof, a root cause, and a guard. It also admits the tool limit, which is what makes it credible.

## 6.2 Likely follow-ups

| Question | Answer shape |
|---|---|
| "Why not a linter or SonarQube?" | Proving a context has a deadline is dataflow analysis. Common Go linters check shapes, not bounds. I use them for the neighbours (B7, B9), not for this. |
| "How do you know the alert works?" | I fire the fault in staging with toxiproxy and watch it page. An untested alert is a guess. |
| "Isn't this too much for 1,900 lines?" | Before shipping I would add two things only: the interface and the budget. The rest is ordered by risk per hour, and the table says which. |
| "Which would you fix first?" | B1, because it is silent and it freezes the product. Then B2, because it loses work. Then B3, because the queue's declared policy and its actual policy disagree. |
| "What is the general lesson?" | A missing error is not health. Every wait needs a ceiling, and every guard needs a test that fails when you delete it. |

## 6.3 What not to say

- "SonarQube caught it." It did not, and one follow-up ends the story.
- "We would add chaos engineering." Only say it if you ran the `docker pause` experiment. Otherwise say "I would freeze the dependency and watch the transaction table".
- "I would add 100% coverage." Coverage counts lines, not bounds. A test can call `publishBatch` and pass while the bug is present, if the broker is healthy.
- "It is fine because the context is cancelled on SIGTERM." That bounds shutdown, not the broker.

## 6.4 One line to remember

> "I do not look for tools that catch bugs. I look for the question that finds the bug, then I make the answer structural."

---

## Appendix: the three experiments worth memorising

Run these once, so the numbers are yours.

1. **Frozen broker.** `docker pause` the broker, create a tenant, then read `pg_stat_activity`. Note the age of the idle transaction and that no error appears. That is B1 in one screenshot.
2. **Deleted queue.** `rabbitmqctl delete_queue worker.tasks`, create a tenant, then read `published_at`. It is set even though nothing holds the message. That is B2.
3. **Killed worker.** Create a tenant, `docker kill` the worker mid-task, and leave it stopped. The task never finishes and the tenant never moves. That is B5, and B6 comes from the same run with a log counter.


