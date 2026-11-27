# Tenant Control Plane: Interview Notes

**Repo:** `tenant-control-plane-go`, commit `6b161b1` (18 Nov 2026).
**Code read on:** 27 Nov 2026.
**Replaces:** section 1 of `interview/outsystems-backend-script.md` and its Q&A.
**Status:** all flows are listed. Only Flow 1 is written in full. I stop there for your review.

## How to read this

1. Read section 0 once. It says where the old script is wrong and where the code is weak. You say these before the interviewer finds them.
2. Read section 1 once. It is the model to keep in your head: two tables, three queues, two state machines.
3. Rehearse section 3 out loud. It is the only flow you must explain in detail.
4. Every claim has a file and a line. Open that file when you say the claim.

Labels used below:

- `[Code]` means the repository shows it. File and line follow the claim.
- `[General]` means tool or protocol knowledge. It is not from this repository.
- `[Assumption]` means my guess about why the author chose it. The code gives no reason.

---

# 0. What changed, and what is wrong

## 0.1 The old script disagrees with the code in six places

| # | The old script says | The code says | Say this instead |
|---|---|---|---|
| 1 | Q12: a live test runs the worker with `--duplicate --reorder` | `TestDuplicateAndStaleUpdates` publishes the duplicate and the late update by hand over AMQP (`internal/app/integration_test.go:315-351`). No test starts the worker with flags. `scripts/check.sh:15` runs `go test` only. | "A live test publishes a duplicate and a late update by hand. The worker flags are for a manual demo." |
| 2 | Q10: a redelivered `done` is caught as a duplicate `message_id` | The worker makes new UUIDs on every delivery (`cmd/worker/main.go:101`, `:106`). The second `done` has a new `message_id`. The status guard rejects it (`internal/app/store.go:294`). | "The status guard blocks it. `last_message_id` catches the same message, not a second run." |
| 3 | Q3: a slow broker "can block the API" | The relay locks only unpublished `tasks` rows (`internal/app/store.go:238-241`). The API inserts task rows and updates `tenants`, so it never waits on those rows. | "It holds one connection and slows the outbox. It does not block tenant writes." |
| 4 | "about 1,900 lines of Go" | 2,189 lines, 1,917 non-blank, 448 of them tests. | "About 1,900 non-blank lines, and 1,500 of them are not tests." |
| 5 | 1.1: the relay "publishes them ... and marks them published" | The publish and the mark run inside one database transaction (`internal/app/broker.go:240-266`). | "One transaction wraps up to twenty publishes and their marks." |
| 6 | "Bad JSON and unknown tasks go to a dead-letter queue" | True only for `controlplane.task-updates` (`internal/app/broker.go:99-104`). `worker.tasks` has no dead-letter target (`internal/app/broker.go:93`). | "The update consumer dead-letters. The worker's task queue does not, so a bad task message is dropped." |

## 0.2 Bugs and gaps in the design

Severity is mine. Read the "what happens" column as the thing to volunteer.

| # | Problem | Where | What happens | Fix |
|---|---|---|---|---|
| B1 | No timeout on the publish confirm | `broker.go:130` waits on the relay's context. That context has no deadline (`cmd/controlplane/main.go:27`). | The broker stops answering. The relay blocks with an open transaction and 20 row locks. No error returns, so nothing is logged. The outbox stops. | Wrap each publish in `context.WithTimeout`, for example 2 s. |
| B2 | An unroutable task message is confirmed, then lost | `broker.go:118` publishes with `mandatory=false`. The mark follows at `:262`. | `worker.tasks` is deleted or renamed. RabbitMQ drops the message and still confirms. The relay sets `published_at`, so the task is never retried and stays `accepted`. | `mandatory=true`, then check the returned message, or alert on tasks older than N minutes. |
| B3 | The task queue has no DLQ, and the worker has no retry ceiling | `broker.go:93` declares `worker.tasks` with no arguments. `cmd/worker/main.go:94` drops bad JSON. `:87` requeues a panic. | A bad task message is lost. A task that always panics is requeued forever. | Give `worker.tasks` a dead-letter target and count attempts. |
| B4 | A failed tenant move is logged, then acknowledged | `internal/app/service.go:224-231` logs and returns nil. | The task becomes `done`, the tenant stays `provisioning` or `updating`, and the consumer acks. Nothing retries. Only reachable if the tenant left the in-flight status by another path. The API cannot do that today. | Return an error, or run a reconciler that repairs the pair. |
| B5 | No lease and no reaper | Not found in code. | A worker dies for good. The task stays `in_progress` and the tenant stays `provisioning` forever. | A lease deadline on the task, and a reaper that requeues expired leases. |
| B6 | A redelivered task repeats the side effect | `broker.go:240-266` gives at-least-once delivery. The worker just sleeps and publishes (`cmd/worker/main.go:82-151`). | Real provisioning would run twice: two databases, two DNS records. The consumer dedups the update, not the work. | Make the real work idempotent, or take a lease before the work. |
| B7 | The consumer ignores cancellation | `internal/app/consumer.go:46` uses `context.Background()`. | On shutdown an attempt keeps running. With three attempts and two sleeps, up to about 16 s. | Derive the attempt context from the consumer context. |
| B8 | The outbox is not first in, first out | `internal/app/store.go:239` orders by `id`, a random UUID. | Batches are in random order. Order does not matter here because of the conditional update, but do not claim FIFO. | `ORDER BY created_at, id` if order ever matters. |
| B9 | Thin HTTP server settings | `cmd/controlplane/main.go:43-47` sets only `ReadHeaderTimeout`. `http.go:184` has no body limit. | A slow or huge request holds a connection. | Add read, write and idle timeouts, plus `http.MaxBytesReader`. |
| B10 | Schema applied at startup, split on `;` | `internal/app/store.go:48-58`. | A semicolon inside a function body or a string breaks startup. There is no version, no order and no rollback. | A migration tool, run as its own step. |
| B11 | Any unique violation becomes `tenant_already_exists` | `internal/app/service.go:66-67` and `store.go:81-84`. | Today only the slug index can fire (`schema.sql:7`). A second unique index would report the wrong code. | Check the constraint name, not just SQLSTATE `23505`. |

