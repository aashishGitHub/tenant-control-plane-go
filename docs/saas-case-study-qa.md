# Multi-Tenant SaaS Case Study: Practical Q&A

Based on: [case-study.md](case-study.md) (Design a Multi-Tenant SaaS Platform).
Level: mid to senior backend engineer. Also useful for a control plane interview (for example Couchbase Capella).
Style: short, simple sentences. Technical points and sample code are kept.
Code uses Go and Postgres, like this repo (`tenant-control-plane-go`).

## The case in 8 lines

1. Job-scheduling SaaS. 3,000 tenants (customers). 1.2 million jobs a day.
2. Sizes differ a lot. A plumbing firm: 40 jobs a day. A telecom installer: 60,000 jobs a day.
3. Load: about 417 requests a second on average. About 1,250 at peak.
4. Data grows about 8.8 TB a year.
5. Problem: one month-end report from a big tenant slowed everyone for 25 minutes.
6. Two big tenants want their own database and their own encryption key. One needs data to stay in the EU.
7. Goals: p95 under 1 second for every tenant. Onboarding under 10 minutes for Basic and Pro. Cost per tenant measured every month.
8. Answer: the **bridge model**: pool for most tenants, silo for those who pay, cells to limit failures.

## Contents

1. Understand the case and the numbers
2. Isolation models: silo, pool, bridge
3. Tenant identity and routing
4. Data isolation (row-level security)
5. Noisy neighbors
6. Cells
7. Onboarding
8. Failure and recovery
9. Security and compliance
10. Cost and metering
11. Rollout and migration
12. Follow-up scenarios
13. Mid-level vs senior answers
14. Quick-fire round
15. Link to this repo

---

# 1. Understand the case and the numbers

## Q1. What questions do you ask first?

**Answer:**
Ask questions before you draw. This shows senior thinking.

- "How are tenants spread by size?" (2,950 small, 45 medium, 5 enterprise.)
- "What runs today?" (One cluster, one database. This causes the noisy neighbor problem.)
- "What do large tenants ask for?" (Own database, own key, region.)
- "How are tenants priced?" (Basic, Pro, Enterprise.)
- "How fast must onboarding be?" (Now 2 days. Goal: under 10 minutes.)
- "Who runs it?" (6 platform engineers. So keep the design simple to operate.)

The last question matters. A design with 3,000 separate stacks is not realistic for 6 engineers.

---

## Q2. Show the load and storage math.

**Answer:**

```text
Requests a day = 1,200,000 jobs x 30 requests = 36,000,000
Average per second = 36,000,000 / 86,400 = about 417
Peak (3x, morning dispatch) = about 1,250 requests a second

Data a day = 1,200,000 x 20 KB = 24 GB
Data a year = 24 GB x 365 = 8,760 GB = about 8.8 TB
```

What the numbers say:
- 1,250 requests a second is **not** huge. One good Postgres can do it.
- So the real problem is **not raw scale**. It is **isolation** (noisy neighbors), **cost**, and **operations**.
- 8.8 TB a year is fine for Postgres with partitioning, but plan for archiving.

Say this in the interview. It shows you do not over-engineer.

---

# 2. Isolation models

## Q3. Explain silo, pool and bridge. Which one do you choose and why?

**Answer:**

| Model | What tenants share | Good | Bad |
|---|---|---|---|
| **Silo** | Nothing. Each tenant has its own stack. | Strongest isolation. Simple per-tenant cost. | Highest cost. Every release deploys many times. |
| **Pool** | Compute and database. Rows have `tenant_id`. | Cheapest. Fast onboarding. | Noisy neighbors. Isolation depends on code. |
| **Bridge** | Some layers pooled, some siloed. | Matches each tier to its needs. | You run two operating models. |

Choice: **Bridge**.
- Most tenants (Basic, Pro) use the pool.
- The two enterprise tenants who pay for it get silo stacks.
- Pool is split into **cells** to limit the blast radius.

Why not silo for all? 3,000 stacks. Most tenants cost under 1 US dollar a month in pooled database cost. Their price can never pay for a stack that costs thousands a month.

Why not pool for all? Two tenants require their own database and key. And one needs EU data residency. Pool cannot give this.

---

## Q4. What is a noisy neighbor?

**Answer:**
A heavy tenant slows the service for other tenants that share the same resources.
It only happens in a **pool**. In the case: one month-end report raised p95 from 300 ms to 4 seconds for 25 minutes.

---

# 3. Tenant identity and routing

## Q5. Why must the tenant ID come from the token and not from a request parameter?

**Answer:**
A client can change a request parameter. A client cannot change a **signed** token.
If you trust a parameter, a user can write another tenant's ID and read their data. This bug is called **IDOR**.

The identity service signs a token with claims: `tenant_id` and `tier`. Every service reads the tenant from the verified token.