Three things the code does well, and you should say them too:

1. The tenant move and the task update are in one transaction, so you never see `active` with the task still `accepted` (`service.go:196-237`).
2. The consumer reads the tenant id from the task row, not from the message, so a message cannot name a tenant (`store.go:296`, `service.go:217-220`).
3. The database decides the race, not the application: the unique index for slugs, and one conditional `UPDATE` for updates.

---

# 1. The system in one page

## 1.1 Two binaries, one module

- `controlplane` serves HTTP, runs the relay and runs the update consumer (`cmd/controlplane/main.go:43-64`).
- `worker` consumes `worker.tasks` and answers on `controlplane.task-updates` (`cmd/worker/main.go:79`).
- One image holds both binaries (`Dockerfile:10-16`). Compose runs one of each (`compose.yaml:42-72`).

## 1.2 Two tables

`tenants` (`internal/app/schema.sql:5-15`):

| Column | Meaning |
|---|---|
| `id uuid` | primary key, made by the API |
| `slug text` | `UNIQUE`, and a `CHECK` for 3-28 lowercase characters |
| `name text` | `btrim(name) <> ''` |
| `status text` | one of six values, checked in the database |
| `version integer` | starts at 1, goes up by one on every tenant change |
| `created_at`, `updated_at` | timestamps |

`tasks` (`internal/app/schema.sql:17-28`):

| Column | Meaning |
|---|---|
| `id uuid` | primary key, and also the AMQP `message_id` |
| `tenant_id uuid` | foreign key to `tenants` |
| `type text` | `deploy`, `update` or `destroy` |
| `status text` | `accepted`, `in_progress`, `done` or `failed` |
| `error text` | reason when the task failed |
| `last_message_id uuid` | the last update applied to this task |
| `published_at timestamptz` | `NULL` means "not sent to the broker yet" |

The last row is the outbox. The file says it in one comment: `published_at IS NULL` means the task still has to go to the broker (`schema.sql:2-3`). There is no separate outbox table.

The relay's index is partial, so it only holds rows that still need sending: `CREATE INDEX tasks_unpublished ON tasks (id) WHERE published_at IS NULL` (`schema.sql:30`).

## 1.3 Three queues, no exchanges

All messaging uses the default exchange `""`. A routing key that equals the queue name delivers to that queue, so nothing declares an exchange or a binding (`broker.go:20-22`, `:118`). A queue is a named buffer on the broker, and the default exchange is the built-in one that routes by queue name.

| Queue | Declared | Dead-letter target |
|---|---|---|
| `worker.tasks` | durable (`broker.go:15`, `:93`) | none |
| `controlplane.task-updates` | durable, with `x-dead-letter-*` (`broker.go:99-104`) | `controlplane.task-updates.dlq` |
| `controlplane.task-updates.dlq` | durable (`broker.go:96`) | none |

Three words to define once:

- A **dead-letter queue** holds messages a consumer rejected, so they are neither lost nor retried forever. The update queue points at the DLQ with `x-dead-letter-*` arguments (`broker.go:99-104`).
- A **publisher confirm** is the broker answer that it has taken responsibility for a message. Step 8 shows where the code waits for it.
- **Prefetch** is how many unacknowledged messages the broker may push to one consumer at a time. Step 10 shows the worker value.

## 1.4 Two state machines

Tenant (`internal/app/model.go:114-130`):

| Task type | Tenant must be | Tenant becomes while running | Tenant becomes when done |
|---|---|---|---|
| `deploy` | (the create makes it) | `provisioning` | `active` |
| `update` | `active` | `updating` | `active` |
| `destroy` | `active` or `failed` | `destroying` | `destroyed` |

Any terminal task with status `failed` moves the tenant to `failed`, whatever the task type (`model.go:48-53`).

Task (`internal/app/store.go:292-295`):

- `in_progress` is allowed only from `accepted`.
- `done` and `failed` are allowed from `accepted` or `in_progress`.
- Every other combination changes zero rows and is ignored.

## 1.5 The message path in one sentence

The API writes the tenant and a task in one transaction, the relay publishes the task after the commit, the worker answers on a second queue, and one conditional `UPDATE` applies the answer and moves the tenant in the same transaction.

---

# 2. All the flows

Only the flows the code actually has. Reads are included because an interviewer will ask what the client polls.

| # | Flow | Starts with | Ends when | Status |
|---|---|---|---|---|
| F1 | Create a tenant, end to end | `POST /v1/tenants` | tenant `active` or `failed` | **written below** |
| F2 | Rename a tenant | `PATCH` with `name` and `version` | tenant `active` or `failed` | not written |
| F3 | Delete a tenant | `DELETE` | tenant `destroyed` or `failed` | not written |
| F4 | Read paths | `GET` tenant, task, lists, `/healthz` | response sent | not written |
| F5 | Duplicate update | the same `message_id` twice | second copy acked as stale | not written |
| F6 | Out-of-order update | `done` before `in_progress` | late copy ignored | not written |
| F7 | Failing update | database error, unknown task, bad JSON | dead-letter queue | not written |
| F8 | Worker crash before its ack | broker redelivers the task | task converges | not written |
| F9 | Startup and shutdown | process start, then SIGTERM | goroutines stop | not written |
| F10 | Broker down | a publish fails | retry loop, no loss | not written |

F5 to F8 are variants of the same consumer step. They get their own diagrams later because the failures differ, not the happy path.

---

# 3. Flow 1: create a tenant, end to end

This flow uses every part of the system once. If you can draw this, you can draw the rest.

Dummy values used below:

- tenant id `11111111-1111-1111-1111-111111111111`
- task id `22222222-2222-2222-2222-222222222222`
- first update `message_id` `33333333-3333-3333-3333-333333333333`
- second update `message_id` `44444444-4444-4444-4444-444444444444`