```go
type ctxKey struct{}

type Tenant struct {
    ID   uuid.UUID
    Tier string // basic | pro | enterprise
}

func TenantMiddleware(v TokenVerifier) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            raw := strings.TrimPrefix(r.Header.Get("Authorization"), "Bearer ")
            claims, err := v.Verify(r.Context(), raw) // checks signature, expiry, issuer
            if err != nil {
                http.Error(w, "unauthorized", http.StatusUnauthorized)
                return
            }
            t := Tenant{ID: claims.TenantID, Tier: claims.Tier}
            ctx := context.WithValue(r.Context(), ctxKey{}, t)
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}

func TenantFrom(ctx context.Context) Tenant {
    return ctx.Value(ctxKey{}).(Tenant)
}
```

Rule: handlers never read `tenant_id` from the URL, query or body for access decisions.

---

## Q6. What does the tenant router do?

**Answer:**
It sits at the API gateway. For each request it:
1. Checks the token.
2. Applies the **tier's rate limit**.
3. Routes the request: pooled tenant -> its **cell**; siloed tenant -> its **own stack**.

```go
type Route struct {
    Kind    string // "cell" or "silo"
    Backend string // URL of the cell or silo stack
}

type Directory interface {
    Lookup(ctx context.Context, tenantID uuid.UUID) (Route, error)
}

func (rt *Router) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    t := TenantFrom(r.Context())

    route, err := rt.dir.Lookup(r.Context(), t.ID) // cached, small, fast
    if err != nil {
        http.Error(w, "tenant not found", http.StatusNotFound)
        return
    }
    if !rt.limiter.Allow(t.ID, t.Tier) {
        w.Header().Set("Retry-After", "1")
        http.Error(w, "rate limit", http.StatusTooManyRequests)
        return
    }
    rt.proxyTo(route.Backend).ServeHTTP(w, r)
}
```

The **tenant directory** (tenant -> cell or silo) is a key data store. Cache it. Keep it highly available. If the directory is down, nobody can be routed.

---

# 4. Data isolation

## Q7. How do you stop one tenant from seeing another tenant's rows in a shared database?

**Answer:**
Use **three layers**:

1. `tenant_id` on every row.
2. The app gets the tenant from the token (Q5).
3. The database enforces **Row-Level Security (RLS)**. A query that forgets `WHERE tenant_id = ...` still returns only the current tenant's rows.

```sql
CREATE TABLE jobs (
    id          UUID PRIMARY KEY,
    tenant_id   UUID NOT NULL,
    title       TEXT NOT NULL,
    status      TEXT NOT NULL,
    scheduled_at TIMESTAMPTZ
);

CREATE INDEX jobs_tenant_sched_idx ON jobs (tenant_id, scheduled_at);

ALTER TABLE jobs ENABLE ROW LEVEL SECURITY;
ALTER TABLE jobs FORCE ROW LEVEL SECURITY;   -- applies even to the table owner

CREATE POLICY tenant_isolation ON jobs
    USING      (tenant_id = current_setting('app.tenant_id')::uuid)
    WITH CHECK (tenant_id = current_setting('app.tenant_id')::uuid);
```

```go
// every request runs inside a transaction that sets the tenant
func (s *Store) WithTenant(ctx context.Context, tenantID uuid.UUID, fn func(tx pgx.Tx) error) error {
    tx, err := s.pool.Begin(ctx)
    if err != nil {
        return err
    }
    defer tx.Rollback(ctx)

    // 'true' = local to this transaction. It cannot leak to the next request.
    if _, err := tx.Exec(ctx, `SELECT set_config('app.tenant_id', $1, true)`, tenantID.String()); err != nil {
        return err
    }
    if err := fn(tx); err != nil {
        return err
    }
    return tx.Commit(ctx)
}
```

Important details:
- The app connects as a role that **cannot bypass RLS**. Do not use a superuser or a role with `BYPASSRLS`.
- Use `set_config(..., true)` (transaction-local). With a connection pool, a session-level setting can **leak** to the next tenant's request. This is a serious bug.
- Test the policy. See Q8.

---

## Q8. How do you prove isolation works? Write a test.

**Answer:**
Write **cross-tenant tests** that run on every release. They try to read and write across tenants and must fail.