## 3.1 The diagram

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as Control plane, HTTP
    participant P as Postgres
    participant R as Relay
    participant Q as RabbitMQ
    participant W as Worker
    participant K as Update consumer

    C->>A: POST /v1/tenants, slug acme, name Acme Inc
    A->>A: validateSlug, validateName
    A->>P: BEGIN
    A->>P: INSERT tenants, status provisioning, version 1
    A->>P: INSERT tasks, type deploy, status accepted, published_at NULL
    A->>P: COMMIT
    A-->>C: 202 Accepted, Location /v1/tenants/1111...

    Note over R: first pass at startup, then every 200 ms
    R->>P: BEGIN
    R->>P: SELECT id, tenant_id, type, status WHERE published_at IS NULL ORDER BY id LIMIT 20 FOR UPDATE SKIP LOCKED
    R->>Q: PUBLISH to queue worker.tasks, persistent, message_id is the task id
    Q-->>R: basic.ack, the publisher confirm
    R->>P: UPDATE tasks SET published_at = now()
    R->>P: COMMIT

    Q->>W: push one task, prefetch 1, manual ack
    W->>W: pause 200-600 ms
    W->>Q: PUBLISH to controlplane.task-updates, status in_progress, message_id m1
    Q-->>W: confirm

    Q->>K: push one update, prefetch 4, manual ack
    K->>P: BEGIN, UPDATE tasks accepted to in_progress
    K->>P: COMMIT
    K->>Q: basic.ack

    W->>W: pause 200-600 ms
    W->>Q: PUBLISH to controlplane.task-updates, status done, message_id m2
    Q-->>W: confirm
    W->>Q: basic.ack, the task message

    Q->>K: push the update
    K->>P: BEGIN, UPDATE tasks to done
    K->>P: UPDATE tenants to active, version plus 1, WHERE status provisioning
    K->>P: COMMIT
    K->>Q: basic.ack

    C->>A: GET /v1/tenants/1111...
    A->>P: SELECT the row
    A-->>C: 200, status active, version 2
```

## 3.2 The steps

### Step 1. The client asks for a tenant

- **Who:** the client. **Trigger:** a user action. There is no server-side trigger.
- **Input:** `POST /v1/tenants`, `Content-Type: application/json`, body `{"slug":"acme","name":"Acme Inc"}`.
- **Tenant identity:** none yet. The server makes the tenant. No header is read for identity: auth is not found in code.
- **Why this shape:** the client sends only what it knows. The id and the status are server decisions.

### Step 2. The API validates before it touches the database

- **Who:** `API.handleTenants` (`internal/app/http.go:35-51`). **Trigger:** the request.
- **Input to output:** `decode` reads the JSON (`http.go:184-190`). Unknown fields are ignored and the body has no size limit (B9). `validateSlug` applies `^[a-z][-a-z0-9]{1,26}[a-z0-9]$` (`model.go:161-168`), so 3 to 28 characters. `validateName` rejects a whitespace-only name (`model.go:170-175`).
- **On failure:** 400 with `{"error":{"code":"validation_error","message":"..."}}` (`http.go:241-253`). No row is written, so there is nothing to clean up.
- **Why validate twice:** the regex is checked here for a clear error, and the `CHECK` in `schema.sql:7-8` is the final guard. [Assumption] The duplicate is deliberate, because a direct SQL write must also be safe.

### Step 3. The service makes the ids and the two rows

- **Who:** `Service.CreateTenant` (`internal/app/service.go:37-72`).
- **What it builds:** `uuid.New()` for the tenant (`:46`) and again for the task (`:53`). Tenant status `provisioning`, version `1` (`:49-50`). Task type `deploy`, status `accepted` (`:55-56`). The task has no `published_at`, so it starts as unsent.
- **Why two ids and not one:** the tenant outlives the task. A tenant has many tasks over its life, and `GET /v1/tasks?tenant_id=...` lists them (`http.go:115-142`).

### Step 4. One transaction writes both rows

- **Who:** `Store.withTx` (`internal/app/store.go:68-79`). **Trigger:** the service call.
- **Transaction:** starts at `pool.Begin` (`:69`). Both inserts use the same `*pgx.Tx` because `DB` is the shared query surface (`store.go:19-24`). Commit at `:78`. On any error, the deferred `Rollback` at `:73` discards both.
- **The SQL, exactly:**

```sql
INSERT INTO tenants (id, slug, name, status, version)
VALUES ($1, $2, $3, $4, $5)
RETURNING created_at, updated_at;
-- $1 = 11111111-1111-1111-1111-111111111111
-- $2 = 'acme', $3 = 'Acme Inc', $4 = 'provisioning', $5 = 1