```go
func TestCrossTenantRead(t *testing.T) {
    ctx := context.Background()
    store := newTestStore(t)
    a, b := uuid.New(), uuid.New()

    var jobA uuid.UUID
    err := store.WithTenant(ctx, a, func(tx pgx.Tx) error {
        jobA = uuid.New()
        _, err := tx.Exec(ctx,
            `INSERT INTO jobs (id, tenant_id, title, status) VALUES ($1,$2,'fix pipe','new')`,
            jobA, a)
        return err
    })
    if err != nil {
        t.Fatal(err)
    }

    // tenant B asks for tenant A's job by ID
    err = store.WithTenant(ctx, b, func(tx pgx.Tx) error {
        var title string
        err := tx.QueryRow(ctx, `SELECT title FROM jobs WHERE id = $1`, jobA).Scan(&title)
        if !errors.Is(err, pgx.ErrNoRows) {
            t.Fatalf("tenant B must not see tenant A's job, got err=%v title=%q", err, title)
        }
        return nil
    })
    if err != nil {
        t.Fatal(err)
    }
}

func TestCannotInsertForOtherTenant(t *testing.T) {
    // WITH CHECK must reject an INSERT whose tenant_id is not the session tenant
    // ...
}
```

Also test with **forgotten filters**: run `SELECT * FROM jobs` as tenant B. It must return only B's rows.

---

## Q9. What are the weak points of RLS?

**Answer:**
- Slight CPU cost. Usually small. Measure it.
- Wrong pool settings can leak the tenant setting (Q7).
- Superuser and `BYPASSRLS` roles skip it. Reporting tools or migration roles may skip it by mistake.
- Background jobs and workers also must set the tenant. They are easy to forget.
- It does not stop noisy neighbors. It is only for **data isolation**.
- Planner issues: RLS functions can affect index use. Check with `EXPLAIN`.

---

# 5. Noisy neighbors

## Q10. Three controls fix last month's incident. What are they?

**Answer:**

1. **Per-tenant rate limits** (by tier). One tenant cannot take all capacity.
2. **Report queue + read replica.** Long queries stay away from the transaction database. Limit: 2 report jobs per tenant at a time.
3. **Move big tenants to their own cell.** When a tenant is over **15% of its cell's load**, move it.

The case says step 2 alone addresses the incident. So do it **first** (see rollout).

---

## Q11. Show a per-tier rate limiter.

**Answer:**

```go
var tierLimits = map[string]rate.Limit{
    "basic":      5,   // requests per second
    "pro":        50,
    "enterprise": 500,
}

type Limiter struct {
    mu      sync.Mutex
    buckets map[uuid.UUID]*rate.Limiter
}

func (l *Limiter) Allow(tenantID uuid.UUID, tier string) bool {
    l.mu.Lock()
    b, ok := l.buckets[tenantID]
    if !ok {
        lim := tierLimits[tier]
        b = rate.NewLimiter(lim, int(lim)*2) // burst = 2 seconds of traffic
        l.buckets[tenantID] = b
    }
    l.mu.Unlock()
    return b.Allow()
}
```

Notes:
- This limiter lives **in one pod**. With many gateway pods, limits are per pod. For a global limit, use Redis or the gateway's built-in limiter.
- Return `429` and `Retry-After`.
- Remove idle buckets, or memory grows.
- Limit more than requests: also concurrent requests, query time and rows returned.

---

## Q12. How do you limit "2 report jobs per tenant at a time"?

**Answer:**
Use a **per-tenant semaphore** in the report worker, or count running reports in the DB.

```go
type ReportRunner struct {
    mu   sync.Mutex
    sems map[uuid.UUID]chan struct{}
}

func (r *ReportRunner) acquire(t uuid.UUID) (release func(), ok bool) {
    r.mu.Lock()
    s, exists := r.sems[t]
    if !exists {
        s = make(chan struct{}, 2) // max 2 at the same time
        r.sems[t] = s
    }
    r.mu.Unlock()

    select {
    case s <- struct{}{}:
        return func() { <-s }, true
    default:
        return nil, false // too many: requeue the job with a delay
    }
}
```

With many worker pods, use a DB count with a lock, or a Redis counter. A per-pod semaphore only limits one pod.

Also protect the queue: **fair queueing**. Do not let one tenant put 10,000 report jobs in front of everyone else. Use a queue per tenant or per tier, and take turns.

---

## Q13. Why does the report query run on a read replica? What is the trade-off?

**Answer:**
A read replica is a copy of the database that serves reads. Heavy report queries run there, so they do not take CPU and I/O from the main database.

Trade-offs:
- **Replica lag.** The report may be a few seconds behind. Fine for month-end reports. Not fine for "read my own write".
- A very long query on a replica can conflict with replication (`max_standby_streaming_delay`). Set timeouts.
- Add `statement_timeout` for report roles.

```sql
ALTER ROLE report_user SET statement_timeout = '5min';
ALTER ROLE report_user SET idle_in_transaction_session_timeout = '1min';
```

---

# 6. Cells

## Q14. What is a cell? Why use cells?

**Answer:**
A **cell** is a **complete copy** of the pooled stack (app, database, queue) that serves a fixed group of tenants.

Case: 4 cells, about 750 tenants each.

Benefits:
- **Small blast radius.** One cell fails: 750 tenants are affected, not 3,000.
- **Safe releases.** Deploy to one cell first. Wait a day. Then the others.
- **Easy to scale.** Add a new cell instead of growing one huge database.
- **Tenant move** is possible: you can move a noisy tenant to another cell.

Cost: more things to run, and a tenant directory plus a router are needed.

---

## Q15. The installer has 60,000 jobs a day. Does it need its own cell? Show the math.

**Answer:**

```text
Pool jobs a day        = 1,000,000   (1,200,000 minus 200,000 from the 2 silo tenants)
Jobs per cell          = 1,000,000 / 4 = 250,000
Installer share of cell= 60,000 / 250,000 = 24%
Rule: move a tenant when it is over 15% of its cell's load
24% > 15%  ->  give the installer its own (5th) cell
```

The installer still pays **pool prices**. It uses a cell of its own, not a silo with its own key.

Important: this uses jobs as a proxy for load. In real life, also look at CPU, DB time and storage. Pick the metric that best predicts the cost.

---

## Q16. A pooled tenant grows to 40% of its cell's load in one month. What do you do?

**Answer:**
1. **Now:** move it to its own cell, or offer the dedicated tier.
2. **Why it hurts:** at 40%, the cell's health depends on that one tenant.
3. **Root cause:** the move should have started at 15%. Why did it not? Find the gap.
4. **Fix the process:** add alerts on cell share **and on growth speed**. A tenant going 5% -> 15% in two weeks needs attention.

```go
type TenantUsage struct {
    TenantID uuid.UUID
    CellID   string
    Share    float64 // 0.0 to 1.0 of the cell's load
    Growth7d float64 // change in share over 7 days
}

func (m *Monitor) Check(u TenantUsage) {
    switch {
    case u.Share > 0.15:
        m.alert("PAGE", "tenant over 15% of cell", u)
    case u.Share > 0.10 || u.Growth7d > 0.05:
        m.alert("TICKET", "tenant growing fast", u)
    }
}
```

---

## Q17. How do you move a tenant from one cell to another with little downtime?

**Answer:**
Steps:
1. Create the tenant's space in the target cell.
2. **Copy** historic data (bulk copy while the tenant still works in the old cell).
3. **Catch up** with changes (logical replication, or change-data capture).
4. Short **freeze**: set the tenant read-only for seconds or minutes.
5. Final sync. Verify row counts and checksums.
6. **Switch** the route in the tenant directory.
7. Unfreeze. Keep the old data for a few days, then delete.

```go
func (m *Mover) Move(ctx context.Context, t uuid.UUID, to string) error {
    steps := []struct {
        name string
        run  func(context.Context, uuid.UUID, string) error
    }{
        {"prepare", m.prepareTarget},
        {"bulk_copy", m.bulkCopy},
        {"catch_up", m.catchUp},
        {"freeze", m.freeze},
        {"final_sync", m.finalSync},
        {"verify", m.verify},
        {"switch_route", m.switchRoute},
        {"unfreeze", m.unfreeze},
    }
    for _, s := range steps {
        if m.done(t, s.name) { // resume after crash
            continue
        }
        if err := s.run(ctx, t, to); err != nil {
            m.rollback(ctx, t) // unfreeze, keep the old route
            return fmt.Errorf("move %s: step %s: %w", t, s.name, err)
        }
        m.markDone(t, s.name)
    }
    return nil
}
```

Rules: each step is **idempotent** and **resumable**. Move in batches of 50 tenants in low-traffic hours (like the case says).

---

# 7. Onboarding

## Q18. Design onboarding. Target: under 10 minutes for Basic and Pro.

**Answer:**
Use an **automated workflow** (like the task flow in this repo):

1. Create the tenant record.
2. Create identity settings (tenant in the identity service, admin user).
3. Assign a cell: the one with the **most spare capacity**.
4. Load default data (settings, roles, templates).
5. Mark the tenant `active`. Send the welcome email.

For a **silo** tenant, the same workflow deploys a new stack from **infrastructure code**. It takes about 25 minutes. So the 10-minute goal is only for Basic and Pro.

```go
type OnboardStep struct {
    Name string
    Do   func(ctx context.Context, t *Tenant) error
    Undo func(ctx context.Context, t *Tenant) error // compensation
}

func (o *Onboarder) Run(ctx context.Context, t *Tenant) error {
    steps := []OnboardStep{
        {"create_record", o.createRecord, o.deleteRecord},
        {"create_identity", o.createIdentity, o.deleteIdentity},
        {"assign_cell", o.assignCell, o.releaseCell},
        {"seed_defaults", o.seedDefaults, nil},
    }
    var done []OnboardStep
    for _, s := range steps {
        if o.alreadyDone(t.ID, s.Name) {
            done = append(done, s)
            continue
        }
        if err := s.Do(ctx, t); err != nil {
            for i := len(done) - 1; i >= 0; i-- { // undo in reverse order
                if done[i].Undo != nil {
                    _ = done[i].Undo(ctx, t)
                }
            }
            return fmt.Errorf("onboard step %s: %w", s.Name, err)
        }
        o.markDone(t.ID, s.Name)
        done = append(done, s)
    }
    return nil
}
```