INSERT INTO tasks (id, tenant_id, type, status)
VALUES ($1, $2, $3, $4)
RETURNING created_at, updated_at;
-- $1 = 22222222-2222-2222-2222-222222222222
-- $2 = 11111111-1111-1111-1111-111111111111
-- $3 = 'deploy', $4 = 'accepted'
```

- **Locks open:** the new tenant row is locked by the insert. The task insert takes a `FOR KEY SHARE` lock on that tenant row for the foreign key check, and the transaction already owns the row, so it does not wait. [General]
- **Locks end:** at `COMMIT`.
- **Success:** both rows are visible to every other connection. Neither the broker nor the worker has heard anything yet.
- **Failure:** a taken slug raises `23505` on the unique index (`schema.sql:7`). `isUniqueViolation` matches the SQLSTATE (`store.go:81-84`), and the service returns 409 `tenant_already_exists` (`service.go:66-67`). Because the insert is inside the transaction, the task row is rolled back too, so a rejected create leaves nothing behind. `TestConcurrentCreateOneWinner` proves this with 20 racers: exactly one 202 and nineteen 409 (`integration_test.go:233-265`).
- **Why the database decides:** check-then-insert has a gap between the check and the insert. The unique index has no gap.

### Step 5. The API answers 202

- **Who:** `handleTenants` (`http.go:50-51`). **Output:** status `202 Accepted`, header `Location: /v1/tenants/11111111-1111-1111-1111-111111111111`, and this body:

```json
{
  "tenant": {
    "id": "11111111-1111-1111-1111-111111111111",
    "slug": "acme",
    "name": "Acme Inc",
    "status": "provisioning",
    "version": 1,
    "created_at": "2026-11-27T10:00:00.000Z",
    "updated_at": "2026-11-27T10:00:00.000Z"
  },
  "task": {
    "id": "22222222-2222-2222-2222-222222222222",
    "tenant_id": "11111111-1111-1111-1111-111111111111",
    "type": "deploy",
    "status": "accepted",
    "created_at": "2026-11-27T10:00:00.000Z",
    "updated_at": "2026-11-27T10:00:00.000Z"
  }
}
```

- **Why 202:** the work is accepted and not done. 201 would say the tenant is ready. The code has no comment on this, but the README states the same rule (`README.md:78`).
- **Why the body has both objects:** the client can poll the tenant for state and the task for progress and error, without a second discovery call.
- **`error` is absent** because the field is `omitempty` (`model.go:70`). Absent is not `null`; the client must treat both as "no error".
- **Timestamps:** the API always writes milliseconds and `Z` (`model.go:230-234`), not Go's default format.

### Step 6. The relay wakes up on a timer

- **Who:** `Relay.Run` in the control plane (`broker.go:217-235`). **Trigger:** a ticker, not a notification.
- **When:** one pass at startup (`:218`), then every 200 ms (`:222`, `:229`).
- **Why a poll:** it needs no extra infrastructure and the code is short. The cost is a query every 200 ms per control-plane instance, whether or not there is work (`:222`). The README names `LISTEN/NOTIFY` as the upgrade (`README.md:229`). The code gives no reason for 200 ms. [Assumption] It is a deliberately small latency ceiling.
- **Order and batch size:** up to 20 rows (`:242`), ordered by `id`, which is a random UUID (B8). Ordering is irrelevant later because of the conditional `UPDATE`.
- **Tenant identity:** the relay does not care. It copies `tenant_id` from the row into the message.

### Step 7. The relay claims the batch and locks it

- **Who:** `claimUnpublished` (`store.go:234-259`), inside `publishBatch`'s transaction (`broker.go:241`).
- **Trigger:** the timer from step 6.
- **The SQL, exactly:**

```sql
SELECT id, tenant_id, type, status
FROM tasks
WHERE published_at IS NULL
ORDER BY id
LIMIT $1            -- 20
FOR UPDATE SKIP LOCKED;
```

- **What the locks do:** each returned row is locked until the transaction ends. A second relay running at the same time skips those rows instead of waiting, so two relays take disjoint batches (`store.go:241`).
- **Why `SKIP LOCKED`:** without it, a second relay would wait for the first and the outbox would drain one batch at a time. With it, the batch is safe to parallelise.
- **Cost:** the transaction stays open for up to 20 publishes, so a row can be locked for seconds while the broker is slow. That is the honest weakness of this design (`README.md:229-232`).
- **Output:** a slice of `OutboxTask` (`store.go:227-232`), with the status at claim time, `accepted`.

### Step 8. The relay publishes one message per task and waits for the confirm

- **Who:** `Relay.publishBatch` (`broker.go:247-259`) calls `Broker.Publish` (`:110-139`).
- **How the next component gets it:** a **push**. The broker pushes to a worker that has credit (`broker.go:182`, `:198-203`). The relay does not know which worker.
- **The message:**

```text
exchange:      ""            (default exchange)
routing key:   worker.tasks
content_type:  application/json
delivery_mode: 2             (persistent)
message_id:    22222222-2222-2222-2222-222222222222
timestamp:     2026-11-27T10:00:00Z
body:          {"id":"22222222-...","type":"deploy",
                "tenant_id":"1111...","status":"accepted"}