Good practice:
- Each step is **idempotent**. A retry does not create a second tenant.
- Use an **idempotency key** on the sign-up API.
- Slug or domain is unique with a database `UNIQUE` index (like this repo).
- The sign-up API returns `202` and a task ID. The UI polls the task.

---

## Q19. How do you pick the cell with "the most spare capacity"?

**Answer:**
Keep a small table of cell stats, updated by a metrics job.

```sql
SELECT id
FROM cells
WHERE status = 'accepting'
  AND tenant_count < max_tenants
ORDER BY (cpu_headroom + storage_headroom) DESC
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

Careful points:
- Two sign-ups at the same time can choose the same cell. That is okay if the cell has a margin. Or reserve capacity inside the same transaction.
- A new tenant is small at first, but it can grow. Re-check after 30 days.

---

# 8. Failure and recovery

## Q20. What happens when each part fails?

**Answer:**

| Failure | Effect | Defense |
|---|---|---|
| One cell fails | About 750 tenants (25%) affected | Standby database in a second availability zone. Auto failover. |
| Tenant directory down | Nobody can be routed | Cache in gateway. Replicate across zones. |
| Identity service down | No new logins | Tokens already issued keep working until expiry. Cache public keys. |
| Report queue backlog | Reports are late | Reports are not critical. Transactions are not affected. |
| Silo stack fails | One enterprise tenant | Own standby copy. Own on-call runbook. |
| Bad release | Could hit everyone | Canary: release to one cell, wait a day, then others. Silo last. |

---

## Q21. One tenant deleted its own data by mistake. How do you restore only that tenant in a pooled database?

**Answer:**
You cannot restore the whole database. That would erase other tenants' new data.

Steps:
1. Restore a backup (point in time) to a **temporary** database.
2. Copy back **only that tenant's rows**.
3. Verify. Drop the temporary database.

```bash
# 1. point-in-time restore to a temp instance (managed service does this)
# 2. export only that tenant's rows
psql -h temp-db -c "\copy (SELECT * FROM jobs WHERE tenant_id = '<TENANT_ID>') TO 'jobs.csv' CSV"
# 3. import into production inside a transaction, with conflict handling
psql -h prod-db -c "\copy jobs_restore FROM 'jobs.csv' CSV"
```

```sql
BEGIN;
SELECT set_config('app.tenant_id', '<TENANT_ID>', true);
INSERT INTO jobs
SELECT * FROM jobs_restore
ON CONFLICT (id) DO NOTHING;      -- do not overwrite newer rows
COMMIT;
```

Important points (from the case):
- **Script and test this process before you need it.** Run a drill every quarter.
- Handle foreign keys and many tables in the right order.
- Decide the rule for conflicts: keep newer data, or restore old data? Ask the customer.

---

## Q22. How do you release safely with many cells and silos?

**Answer:**
- Release to **one cell first**. Wait one day. Watch errors, latency and business metrics.
- Then release to the other cells.
- **Silo stacks last.** Their tenants are the largest, and often have change windows.
- Use backward-compatible database migrations (expand, then contract), because different cells run different versions for a day.
- Feature flags per tenant. Turn on a new feature for internal tenants first.
- Stop the rollout automatically if error rate rises.

---

# 9. Security and compliance

## Q23. Large tenants ask for the same few things. How do you answer?

**Answer:**
Offer a **published tier**, not a custom design for each customer.

| Demand | Answer |
|---|---|
| Dedicated database and own key | The **silo** option. The tenant controls a key in the cloud key service (KMS). The tenant can **revoke** it. |
| Data residency (for example EU only) | A silo stack in that region. **Backups also stay in that region.** |
| Audit evidence | An independent report on controls over several months (SOC 2 Type II) and pentest summaries. |
| Deletion at contract end | A documented deletion process with a **written confirmation**. |

Custom designs for each tenant do not scale for a team of 6 engineers.

---

## Q24. How does a customer-managed key (CMK) work? What happens if the customer revokes it?

**Answer:**
Use **envelope encryption**:
1. A **data key** encrypts the data.
2. The customer's **KMS key** encrypts the data key.
3. The app asks KMS to decrypt the data key when it needs it.

If the customer **disables or revokes** the KMS key, the app can no longer decrypt the data key, so the data is unreadable. This is a feature. But it is also a risk: the tenant can break its own service. Document this clearly, and keep backups and key policies in the contract.

```go
func (e *Envelope) Decrypt(ctx context.Context, blob EncryptedBlob) ([]byte, error) {
    // 1. ask KMS (customer's key) to decrypt the data key
    out, err := e.kms.Decrypt(ctx, &kms.DecryptInput{
        CiphertextBlob: blob.EncryptedDataKey,
        KeyId:          aws.String(blob.KeyARN),
    })
    if err != nil {
        return nil, fmt.Errorf("kms decrypt (key may be revoked): %w", err)
    }
    // 2. decrypt data locally with the data key (AES-GCM)
    return aesGCMOpen(out.Plaintext, blob.Nonce, blob.Ciphertext)
}
```

Cache data keys for a short time to lower cost and latency. Cache also decides how fast a revoke takes effect.

---

## Q25. What are other security risks in a multi-tenant system?

**Answer:**
- **Cross-tenant data access** (main risk). Use RLS, token claims, cross-tenant tests.
- **Cache keys without tenant.** `cache.Get("job:123")` can return another tenant's data. Always include the tenant: `t:<tenantID>:job:123`.
- **Logs and metrics** that mix tenants or hold personal data.
- **Background jobs** that run without a tenant context.
- **File storage:** use a prefix per tenant and IAM conditions, or pre-signed URLs that are scoped to one tenant.
- **Search index and analytics** need tenant filters too.
- **Admin and support tools** are powerful. Add audit logs and approvals.
- **Search by ID** across tenants: return `404`, not `403`.

```go
func cacheKey(t uuid.UUID, kind, id string) string {
    return fmt.Sprintf("t:%s:%s:%s", t, kind, id) // tenant is always part of the key
}
```

---

# 10. Cost and metering

## Q26. Calculate the database cost of each tenant in the pool.

**Answer:**
Given: pooled databases cost **18,000 USD a month**. The pool handles **1,000,000** of the 1,200,000 daily jobs.

```text
Plumbing firm:  40 / 1,000,000 = 0.004%  -> 18,000 x 0.00004 = 0.72 USD a month
Installer:  60,000 / 1,000,000 = 6%      -> 18,000 x 0.06    = 1,080 USD a month
```

If the pooled cost rises to 24,000 USD, the installer pays:

```text
24,000 x 0.06 = 1,440 USD a month   (share is still 6%)
```

For a **silo** tenant, the cost is **direct**: add all resources tagged with its tenant ID. If a silo stack costs 9,000 USD a month, the Enterprise price must cover 9,000 plus support.

Honest note: jobs are a simple allocation key. Real cost also depends on storage, queries and reports. A better model uses several meters with weights.

---

## Q27. How do you meter usage per tenant?

**Answer:**
**Metering** means recording each tenant's use (jobs, API calls, storage) as events, then adding them up each day.

Design:
- Emit a **usage event** at the point of use: `{tenant_id, meter, quantity, timestamp, event_id}`.
- Send events through a queue. Aggregate daily into a table.
- Make it **idempotent**: use `event_id` or a key like `(tenant, meter, hour)`. Retries must not double count.
- Write the event in the **same transaction** as the business action (outbox, like this repo). This way no usage is lost.

```sql
CREATE TABLE usage_daily (
    tenant_id UUID NOT NULL,
    day       DATE NOT NULL,
    meter     TEXT NOT NULL,         -- jobs | api_calls | storage_gb
    quantity  BIGINT NOT NULL,
    PRIMARY KEY (tenant_id, day, meter)
);
```

```go
// idempotent aggregation: the same batch can run twice with the same result
_, err := tx.Exec(ctx, `
    INSERT INTO usage_daily (tenant_id, day, meter, quantity)
    SELECT tenant_id, $1::date, 'jobs', count(*)
    FROM jobs
    WHERE created_at >= $1 AND created_at < $1::date + 1
    GROUP BY tenant_id
    ON CONFLICT (tenant_id, day, meter) DO UPDATE SET quantity = EXCLUDED.quantity`,
    day)