```

- **The body** is `TaskEvent` (`model.go:77-82`). It carries only what the worker needs. There is no reply address in the message; the worker's answer queue is a constant in the code (`broker.go:16`).
- **Why the task id is also the `message_id`:** one task produces one initial message, so the id is stable and traceable. It is not the dedup key for the consumer; the update messages carry their own ids.
- **The confirm:** `ch.Confirm(false)` once at connection setup (`broker.go:68`), then `PublishWithDeferredConfirmWithContext` (`:118`) and `WaitContext` (`:130`). A `false` ack returns an error (`:135-137`).
- **Why wait for it:** a successful socket write is not proof that the broker took the message. The confirm is the broker's promise. [General] Without it, a broker crash right after the write loses the message and the relay would still mark it sent.
- **Cost:** one network round trip per message, and the relay serialises all publishes behind one mutex on one channel (`broker.go:111-112`). At this size that is fine; at volume it is the first thing to replace.
- **If the broker is down:** `ensureLocked` tries to dial (`:53-76`), fails, and the error rolls back the whole batch. Nothing is marked, so nothing is lost. The next tick retries. There is no backoff, so the log fills at five lines a second until the broker returns.
- **If the broker never answers:** the confirm wait uses the relay's context, which has no deadline (`cmd/controlplane/main.go:27`). The relay blocks with the transaction open. This is B1.

### Step 9. The relay marks the row and commits

- **Who:** `markPublished` (`store.go:261-264`), then `tx.Commit` (`store.go:78`).
- **The SQL:** `UPDATE tasks SET published_at = now() WHERE id = $1`, run inside the same transaction (`broker.go:260`).
- **Why inside the transaction:** the mark and the other nineteen marks become visible together. A crash before the commit discards all of them, and the next pass republishes the whole batch.
- **The exact hazard:** the confirm and the commit are two different systems, so they cannot be atomic. A crash in the gap republishes a message that was already sent. That is the whole reason this design is at-least-once. Say it in these words: "the confirm and the mark are not atomic, so a duplicate is possible, and the consumer must absorb it."
- **Why this is still better than a dual write:** the alternative is publishing before the business commit, which can send a message for a tenant that was rolled back. Here the message can repeat; it can never describe a row that does not exist.
- **Success:** the task row shows `published_at` set. The message is on the queue. No other component has confirmed anything yet.

### Step 10. RabbitMQ pushes the task to a worker

- **Who:** the broker, to the worker. **Trigger:** the worker has credit.
- **Handoff:** push, not poll. `Consume` with `autoAck=false` (`broker.go:182`) and `Qos(1, 0, false)` (`:178`, called with `1` from `cmd/worker/main.go:79`).
- **Batch size:** one unacknowledged task per worker. A second task is not pushed until the first is acked or nacked.
- **Order:** no guarantee once there is more than one worker, because workers compete on one queue. [General] This design does not need order; the updates are idempotent and order-tolerant.
- **Why prefetch 1:** the simulated work takes hundreds of milliseconds and the point is to watch one task at a time. [Assumption] The code gives no reason. With prefetch 20, one worker would buffer 20 tasks and the "worker died with work in hand" story becomes harder to see.
- **Ack rule:** the worker acks only after both update publishes are confirmed (`cmd/worker/main.go:149-150`). That is what makes a worker crash redeliver the task instead of losing it.

### Step 11. The worker does the work and reports `in_progress`

- **Who:** `worker.handle` (`cmd/worker/main.go:82-151`).
- **Input:** the `TaskEvent` body. It is unmarshalled at `:92`. Bad JSON is dropped, not dead-lettered, because this queue has no DLQ (B3, `:94`).
- **What it builds:** two update messages, each with a fresh `uuid.New()`: progress at `:100-104` and terminal at `:105-109`.
- **Order of actions:** pause for a random 200 to 600 ms (`:115`, `pause` at `:169-176`), publish progress (`:132`), pause again (`:136`), publish the terminal message (`:137`). Total simulated work is 400 to 1200 ms.
- **The progress message:**

```text
exchange:     ""
routing key:  controlplane.task-updates
delivery_mode: 2
message_id:   33333333-3333-3333-3333-333333333333
body:         {"message_id":"33333333-...","task_id":"2222...",
               "status":"in_progress"}
```

- **Why a separate message for progress:** the client may poll the task and show "in progress". It costs one publish and one database update per task.
- **Why a fresh `message_id` per message:** the consumer uses it to tell a replayed message from a new one. Reusing the task id would make the progress message look like a duplicate of the initial one.
- **On publish failure:** `requeue` (`:163-167`) sleeps one second and nacks with `requeue=true`. The task comes back and the worker runs it again from the start. Nothing is lost; work may repeat (B6).
- **Tenant identity:** the worker logs `tenant_id` (`:98`) and otherwise ignores it. It does not choose a database or a schema by tenant, because there is only one database.

### Step 12. The update consumer receives the message

- **Who:** `Broker.Consume` on `controlplane.task-updates`, started at `cmd/controlplane/main.go:58-64`.
- **Handoff:** push. Prefetch is 4 (`main.go:61`, applied at `broker.go:178`), but `handle(delivery)` is called on the consuming goroutine in a loop (`broker.go:198-203`), so only one update is processed at a time and four can wait in memory.
- **Why 4 and not 1:** updates are quick, so a small buffer hides the round trip. [Assumption] The code gives no reason. Because handling is sequential, the prefetch does not increase parallelism.
- **Order:** whatever the queue gives. Correctness does not depend on it (step 16 and F6).

### Step 13. The consumer applies `in_progress` in one transaction

- **Who:** `Consumer.Handle` (`internal/app/consumer.go:24-77`) calls `Service.ApplyUpdate` (`service.go:193-240`).
- **Transaction:** `withTx` (`store.go:68-79`). One statement inside it.
- **The SQL, exactly:**

```sql
UPDATE tasks
SET status = $2,
    error = NULLIF($3::text, ''),
    last_message_id = $4,
    updated_at = now()
WHERE id = $1
  AND (last_message_id IS NULL OR last_message_id <> $4)
  AND (
    ($2 = 'in_progress' AND status = 'accepted')
    OR ($2 IN ('done','failed') AND status IN ('accepted','in_progress'))
  )
RETURNING tenant_id, type;
-- $1 = 22222222-... (task id)
-- $2 = 'in_progress'
-- $3 = ''            (no error)
-- $4 = 33333333-...  (this message)
```

- **What each guard does:**
  - `id = $1` picks the task.
  - `last_message_id IS NULL OR last_message_id <> $4` rejects the same message twice.
  - The status pair rejects illegal moves and any move out of a terminal state.
- **Why one statement:** duplicate, stale and out-of-order all become "zero rows". There is no read-then-write gap, so two consumers cannot both pass the check.
- **Locks:** the task row is locked until commit. Only that row.
- **Output:** `tenant_id` and `type` come back from the row, not from the message (`store.go:296`). This is the isolation property from section 3.3.

### Step 14. A non-terminal update commits and is acked

- **Who:** `ApplyUpdate` checks `update.Status.Terminal()` (`service.go:213`).
- **What happens:** `in_progress` is not terminal, so the function returns nil. The transaction commits at `store.go:78`, then `delivery.Ack(false)` (`consumer.go:56`). `multiple=false` means "ack only this delivery".
- **Success:** the task is `in_progress` and `last_message_id` is m1. The tenant has not moved. The broker is free to send the next update.
- **Why ack after commit:** if the ack came first, a crash before the commit would lose the update and the task would sit at `accepted` until a redelivery that never comes. This order gives a duplicate instead of a loss, which is the cheaper failure.

### Step 15. The worker publishes `done` and acks the task

- **Who:** the same worker handler.
- **The terminal message:**

```text
exchange:     ""
routing key:  controlplane.task-updates
message_id:   44444444-4444-4444-4444-444444444444
body:         {"message_id":"44444444-...","task_id":"2222...",
               "status":"done"}
```

- **On the failure path** the body carries `"status":"failed"` and `"error":"simulated provisioning failure"` (`cmd/worker/main.go:110-113`). The error is set only when the task failed.
- **After the confirm:** `delivery.Ack(false)` (`:150`). The task message is now finished.
- **Why ack last:** the ack is the point of no return. Acking before both publishes would lose the outcome if the worker died in between.
- **Note the gap:** the worker acks the task, but nothing acks the *work*. If the worker dies after this ack, the task is gone from the queue and the tenant is already moved. That is correct here because the update was committed by the consumer. If the work had real side effects outside this database, a crash before the ack would repeat them, because the task is redelivered. A crash after the ack loses nothing here, because the ack is the last action and the update is already committed (B6).

### Step 16. The consumer applies `done` and moves the tenant in the same transaction

- **Who:** `ApplyUpdate` again (`service.go:193-240`).
- **First statement:** the same conditional `UPDATE` from step 13. Now `$2 = 'done'`, and the allowed pair is `accepted` or `in_progress` (`store.go:294`), so the row matches.
- **What comes back:** `tenant_id` and `type` (`deploy`).
- **Second statement, only for a terminal status** (`service.go:213-231`):

```sql
UPDATE tenants
SET status = $2,
    name = COALESCE($3::text, name),
    version = version + 1,
    updated_at = now()
WHERE id = $1
  AND status = ANY($4::text[])
  AND ($5::bigint IS NULL OR version = $5::bigint)
RETURNING id, slug, name, status, version, created_at, updated_at;
-- $1 = 11111111-...
-- $2 = 'active'
-- $3 = NULL                 (no rename in this flow)
-- $4 = {provisioning}       (inFlight(deploy), model.go:117)
-- $5 = NULL                 (no version guard here)
```

- **Why `provisioning`:** the tenant must still be in the in-flight status for that task type (`service.go:218-220`). If something else moved it, the update changes zero rows and is logged (B4).
- **Why same transaction:** the task and the tenant commit together, so a reader never sees `active` with the task still `accepted`, or `done` with the tenant still `provisioning`. This is the invariant that makes the task row a reliable status source.
- **Version:** `version + 1` (`store.go:159`) takes it from 1 to 2. `TestLifecycle` asserts exactly 2 after deploy (`integration_test.go:186-189`).
- **Locks:** the task row from step 13, then the tenant row. Both end at commit. The API's `PATCH` locks the tenant first and then inserts a task, so the two paths take the locks in opposite order. They never wait on the same task row, because the relay only locks unsent rows and the consumer only updates sent ones. A deadlock needs a cycle, and there is none through these paths.

### Step 17. The consumer acks, and a repeat is harmless

- **Who:** `consumer.Handle` (`consumer.go:50-57`).
- **Success path:** commit, then `Ack`. The broker deletes the message.
- **Crash between commit and ack:** the broker redelivers. The second attempt runs the same `UPDATE` with the same `message_id`. The guard `last_message_id <> $4` fails, the statement changes zero rows, `ApplyUpdate` calls `getTask` (`service.go:204`), finds the task, sets the outcome to `stale`, and returns nil. The consumer logs and acks (`consumer.go:50-57`). The tenant is not moved twice, because the step 16 statement is only reached when the first statement applied.
- **A second run with a new `message_id`** is blocked by the status pair instead, because the task is already terminal. This is the mechanism the old script named wrongly in Q10 (section 0.1, row 2).
- **Proof:** `TestDuplicateAndStaleUpdates` publishes `done` twice with the same id, then sends a late `in_progress`, and asserts the tenant ends `active` at version 2 with the task still `done` (`integration_test.go:315-351`).

### Step 18. The client reads the result

- **Who:** the client calls `GET /v1/tenants/1111...`. **Trigger:** a poll, or a user refresh.
- **What the API does:** parses the id (`http.go:72`), calls `GetTenant` (`service.go:160-166`), reads one row and maps "no row" to 404 `tenant_not_found`.
- **Response:**

```json
{"id":"11111111-...","slug":"acme","name":"Acme Inc",
 "status":"active","version":2,
 "created_at":"2026-11-27T10:00:00.000Z",
 "updated_at":"2026-11-27T10:00:00.412Z"}