```

Also tag all cloud resources with `tenant_id` (silo) or `cell_id` (pool) for the cloud bill.

---

## Q28. Why not give every tenant its own database?

**Answer:**
- 3,000 databases cost more to **run, patch and migrate**. A schema change must run 3,000 times.
- Most tenants cost under 1 USD a month in pooled database cost. Their price cannot pay for a dedicated database.
- 6 platform engineers cannot operate 3,000 stacks.
- Connection pools and monitoring multiply.

But keep the option open for tenants who **pay** for it (silo tier).

---

# 11. Rollout and migration

## Q29. The company has one shared database today. In what order do you make the changes?

**Answer:**
From the case:

1. **Add `tenant_id` checks and RLS** to the current database. Run cross-tenant read tests.
2. **Move reports** to the queue and read replica. **This alone fixes last month's incident.**
3. **Split into 4 shared cells** plus the installer's cell. Move tenants in **batches of 50**, in low-traffic hours.
4. **Build the silo stack once** as infrastructure code. Then onboard the two enterprise tenants.
5. **Turn on metering.** Review cost per tenant every month.

Why this order:
- Fix the **pain** first (step 2 is cheap and fast).
- Add **safety** (RLS) before you move data.
- Build the **expensive** things (silo) last, because they need contracts and money.

---

## Q30. How do you add `tenant_id` to a big table with no downtime?

**Answer:**
Use **expand and contract**:

1. Add a **nullable** column (fast).
2. Deploy code that writes `tenant_id` on new rows.
3. **Backfill** old rows in small batches. Do not lock the table.
4. Add the index with `CREATE INDEX CONCURRENTLY`.
5. Add `NOT NULL` with a check constraint first (`NOT VALID`, then `VALIDATE`).
6. Enable RLS.

```sql
ALTER TABLE jobs ADD COLUMN tenant_id UUID;                       -- 1

-- 3. backfill in batches (repeat until 0 rows)
UPDATE jobs SET tenant_id = c.tenant_id
FROM customers c
WHERE jobs.customer_id = c.id
  AND jobs.id IN (SELECT id FROM jobs WHERE tenant_id IS NULL LIMIT 5000);

CREATE INDEX CONCURRENTLY jobs_tenant_idx ON jobs (tenant_id);    -- 4

ALTER TABLE jobs ADD CONSTRAINT jobs_tenant_nn
    CHECK (tenant_id IS NOT NULL) NOT VALID;                      -- 5
ALTER TABLE jobs VALIDATE CONSTRAINT jobs_tenant_nn;
```

---

# 12. Follow-up scenarios

## Q31. "A Pro tenant asks for data to stay in one country. What do you offer?"

**Answer:**
Offer the **dedicated tier** in a region in that country, at the **Enterprise price**.

Why: residency needs its own stack and **in-region backups**. The pool cannot do this for one tenant.

If **many** tenants ask for the same country, a **regional pool cell** becomes worth building. This is a business decision, based on demand.

---

## Q32. "A tenant says: our dashboard is slow only on Mondays at 9." How do you investigate?

**Answer:**
1. Get the `tenant_id`, time window and request IDs.
2. Check per-tenant metrics: request rate, p95, errors. Is the tenant throttled (`429`)?
3. Check the **cell**: is another tenant noisy at that time? (Monday dispatch peak.)
4. Check DB: slow queries (`pg_stat_statements`), locks, connection pool wait.
5. Check the query plan for that tenant. Data size differs per tenant. A plan that is good for small tenants can be slow for a big one (skewed data).
6. Fix: index, limit, cache, move the tenant, or raise its limits.

Make tenant-level observability a standard feature:

```go
slog.Info("request",
    "tenant_id", t.ID,
    "tier", t.Tier,
    "cell", cellID,
    "path", r.URL.Path,
    "status", status,
    "duration_ms", elapsed.Milliseconds(),
)
```

Add `tenant_id` as a log field and trace attribute. Do **not** add it as a metric label for 3,000 tenants (too many time series). Use logs and traces for per-tenant detail. Use metrics per tier or per cell. Build a top-N "heaviest tenants" report.

---

## Q33. "Different tenants need different schemas or custom fields. What do you do?"

**Answer:**
Do not create a new table or column for each tenant.

Options:
- **JSONB column** for custom fields, with validation per tenant (schema stored in a table). Index hot keys with a GIN or expression index.
- **EAV table** (entity, attribute, value). Flexible but slow for reports.
- For a few big tenants: silo with an extended schema (but this raises the cost of every release).

```sql
ALTER TABLE jobs ADD COLUMN custom JSONB NOT NULL DEFAULT '{}';
CREATE INDEX jobs_custom_gin ON jobs USING GIN (custom);
```

---

## Q34. "A tenant wants to leave. How do you export and delete its data?"

**Answer:**
- **Export:** a task that writes the tenant's data to files (CSV or JSON) in a private bucket. Send a pre-signed link with a short expiry.
- **Delete:** a documented process, with a **written confirmation**.
  1. Mark the tenant `deleting`. Block access.
  2. Wait for a grace period (the contract says how long).
  3. Delete rows in the pool (batch deletes, to avoid long locks). Delete files, search entries and cache keys.
  4. Backups: delete when the retention period ends. Write this in the contract.
  5. For a silo: destroy the stack and **schedule the deletion of the KMS key**.
  6. Send the confirmation and keep an audit record.

```go
func (s *Service) PurgeTenant(ctx context.Context, tenantID uuid.UUID) error {
    for _, table := range []string{"job_events", "jobs", "customers", "users"} { // child tables first
        for {
            tag, err := s.db.Exec(ctx, fmt.Sprintf(
                `DELETE FROM %s WHERE id IN (SELECT id FROM %s WHERE tenant_id = $1 LIMIT 5000)`,
                pgx.Identifier{table}.Sanitize(), pgx.Identifier{table}.Sanitize()), tenantID)
            if err != nil {
                return err
            }
            if tag.RowsAffected() == 0 {
                break
            }
        }
    }
    return nil
}
```

(Table names come from a fixed list in code, never from user input.)

---

## Q35. Practice questions from the case, with short answers

**1. Why read the tenant ID from the token?**
A client can edit a parameter. It cannot edit a signed token. The identity service signs it, so services trust it.

**2. Pooled database cost rises to 24,000 USD. What is the installer's share?**
1,440 USD a month. Its share stays 6%. 24,000 x 0.06 = 1,440.

**3. A Pro tenant asks for data residency in one country. What do you offer?**
The dedicated tier in a region in that country, at the Enterprise price. If many tenants ask, build a regional pool cell.

---

# 13. Mid-level vs senior answers

| Mid-level answer | Senior answer adds |
|---|---|
| Names silo and pool. Chooses pool. | Chooses **bridge** by tier. Explains the **price** that pays for each silo. |
| Adds a `tenant_id` column. | Adds **RLS**, token-based tenant context, and **cross-tenant tests**. |
| Adds more servers for the noisy neighbor. | Adds **per-tenant limits, a report queue, and cells** to limit blast radius. |
| Says onboarding is automated. | Gives the **steps**, the **10-minute target** and **per-tenant cost with arithmetic**. |

(This table is the case study's teaching guide, not a published standard.)

---

# 14. Quick-fire round

| Question | Short answer |
|---|---|
| What is a tenant? | One customer organization. |
| What is multi-tenant? | Many tenants share one platform. |
| Silo vs pool vs bridge? | Nothing shared / everything shared / mixed by tier. |
| What is a noisy neighbor? | A heavy tenant that slows others. |
| What is a cell? | A full copy of the pooled stack for a fixed group of tenants. |
| What is blast radius? | How much breaks when one part fails. |
| What is RLS? | The database returns only rows that match the session's tenant. |
| Why `FORCE ROW LEVEL SECURITY`? | So the table owner also follows the policy. |
| Why `set_config(..., true)`? | The setting is local to the transaction. It cannot leak through a connection pool. |
| Where does `tenant_id` come from? | The signed token. Never from the client's input. |
| Why a read replica for reports? | Heavy queries stay away from the transaction database. |
| What is the rate-limit rule? | Per tenant, by tier. Return `429` and `Retry-After`. |
| When do you move a tenant to its own cell? | Over 15% of the cell's load (in this case). |
| Why batches of 50 tenants? | Lower risk. Easy to pause or roll back. |
| What is metering? | Recording each tenant's use as events and adding them up. |
| How do you charge silo cost? | Sum all resources tagged with the tenant ID. |
| Why is a tenant directory critical? | It maps tenant to cell. If it is down, routing fails. |
| What is a CMK? | A customer-managed key. The customer can revoke it. |
| What is SOC 2 Type II? | An independent audit report on security controls over several months. |
| What is a pentest? | An authorized attack that looks for weaknesses. |
| Why release to one cell first? | Limit damage from a bad release. |
| 404 or 403 for another tenant's ID? | 404. Do not reveal that it exists. |
| Cache key must include...? | The tenant ID. |
| Metric label `tenant_id` with 3,000 tenants? | Avoid. Too many time series. Use logs and traces. |

---

# 15. Link to this repo

This repo is a **tenant control plane**. It is the "onboarding and lifecycle" part of the case study.

| Case study idea | In this repo |
|---|---|
| Onboarding workflow (Q18) | `POST /v1/tenants` creates a tenant and a task. A worker finishes it. |
| No double tenants | `UNIQUE` slug index. Error `23505` becomes `409`. |
| Safe edits | `PATCH` with a version (optimistic locking). |
| State of a tenant | Tenant and task state machines. |
| No lost events | Task row is the outbox. Publish after commit. |
| Duplicate and late messages | Idempotent, order-tolerant consumer. |
| Bad messages | Dead-letter queue. |
| Real integration tests | Tests with real Postgres and RabbitMQ. |

What is **not** in the repo (say this honestly in the interview, and say how you would add it):
- RLS and token-based tenant context.
- Per-tenant rate limits and quotas.
- Cells, a tenant directory and a router.
- Metering and per-tenant cost reports.
- Silo stack deployment.

## Closing tips

1. **Ask questions first.** Then do the math. Then design.
2. **Say what the numbers mean.** 1,250 requests a second is small. The problem is isolation and cost, not raw scale.
3. **Fix the pain first.** Move reports to a queue and a replica.
4. **Defend in layers.** Token, application code, RLS, tests.
5. **Match isolation to price.** Every silo needs a price that pays for it.
6. **Think about 6 engineers.** A design the team cannot run is a bad design.
7. **Be honest.** Say what you do not know and how you would find out.