```

- **Expected latency:** up to 200 ms of relay poll, 400 to 1200 ms of simulated work, and the consumer round trips. The README says "within a second or two" (`README.md:78-79`), and that matches.
- **What the client polls:** the tenant for state, or `GET /v1/tasks/{id}` for the task and its error. The task is the finer signal, because a task can fail while the tenant is still settling.
- **A destroyed tenant still answers:** `getTenant` has no status filter (`store.go:107-113`), so the row stays readable after a soft delete. That is intended.

## 3.3 How the tenant is identified and isolated

Say this part slowly; it is where a platform interviewer will probe.

- **The tenant is a row, not a security boundary.** `tenants.id` is the primary key (`schema.sql:5`), and every task points at it with a foreign key (`schema.sql:19`). A foreign key is a constraint that the parent row must exist. The database enforces that a task belongs to a real tenant. It does not enforce who may read or change that tenant.
- **Where the id comes from:** the server makes it on create (`service.go:46`). A client later sends it in the URL (`http.go:72`) or as a `tenant_id` filter (`http.go:122`).
- **What crosses the broker:** the task message carries `tenant_id` (`model.go:80`), and the worker only logs it (`cmd/worker/main.go:98`). The update message carries no tenant at all (`model.go:86-91`). The consumer takes the tenant from the task row it just updated (`store.go:296`), so a forged update cannot name a tenant.
- **What isolation exists:** referential integrity only. There is no row-level security, no schema per tenant, no per-tenant connection, and no filter by caller.
- **Not found in code:** authentication, an authorisation check, a tenant claim from a token, or any per-request tenant scope. `GET /v1/tenants` returns every tenant (`store.go:115-136`).
- **The honest sentence:** "Anyone who can reach the port can read and change every tenant. That is the first thing I would add, and the README lists it as out of scope (`README.md:227`)."

So the project is multi-tenant in the sense that it *manages* many tenants. It is not multi-tenant in the sense of isolating requesters. Do not let the second meaning slip in.

## 3.4 Failure table for this flow

"Test?" means a test in this repository proves the behaviour. Most rows say no; say that yourself before the interviewer does.

| # | Failure point | State in the database | State in the broker | What happens next | Duplicate or loss? | Test? |
|---|---|---|---|---|---|---|
| 1 | Crash after the create commit, before any publish | Tenant `provisioning`, task `accepted`, `published_at` NULL | Empty | The next 200 ms tick claims and publishes. The startup pass also drains. | Neither | No |
| 2 | Crash in the middle of a batch (k of 20 published) | The whole batch rolls back, so all 20 keep `published_at` NULL; the row locks release | k messages | The next pass republishes all 20; the k arrive twice | Duplicates, no loss | No |
| 3 | Crash after the confirm, before the commit | As row 2 for that row: still unpublished | The message is there | It is republished on the next pass | Duplicate, no loss | No |
| 4 | Broker is down at publish | The batch rolls back on the first error; locks release | Down, nothing accepted | `outbox batch failed` is logged (`broker.go:218-232`); retry in 200 ms with no backoff | Neither, but the log fills | No |
| 5 | Broker accepts the connection and never confirms | Transaction stays open, up to 20 rows locked | Unknown whether the message arrived | Nothing. The relay waits forever, because the context has no deadline (B1) | Loss is possible, duplication is possible | No |
| 6 | Message is unroutable (queue deleted) | `published_at` is set; the task stays `accepted` | The message is dropped, and the confirm still says yes (B2) | Nothing retries. The outbox believes the work was delivered. | **Loss**: the task never runs | No |
| 7 | Two relays run together | `SKIP LOCKED` gives each relay a disjoint batch; each commits its own marks | Each row is published once | Normal | Neither, from the concurrency itself | No (Postgres and library guarantee [General]) |
| 8 | Two workers run together | Unchanged until updates land | Competing consumers; each delivery goes to one worker | Both make progress on different tasks | Neither, unless a redelivery happens | No |
| 9 | Consumer commits its work, then dies before the ack | Task `done`, tenant `active`, committed | The update is unacked and redelivered | The replay matches zero rows, is treated as stale, and is acked | Duplicate work, no double move | Partly: the duplicate apply is tested (`integration_test.go:315`), the crash is not |
| 10 | Update always fails because the database is down | No change | Unacked; after 3 attempts (two sleeps totalling about 0.6 s, plus up to 15 s of timeouts) it is nacked to the DLQ (`consumer.go:45-76`) | It sits in `controlplane.task-updates.dlq`; nothing drains it | No loss, no progress | Partly: bad JSON is tested (`integration_test.go:353`), a database error is not |
| 11 | Update names an unknown task | No change | One attempt, then nacked to the DLQ, because `ErrUnknownTask` is permanent (`service.go:22`, `consumer.go:60-64`) | DLQ | No loss, stuck | No |
| 12 | Task message always fails in the worker | Task `accepted`, `published_at` set | A bad body is dropped (no DLQ on `worker.tasks`); a panic is requeued with no limit (`main.go:87`, `:94`) | Nothing, or a hot loop | **Loss** for the bad body; no progress for the panic | No |
| 13 | Task becomes terminal, but the tenant move matches zero rows | Task `done` or `failed`; tenant still `provisioning` or `updating` | The update is acked | Nothing repairs the pair (B4, `service.go:224-231`) | No loss of data, permanent inconsistency | No, and the API cannot reach it today |

## 3.5 Q&A for this flow

### Q1. [High] Two relays run at the same time. Can both publish the same task?

No, not while both are inside their claim transaction. `claimUnpublished` takes row locks with `FOR UPDATE SKIP LOCKED` (`store.go:235-241`), so the second relay skips rows the first has locked, and those locks last until commit (`store.go:78`). The trade-off is that a slow batch holds the locks for as long as the publishes take, so a second relay helps with other rows, not with that batch.

- **Follow-up: "What if the first relay dies mid-batch?"** Postgres rolls the transaction back when the connection drops, the locks release, and the rows become eligible again. The messages already sent are repeated, not lost.
- **Follow-up: "Does that give exactly-once?"** No. It gives mutual exclusion during the claim. A crash after the confirm still duplicates (row 3).

### Q2. [High] The broker confirms, then the process dies before COMMIT. What does the worker see?

The same task twice. The confirm is not part of the Postgres transaction, and `published_at` is written inside it (`broker.go:260-265`), so a crash rolls the mark back and the next pass republishes. The worker's duplicate is absorbed by the task status guard (`store.go:292-295`), not by the message id. The cost is that the work itself can run twice (B6).

- **Follow-up: "Why not publish inside the database transaction?"** The publish has to happen after the commit, or the message can describe a row that rolls back. Publishing inside the transaction also keeps the locks open even longer.
- **Follow-up: "Why not two-phase commit?"** The broker does not join the database commit, and 2PC across services is rare for good reasons. At-least-once plus an order-tolerant consumer is the smaller promise.

### Q3. [High] Why can the confirm and the mark not be one atomic step?

Because they are two systems. Postgres cannot vote on a RabbitMQ confirm, so the code confirms first and commits second (`broker.go:257-265`), and a crash in the gap repeats the message. The alternative is a broker that participates in the commit, through CDC or a transactional messaging product, which adds components. I keep at-least-once and make the consumer absorb it.

- **Follow-up: "So where is your exactly-once boundary?"** Nowhere in this flow. It is at-least-once delivery plus one conditional write that makes the repeat harmless.

### Q4. [High] The worker dies after it takes a task. What happens to the tenant?

The task message is unacked, so RabbitMQ redelivers it, and the tenant stays `provisioning` until a worker finishes. If no worker ever comes back, the tenant stays `provisioning` forever, because there is no lease and no reaper (B5). I would add a lease deadline on the task and a reaper that requeues expired ones; that is the liveness half the code does not have.

- **Follow-up: "How would you notice?"** Alert on the age of the oldest non-terminal task, and on the count of unsent tasks. Neither metric exists today (not found in code).

### Q5. [High] How do you know the consumer cannot move another tenant's row?

The tenant id comes from the task row, not from the message. `applyTaskUpdate` returns `tenant_id` (`store.go:296`), and `transitionTenant` uses that value (`service.go:217-220`). `TaskUpdateMessage` has no tenant field at all (`model.go:86-91`), so a sender cannot name a tenant even if it wants to. The cost is that a wrong `task_id` still moves the tenant that owns that task, which is why an unknown task is a permanent failure (`service.go:203-208`).

### Q6. [High] `done` and `in_progress` reach two consumers at the same time. Can the older one win?

No. Both run the same single `UPDATE`, and Postgres serialises them on the task row lock. The second one sees the new status and matches zero rows unless its move is still legal, and `done` then `in_progress` is not legal (`store.go:292-295`). Today there is also only one consuming goroutine (`broker.go:198-203`), so the property comes from the SQL, not from the goroutine count.

- **Follow-up: "What about `done` then `failed`?"** The first terminal message wins, and the second is blocked because the task is already terminal. That is deliberate: a task never changes its outcome.

### Q7. [High] What stops the client from seeing `active` before provisioning finished?

Only a terminal task update writes `active`, and that write is in the same transaction as the task update (`service.go:213-237`). The create inserts `provisioning` (`service.go:49`), and `PATCH` and `DELETE` only move the tenant into in-flight statuses. The cost is the reverse case: if the terminal update ends up in the DLQ, the tenant sits in the in-flight status with no automatic repair (B4).

- **Follow-up: "Which is worse, a stuck tenant or a premature `active`?"** A stuck tenant is visible and repairable. A premature `active` tells the customer their environment is ready when it is not. I choose stuck every time.

### Q8. [M] Why 200 ms and a batch of 20?

Neither number has a reason in the code. 200 ms is the latency the outbox adds to every task, and 20 bounds how long the batch holds row locks and a connection. Lower values mean lower latency and more queries; higher values reverse both. The honest cost: five queries a second per control-plane instance, whether or not there is work (`broker.go:222`).

### Q9. [M] Why prefetch 1 for tasks and 4 for updates?

Task work is slow and the worker handles one at a time, so the process does not buffer tasks (`cmd/worker/main.go:79`). Updates are quick, so four can wait in memory, and handling stays sequential (`broker.go:198-203`), which means the buffer hides latency rather than adding parallelism. The trade-off is memory and a slightly longer redelivery window after a crash.

### Q10. [M] What would you monitor for this flow?

Relay lag, meaning the age of the oldest row with `published_at IS NULL`, plus the count of unsent rows, confirm latency, DLQ depth, and task age by status. None of these exist as metrics in the code. The first two would have caught B1 and B2, which are the two silent failures here.

### Q11. [M] Why a durable queue and persistent messages?

A durable queue survives a broker restart, and `delivery_mode=2` makes the message survive with it (`broker.go:93`, `:120`). You need both; either one alone still loses queued work on a restart. [General] The price is disk I/O per message, which is why throughput-heavy systems batch.

### Q12. [M] The consumer reads `message_id` from the body, not from the AMQP header. Why?

Because that is the value it stores on the row and compares later (`store.go:288-291`). The worker sets both from the same UUID (`cmd/worker/main.go:160`), so they agree today, but the consumer trusts only the body. If a new producer forgot the body field, the message would be rejected at validation (`consumer.go:38-42`), which is the safer failure.

### Q13. [Beginner] What is the outbox pattern here, in one line?

The business row and the message row are written in one transaction, and a relay sends the message only after that transaction commits. In this repo the message row is the task itself: `published_at IS NULL` means "not sent yet" (`schema.sql:2-3`). That removes the dual write, where the database commits and the publish fails.

### Q14. [Beginner] Why 202 and not 201?

202 means accepted and still being processed, and the tenant is `provisioning`. 201 would say the resource exists and is ready, which is false at that moment. The `Location` header points at the tenant so the client can poll it (`http.go:50`).

### Q15. [Beginner] What is a publisher confirm?

It is the broker's acknowledgement that it has taken responsibility for a message. The channel enables confirms once (`broker.go:68`), and each publish waits for its ack before returning (`:130`). A socket write proves nothing on its own, because the broker can die before it stores the message.

---

# 4. What is not written yet, and the check I ran

Flows F2 to F10 are listed in section 2 and not written. Each will get the same shape: diagram, steps, tenant note, failure table, Q&A. The next ones I would write, in order:

1. **F2 Rename**, because the version guard is the second most likely question.
2. **F6 Out-of-order update**, because it is the assertion an interviewer will test.
3. **F7 Failing update**, because it is where the design is weakest and most interesting.

The check from your brief, "can a new reader draw the message path without asking who, when or how":

| Question a reader might ask | Where this file answers it |
|---|---|
| Who writes the first row? | Step 3 and step 4, `service.go:37-72` |
| When does the relay run? | Step 6, `broker.go:218-234` |
| How does the worker hear about it? | Step 10, push with prefetch 1 |
| Who tells the tenant it is ready? | Step 16, the consumer, in the same transaction as the task |
| What if a message arrives twice? | Step 17 and rows 3 and 9 |
| What if the broker is down? | Rows 4, 5 and 6 |
| Where does the tenant id come from? | Section 3.3 and Q5 |

If any row above still needs a follow-up question, the flow is not clear yet. Tell me which one and I will fix it before writing the next flow.


