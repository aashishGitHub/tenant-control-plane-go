# Go Interview Q&A: Practical and Scenario Based (Mid to Senior)

Level: mid to senior backend developer.
Style: short, simple sentences. Technical points are kept. Code is runnable.
Many scenarios match this repo (tenants, tasks, outbox, RabbitMQ, Postgres).

## Contents

1. Concurrency
2. Context and timeouts
3. Errors
4. Database and transactions
5. HTTP API design
6. Messaging and reliability
7. Performance and memory
8. Testing
9. Production and debugging
10. Design and code review
11. Quick-fire round

---

# 1. Concurrency

## Q1. Scenario: Two users create a tenant with the same slug at the same time. How do you stop duplicates?

**Answer:**
Do not "check, then insert". Two requests can both pass the check. Then both insert.

Let the database decide. Add a `UNIQUE` index on `slug`. Insert directly. If Postgres returns error code `23505`, return HTTP 409.

```go
import (
    "errors"
    "github.com/jackc/pgx/v5/pgconn"
)

var ErrSlugTaken = errors.New("slug already taken")

func (s *Store) CreateTenant(ctx context.Context, slug string) error {
    _, err := s.db.Exec(ctx,
        `INSERT INTO tenants (id, slug) VALUES ($1, $2)`,
        uuid.New(), slug)

    var pgErr *pgconn.PgError
    if errors.As(err, &pgErr) && pgErr.Code == "23505" {
        return ErrSlugTaken
    }
    return err
}
```

**Key point:** a mutex in Go only works in one process. With many pods, only the database can be the judge.

---

## Q2. Scenario: A function starts goroutines and the service leaks memory. How do you find and fix it?

**Answer:**
Common cause: a goroutine waits forever. For example, it sends on a channel and nobody reads.

How to find it:
- Expose `pprof`. Open `/debug/pprof/goroutine?debug=1`.
- If the goroutine count only goes up, you have a leak.
- Look at the stack. Many goroutines in the same place show the bug.

Bad code:

```go
func fetch(ctx context.Context) string {
    ch := make(chan string) // unbuffered
    go func() {
        ch <- slowCall() // blocks forever if caller already left
    }()
    select {
    case v := <-ch:
        return v
    case <-ctx.Done():
        return "" // goroutine is now stuck
    }
}
```

Fix: use a buffered channel of size 1. The sender can always finish.

```go
ch := make(chan string, 1)
```

**Rule:** every goroutine must have a clear way to stop.

---

## Q3. Scenario: You must call 50 external APIs. Run them in parallel, but max 5 at once. If one fails, cancel the rest.

**Answer:**
Use `errgroup` with `SetLimit`.

```go
import "golang.org/x/sync/errgroup"

func fetchAll(ctx context.Context, urls []string) ([]string, error) {
    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(5)

    results := make([]string, len(urls))
    for i, u := range urls {
        g.Go(func() error {
            body, err := get(ctx, u)
            if err != nil {
                return err // cancels ctx for others
            }
            results[i] = body // each goroutine writes its own index: safe
            return nil
        })
    }
    if err := g.Wait(); err != nil {
        return nil, err
    }
    return results, nil
}
```

Notes:
- Since Go 1.22, loop variables `i` and `u` are new for each loop. No copy is needed.
- Writing to different slice indexes is safe. Writing to a shared map is not.

---

## Q4. Scenario: A shared map gives "fatal error: concurrent map writes". What are your options?

**Answer:**
Maps are not safe for concurrent writes. Options:

1. `sync.RWMutex` plus a normal map. Best default.
2. `sync.Map`. Good only for "write once, read many" or when keys are separate per goroutine.
3. Sharded maps. For very high contention.

```go
type Cache struct {
    mu sync.RWMutex
    m  map[string]string
}

func (c *Cache) Get(k string) (string, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    v, ok := c.m[k]
    return v, ok
}

func (c *Cache) Set(k, v string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.m[k] = v
}
```

Always run tests with `go test -race`. The race detector finds these bugs early.

---

## Q5. Scenario: Many requests ask for the same expensive data at the same moment (cache miss). How do you avoid the "thundering herd"?

**Answer:**
Use `singleflight`. Only one call runs. The others wait and share the result.

```go
import "golang.org/x/sync/singleflight"

var group singleflight.Group

func (s *Service) GetTenant(ctx context.Context, id string) (*Tenant, error) {
    v, err, _ := group.Do(id, func() (any, error) {
        return s.store.LoadTenant(ctx, id)
    })
    if err != nil {
        return nil, err
    }
    return v.(*Tenant), nil
}
```

Warning: if the first caller's context is cancelled, all waiters get that error. For strict cases use `DoChan` and a separate context.

---

## Q6. Scenario: Build a worker pool that reads jobs, processes them, and shuts down cleanly.

**Answer:**
Use a jobs channel, N workers, and a `WaitGroup`. The sender closes the channel. Workers stop when the channel is empty.

```go
func runPool(ctx context.Context, jobs <-chan Job, n int) {
    var wg sync.WaitGroup
    for range n {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for {
                select {
                case <-ctx.Done():
                    return
                case j, ok := <-jobs:
                    if !ok {
                        return // channel closed
                    }
                    process(ctx, j)
                }
            }
        }()
    }
    wg.Wait()
}
```

**Rules:**
- Only the sender closes a channel. Never the receiver.
- Closing a closed channel causes a panic.

---

# 2. Context and timeouts

## Q7. Scenario: A downstream service is slow. Your API hangs for minutes. What do you do?

**Answer:**
Set timeouts at every layer. Go's default `http.Client` has no timeout.

```go
client := &http.Client{Timeout: 5 * time.Second}

srv := &http.Server{
    Addr:              ":8080",
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      15 * time.Second,
    IdleTimeout:       60 * time.Second,
}
```

Also pass the request context down:

```go
func (h *Handler) Get(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
    defer cancel()

    t, err := h.svc.GetTenant(ctx, r.PathValue("id"))
    // ...
}
```

If the user closes the browser, `r.Context()` is cancelled. Database and HTTP calls stop early.

---

## Q8. What are the rules for using `context.Context`?

**Answer:**
- Pass it as the first parameter: `func Do(ctx context.Context, ...)`.
- Do not store it in a struct (except in rare cases).
- Always call `cancel()`. Use `defer cancel()`.
- Do not pass `nil`. Use `context.TODO()` if unsure.
- Use `context.Value` only for request-scoped data (trace ID). Not for optional parameters.
- Use a custom key type to avoid collisions.

```go
type ctxKey string

const requestIDKey ctxKey = "request_id"

func WithRequestID(ctx context.Context, id string) context.Context {
    return context.WithValue(ctx, requestIDKey, id)
}
```

---

## Q9. Scenario: On SIGTERM, Kubernetes kills your pod. How do you do a graceful shutdown?

**Answer:**
Listen for the signal. Stop accepting new requests. Wait for current requests. Then close resources.

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(),
        os.Interrupt, syscall.SIGTERM)
    defer stop()

    srv := &http.Server{Addr: ":8080", Handler: routes()}

    go func() {
        if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
            log.Fatal(err)
        }
    }()

    <-ctx.Done() // wait for signal

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
    defer cancel()
    if err := srv.Shutdown(shutdownCtx); err != nil {
        log.Printf("shutdown: %v", err)
    }
    // then: stop consumers, flush logs, close DB
}
```

Tip: set Kubernetes `terminationGracePeriodSeconds` higher than your shutdown timeout.

---

# 3. Errors

## Q10. Scenario: A handler gets a "not found" error from the database. How do you return 404 and keep the error chain?

**Answer:**
Use sentinel errors and wrap with `%w`. Check with `errors.Is` / `errors.As`.

```go
var ErrNotFound = errors.New("not found")

// store layer
func (s *Store) GetTenant(ctx context.Context, id uuid.UUID) (*Tenant, error) {
    var t Tenant
    err := s.db.QueryRow(ctx, `SELECT id, slug FROM tenants WHERE id=$1`, id).
        Scan(&t.ID, &t.Slug)
    if errors.Is(err, pgx.ErrNoRows) {
        return nil, fmt.Errorf("tenant %s: %w", id, ErrNotFound)
    }
    return &t, err
}

// HTTP layer
func writeError(w http.ResponseWriter, err error) {
    switch {
    case errors.Is(err, ErrNotFound):
        http.Error(w, "not found", http.StatusNotFound)
    case errors.Is(err, ErrSlugTaken):
        http.Error(w, "slug taken", http.StatusConflict)
    default:
        http.Error(w, "internal error", http.StatusInternalServerError)
    }
}
```

**Good practice:** do not leak internal error text (SQL, hostnames) to the client. Log it, return a safe message.

---

## Q11. What is the difference between `errors.Is` and `errors.As`? When do you use a custom error type?

**Answer:**
- `errors.Is(err, target)`: "Is this error (or one inside) equal to this value?"
- `errors.As(err, &target)`: "Is there an error of this type inside? Give it to me."

Use a custom type when the caller needs extra data.

```go
type ValidationError struct {
    Field string
    Msg   string
}

func (e *ValidationError) Error() string { return e.Field + ": " + e.Msg }

var ve *ValidationError
if errors.As(err, &ve) {
    // use ve.Field to build a 400 response
}
```

---

## Q12. Trap question: Why does this return a non-nil error?

```go
func find() error {
    var e *MyErr = nil
    return e
}

func main() {
    fmt.Println(find() == nil) // false!
}
```

**Answer:**
An interface has two parts: type and value. Here the type is `*MyErr` and the value is nil. The interface is not nil because the type is set.

Fix: return a plain `nil`.

```go
func find() error {
    return nil
}
```

Never return a typed nil pointer as an `error` interface.

---

## Q13. When should you use `panic`?

**Answer:**
Almost never in normal code.

- OK: a bug that cannot be fixed at runtime (impossible state), or startup failure (bad config).
- Not OK: user input errors, network errors, DB errors. Return `error` instead.

In servers, add a recover middleware so one bad request does not kill the process:

```go
func Recover(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if rec := recover(); rec != nil {
                slog.Error("panic", "err", rec, "stack", string(debug.Stack()))
                http.Error(w, "internal error", 500)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

Note: `recover` only catches panics in the same goroutine. A panic in a goroutine you started will crash the app unless that goroutine has its own recover.

---

# 4. Database and transactions

## Q14. Scenario: Two admins edit the same tenant. The second save overwrites the first. How do you prevent lost updates?

**Answer:**
Use **optimistic locking**. Keep a `version` column. The client sends the version it saw. The `UPDATE` only works if the version still matches.

```go
func (s *Store) UpdateTenant(ctx context.Context, id uuid.UUID, name string, version int) error {
    tag, err := s.db.Exec(ctx, `
        UPDATE tenants
        SET name = $1, version = version + 1
        WHERE id = $2 AND version = $3`,
        name, id, version)
    if err != nil {
        return err
    }
    if tag.RowsAffected() == 0 {
        return ErrVersionConflict // return HTTP 409 or 412
    }
    return nil
}
```

When to use pessimistic lock (`SELECT ... FOR UPDATE`)? When conflicts are very common and retry is costly.

---

## Q15. Scenario: You save a row in the DB and then publish a message to RabbitMQ. The app crashes between the two steps. What happens, and how do you fix it?

**Answer:**
Problem: the DB has the row, but no message was sent. The system is out of sync. This is the "dual write" problem.

Fix: **Transactional Outbox**.
1. In one DB transaction, write the business row and an outbox row.
2. A separate relay reads unpublished rows and publishes them.
3. After publish succeeds, mark the row as published.

```go
func (s *Service) CreateTenant(ctx context.Context, slug string) (*Task, error) {
    tx, err := s.db.Begin(ctx)
    if err != nil {
        return nil, err
    }
    defer tx.Rollback(ctx) // safe after commit: returns ErrTxClosed

    tenantID := uuid.New()
    if _, err := tx.Exec(ctx,
        `INSERT INTO tenants (id, slug, status) VALUES ($1,$2,'pending')`,
        tenantID, slug); err != nil {
        return nil, err
    }

    taskID := uuid.New()
    if _, err := tx.Exec(ctx,
        `INSERT INTO tasks (id, tenant_id, type, status) VALUES ($1,$2,'create','queued')`,
        taskID, tenantID); err != nil {
        return nil, err
    }

    if err := tx.Commit(ctx); err != nil {
        return nil, err
    }
    return &Task{ID: taskID}, nil // nothing published yet
}

// relay (runs in background)
func (r *Relay) Run(ctx context.Context) {
    t := time.NewTicker(time.Second)
    defer t.Stop()
    for {
        select {
        case <-ctx.Done():
            return
        case <-t.C:
            r.publishBatch(ctx)
        }
    }
}
```

Trade-off: the relay can publish the same message twice (crash after publish, before marking). So the consumer **must be idempotent** (see Q20).

---

## Q16. Scenario: Multiple relay instances run at once. How do they not publish the same row?

**Answer:**
Use `FOR UPDATE SKIP LOCKED`. Each instance locks different rows.

```go
rows, err := tx.Query(ctx, `
    SELECT id, payload
    FROM tasks
    WHERE published_at IS NULL
    ORDER BY created_at
    LIMIT 50
    FOR UPDATE SKIP LOCKED`)
```

Other instances skip locked rows and take the next ones. No waiting, no duplicates from the same batch.

---

## Q17. Scenario: A query that was fast is now slow in production. How do you investigate?

**Answer:**
1. Run `EXPLAIN (ANALYZE, BUFFERS)` on the query.
2. Look for `Seq Scan` on a big table. Add an index.
3. Check if the index matches the `WHERE` and `ORDER BY` order.
4. Check for `OFFSET` with large values. Use keyset pagination.
5. Check connection pool size and wait time.

Keyset pagination example:

```go
rows, err := db.Query(ctx, `
    SELECT id, slug, created_at
    FROM tenants
    WHERE (created_at, id) < ($1, $2)
    ORDER BY created_at DESC, id DESC
    LIMIT $3`, lastCreatedAt, lastID, 50)
```

`OFFSET 100000` reads and throws away 100000 rows. Keyset does not.

---

## Q18. Scenario: Your service has many pods. The DB runs out of connections. What do you check?

**Answer:**
Total connections = pods × pool size. This can exceed Postgres `max_connections`.

- Set pool limits clearly.
- Use PgBouncer if you have many pods.
- Always release connections: close `rows`, finish transactions.

```go
cfg, _ := pgxpool.ParseConfig(dsn)
cfg.MaxConns = 10
cfg.MinConns = 2
cfg.MaxConnLifetime = 30 * time.Minute
cfg.MaxConnIdleTime = 5 * time.Minute
pool, err := pgxpool.NewWithConfig(ctx, cfg)
```

With `database/sql` the same ideas apply: `SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`.

Common leak: forget `defer rows.Close()` or forget `tx.Rollback()` on an error path.

---

# 5. HTTP API design

## Q19. Scenario: Create tenant takes 2 minutes (provisioning). How do you design the API?

**Answer:**
Make it **asynchronous**. Return `202 Accepted` with a task ID. The client polls the task.

```go
func (h *Handler) CreateTenant(w http.ResponseWriter, r *http.Request) {
    var req struct {
        Slug string `json:"slug"`
    }
    r.Body = http.MaxBytesReader(w, r.Body, 1<<20) // 1 MB limit
    dec := json.NewDecoder(r.Body)
    dec.DisallowUnknownFields()
    if err := dec.Decode(&req); err != nil {
        http.Error(w, "bad json", http.StatusBadRequest)
        return
    }

    task, err := h.svc.CreateTenant(r.Context(), req.Slug)
    if err != nil {
        writeError(w, err)
        return
    }

    w.Header().Set("Location", "/v1/tasks/"+task.ID.String())
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusAccepted)
    json.NewEncoder(w).Encode(map[string]any{"task_id": task.ID, "status": "queued"})
}
```

Good points to mention: `Location` header, body size limit, validation, and a `GET /v1/tasks/{id}` endpoint.

---

## Q20. Scenario: A mobile client retries POST after a timeout. Now you have two tenants. How do you fix it?

**Answer:**
Use an **idempotency key**. The client sends `Idempotency-Key: <uuid>`. The server saves the key and the result. On the second request with the same key, return the saved result.

```go
func (s *Store) CreateWithKey(ctx context.Context, key string, slug string) (uuid.UUID, error) {
    var taskID uuid.UUID
    err := s.db.QueryRow(ctx, `
        INSERT INTO idempotency (key, task_id)
        VALUES ($1, $2)
        ON CONFLICT (key) DO UPDATE SET key = EXCLUDED.key
        RETURNING task_id`, key, uuid.New()).Scan(&taskID)
    return taskID, err
}
```

(Real code also stores a hash of the request body. Same key with a different body should return 422.)

---

## Q21. Scenario: Add Go 1.22+ routing and a middleware chain.

**Answer:**
Go 1.22 `ServeMux` supports methods and path values.

```go
func routes(h *Handler) http.Handler {
    mux := http.NewServeMux()
    mux.HandleFunc("POST /v1/tenants", h.CreateTenant)
    mux.HandleFunc("GET /v1/tenants/{id}", h.GetTenant)
    mux.HandleFunc("PATCH /v1/tenants/{id}", h.PatchTenant)
    mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, _ *http.Request) {
        w.WriteHeader(http.StatusOK)
    })

    return Chain(mux, Recover, RequestID, Logging)
}

func Chain(h http.Handler, mws ...func(http.Handler) http.Handler) http.Handler {
    for i := len(mws) - 1; i >= 0; i-- {
        h = mws[i](h)
    }
    return h
}
```

---

# 6. Messaging and reliability

## Q22. Scenario: RabbitMQ delivers the same message twice. How do you make the consumer safe?

**Answer:**
"At-least-once" delivery means duplicates will happen. Make the handler **idempotent**.

Two tools:
1. **State guard.** Only allow valid transitions. A second `done` on a task already `done` does nothing.
2. **Message ID.** Save processed IDs. Skip if seen.

```go
func (s *Store) MarkTaskDone(ctx context.Context, taskID uuid.UUID) (bool, error) {
    tag, err := s.db.Exec(ctx, `
        UPDATE tasks
        SET status = 'done', finished_at = now()
        WHERE id = $1 AND status IN ('queued','running')`, taskID)
    if err != nil {
        return false, err
    }
    return tag.RowsAffected() == 1, nil // false = already done, safe to ack
}
```

Note: the same business event can arrive with a **new** message ID (for example if the worker made a new UUID on retry). So a state guard is stronger than only a message ID check.

---

## Q23. Scenario: A bad message crashes the handler every time. The queue is stuck. What do you do?

**Answer:**
This is a **poison message**. Do not requeue it forever.

- Bad JSON or invalid data (permanent error): send to a **dead-letter queue** (DLQ). Use `Nack(requeue=false)`.
- Temporary error (DB down): requeue with delay or retry limit.

```go
for d := range deliveries {
    err := handle(ctx, d.Body)
    switch {
    case err == nil:
        d.Ack(false)
    case errors.Is(err, ErrPermanent):
        d.Nack(false, false) // goes to DLQ
    default:
        d.Nack(false, true)  // retry (add backoff in real systems)
    }
}
```

Also: recover from panics inside the handler so one bad message does not stop the consumer.

---

## Q24. Scenario: Messages can arrive out of order (an "update" before "create"). How do you handle it?

**Answer:**
Do not trust order. Use one of these:
- **Version or sequence number** in each message. Ignore if older than stored.
- **State machine.** Reject invalid transitions.
- If the event is early, requeue with a delay.

```go
UPDATE tenants
SET status = $1, last_seq = $2
WHERE id = $3 AND last_seq < $2
```

If `RowsAffected` is 0, the message is old. Ack and ignore it.

---

## Q25. Scenario: An external API fails often. Add retry the right way.

**Answer:**
Rules:
- Retry only temporary errors (timeouts, 502, 503, 429). Not 400 or 404.
- Use exponential backoff **with jitter**.
- Set a max attempts and a total time limit.
- Only retry idempotent calls (or use idempotency keys).
- Respect `ctx`.

```go
func Retry(ctx context.Context, attempts int, fn func() error) error {
    var err error
    delay := 200 * time.Millisecond
    for i := 0; i < attempts; i++ {
        if err = fn(); err == nil {
            return nil
        }
        if !isTemporary(err) {
            return err
        }
        jitter := time.Duration(rand.Int64N(int64(delay) / 2))
        select {
        case <-time.After(delay + jitter):
        case <-ctx.Done():
            return ctx.Err()
        }
        delay *= 2
    }
    return fmt.Errorf("after %d attempts: %w", attempts, err)
}
```

Add a **circuit breaker** if the dependency is down for a long time. It stops you from hurting it more.

---

# 7. Performance and memory

## Q26. Scenario: The service uses too much CPU. How do you profile it?

**Answer:**
Use `pprof`.

```go
import _ "net/http/pprof"

go func() {
    // bind to localhost only. Do not expose to the internet.
    log.Println(http.ListenAndServe("127.0.0.1:6060", nil))
}()
```

Commands:

```bash
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30   # CPU
go tool pprof http://localhost:6060/debug/pprof/heap                 # memory
go tool pprof http://localhost:6060/debug/pprof/goroutine            # leaks
```

Inside pprof use `top`, `list FuncName`, and `web`.

Also use `go test -bench . -benchmem` for micro-benchmarks. Use `benchstat` to compare before and after.

---

## Q27. Scenario: Your code allocates too much and GC pauses are visible. What do you try?

**Answer:**
Measure first. Then try, in order:

1. **Pre-allocate** slices and maps when you know the size.
2. **Avoid** string concatenation in loops. Use `strings.Builder`.
3. **Reuse** buffers with `sync.Pool`.
4. Pass pointers carefully. Small structs are often faster by value.
5. Check escape analysis: `go build -gcflags="-m"`.
6. Tune `GOMEMLIMIT` in containers (Go 1.19+).

```go
// bad: grows many times
var out []string
for _, id := range ids {
    out = append(out, format(id))
}

// good: one allocation
out := make([]string, 0, len(ids))
for _, id := range ids {
    out = append(out, format(id))
}
```

```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

func render(v any) []byte {
    b := bufPool.Get().(*bytes.Buffer)
    defer func() { b.Reset(); bufPool.Put(b) }()
    json.NewEncoder(b).Encode(v)
    return append([]byte(nil), b.Bytes()...) // copy before returning buffer
}
```

---

## Q28. Trap question: What is wrong here?

```go
func firstThree(big []byte) []byte {
    return big[:3]
}
```

**Answer:**
The small slice still points to the same big array. The GC cannot free the big array while the small slice lives. This is a memory leak.

Fix: copy.

```go
func firstThree(big []byte) []byte {
    out := make([]byte, 3)
    copy(out, big)
    return out
}
// or: slices.Clone(big[:3])
```

Another slice trap: `append` may or may not change the original array. This depends on capacity.

```go
a := make([]int, 3, 10)
b := append(a, 1)
c := append(a, 2) // overwrites b[3]!  b[3] is now 2
```

---

## Q29. When do you use a pointer receiver, and when a value receiver?

**Answer:**
Use a **pointer receiver** when:
- The method changes the struct.
- The struct is large.
- The struct has a mutex (copying a mutex is a bug; `go vet` warns).

Use a **value receiver** for small, immutable types (like `time.Time`).

Be consistent. If one method has a pointer receiver, use pointer receivers for all methods of that type.

---

# 8. Testing

## Q30. Scenario: Write a table-driven test with subtests and parallel run.

**Answer:**

```go
func TestValidateSlug(t *testing.T) {
    tests := []struct {
        name    string
        slug    string
        wantErr bool
    }{
        {"ok", "acme-corp", false},
        {"empty", "", true},
        {"uppercase", "Acme", true},
        {"too long", strings.Repeat("a", 64), true},
        {"space", "a b", true},
    }

    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            t.Parallel()
            err := ValidateSlug(tc.slug)
            if (err != nil) != tc.wantErr {
                t.Fatalf("slug %q: err=%v, wantErr=%v", tc.slug, err, tc.wantErr)
            }
        })
    }
}
```

---

## Q31. Scenario: How do you test code that uses a database or message broker?

**Answer:**
Two layers:

1. **Unit tests** with interfaces and fakes. Fast. Test business rules.
2. **Integration tests** with real Postgres and RabbitMQ (Docker Compose or testcontainers). Slower. Test SQL, transactions, and races.

Define small interfaces **where you use them** (consumer side):

```go
type TenantStore interface {
    GetTenant(ctx context.Context, id uuid.UUID) (*Tenant, error)
}

type fakeStore struct {
    tenant *Tenant
    err    error
}

func (f fakeStore) GetTenant(context.Context, uuid.UUID) (*Tenant, error) {
    return f.tenant, f.err
}
```

Do not mock the database for SQL logic. A mock will not catch a wrong query or a missing unique index.

---

## Q32. Scenario: Test an HTTP handler without starting a server.

**Answer:**

```go
func TestGetTenant_NotFound(t *testing.T) {
    h := &Handler{svc: fakeService{err: ErrNotFound}}

    req := httptest.NewRequest(http.MethodGet, "/v1/tenants/123", nil)
    req.SetPathValue("id", "123")
    rec := httptest.NewRecorder()

    h.GetTenant(rec, req)

    if rec.Code != http.StatusNotFound {
        t.Fatalf("got %d, want 404", rec.Code)
    }
}
```

---

## Q33. Scenario: A test fails only sometimes (flaky). What do you check?

**Answer:**
- Run with `-race` and `-count=100`.
- Look for `time.Sleep` used to wait. Use channels, `sync.WaitGroup`, or polling with a timeout.
- Shared global state between tests.
- Map iteration order (random in Go).
- Real clock usage. Inject a clock.

```bash
go test -race -count=100 -run TestName ./...
```

---

# 9. Production and debugging

## Q34. Scenario: The service is up but users see errors. How do you add observability?

**Answer:**
Use the three signals:

1. **Logs.** Structured, with request ID. Use `log/slog`.
2. **Metrics.** Rate, errors, duration (RED). Use Prometheus.
3. **Traces.** Follow a request across services. Use OpenTelemetry.

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))

logger.Info("task finished",
    "task_id", taskID,
    "tenant_id", tenantID,
    "duration_ms", elapsed.Milliseconds(),
)
```

Never log secrets, tokens, or full personal data.

Also add `/healthz` (is the process alive) and `/readyz` (can it serve: DB reachable?).

---

## Q35. Scenario: The app is OOM-killed in Kubernetes, but heap profile looks small. Why?

**Answer:**
Possible reasons:
- Go does not know the container limit. Set `GOMEMLIMIT` (about 80-90% of the limit).
- Many goroutines, each with its own stack.
- Large buffers read fully into memory (`io.ReadAll` on big bodies). Stream instead.
- Memory outside the Go heap: cgo, mmap.
- Go gives freed memory back to the OS slowly. Look at RSS vs heap in use.

Fix big-body reads:

```go
// bad
data, _ := io.ReadAll(r.Body)

// good: stream
io.Copy(dst, http.MaxBytesReader(w, r.Body, 50<<20))
```

---

## Q36. Scenario: Deploy a new version with zero downtime. What must the app support?

**Answer:**
- Graceful shutdown (Q9).
- Readiness probe so traffic goes only to ready pods.
- **Backward-compatible DB changes.** Use the expand/contract pattern:
  1. Add new column (nullable). Deploy code that writes both.
  2. Backfill data.
  3. Deploy code that reads new column.
  4. Drop old column later.
- Consumers must handle old and new message formats during rollout.

---

# 10. Design and code review

## Q37. Code review: what is wrong with this code?

```go
func (s *Service) Process(ids []string) {
    for _, id := range ids {
        go func() {
            t, _ := s.store.Get(context.Background(), id)
            s.handle(t)
        }()
    }
}
```

**Answer:**
1. Ignored error (`_`). `t` may be nil. Panic risk.
2. `context.Background()` ignores caller cancel and timeout.
3. Unlimited goroutines. 1 million ids means 1 million goroutines.
4. No way to wait for completion or collect errors.
5. A panic in the goroutine kills the whole process.

Better:

```go
func (s *Service) Process(ctx context.Context, ids []string) error {
    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(10)
    for _, id := range ids {
        g.Go(func() error {
            t, err := s.store.Get(ctx, id)
            if err != nil {
                return fmt.Errorf("get %s: %w", id, err)
            }
            return s.handle(ctx, t)
        })
    }
    return g.Wait()
}
```

---

## Q38. How do you structure a Go service?

**Answer:**
Keep it simple. Example (like this repo):

```text
cmd/
  controlplane/main.go    # wire things, start server
  worker/main.go
internal/
  app/
    http.go               # handlers
    service.go            # business rules
    store.go              # SQL
    broker.go             # RabbitMQ
    model.go              # types, state machine
```

Principles:
- `main` only wires dependencies. No business logic.
- Pass dependencies in constructors. No global variables.
- Use `internal/` to stop outside imports.
- Accept interfaces, return structs.
- Avoid packages named `utils` or `common`.
- Do not split into many packages too early.

---

## Q39. Scenario: Model a tenant lifecycle (`pending -> active -> deleting -> deleted`) so invalid changes are impossible.

**Answer:**
Use an explicit state machine. Keep allowed transitions in one place. Enforce it also in SQL.

```go
type Status string

const (
    StatusPending  Status = "pending"
    StatusActive   Status = "active"
    StatusDeleting Status = "deleting"
    StatusDeleted  Status = "deleted"
)

var allowed = map[Status][]Status{
    StatusPending:  {StatusActive, StatusDeleting},
    StatusActive:   {StatusDeleting},
    StatusDeleting: {StatusDeleted},
}

func (s Status) CanMoveTo(next Status) bool {
    return slices.Contains(allowed[s], next)
}
```

In SQL, put the current state in the `WHERE` clause, so two workers cannot both win:

```sql
UPDATE tenants SET status = 'active'
WHERE id = $1 AND status = 'pending';
```

---

## Q40. Generics: when do you use them?

**Answer:**
Use generics when the same logic works for many types and you would copy code. Do not use them just to look clever.

```go
func Map[T, U any](in []T, f func(T) U) []U {
    out := make([]U, 0, len(in))
    for _, v := range in {
        out = append(out, f(v))
    }
    return out
}

type Number interface {
    ~int | ~int64 | ~float64
}

func Sum[T Number](xs []T) T {
    var total T
    for _, x := range xs {
        total += x
    }
    return total
}
```

Prefer an interface when behavior differs by type. Prefer generics when only the data type differs.

---

# 11. Quick-fire round

| Question | Short answer |
|---|---|
| Buffered vs unbuffered channel? | Unbuffered: sender waits for receiver. Buffered: sender waits only when full. |
| What happens reading from a closed channel? | Returns zero value, `ok=false`. No panic. |
| Sending to a closed channel? | Panic. |
| Nil channel behavior? | Blocks forever on send and receive. Useful in `select` to disable a case. |
| `defer` order? | Last in, first out. Arguments are evaluated when `defer` is declared. |
| `defer` in a loop? | Runs at function end, not loop end. Wrap in a function if needed. |
| Array vs slice? | Array has fixed size and is copied by value. Slice is a view (pointer, len, cap). |
| Is a map ordered? | No. Order is random on purpose. |
| Can you compare two slices with `==`? | No. Use `slices.Equal`. |
| `make` vs `new`? | `make` for slice, map, channel. `new(T)` returns `*T` with zero value. |
| What is `GOMAXPROCS`? | Number of OS threads running Go code at once. Default is CPU count. |
| Goroutine vs thread? | Goroutine is light (about 2 KB start stack), scheduled by Go runtime. |
| `sync.Mutex` vs channel? | Mutex to protect shared state. Channel to pass ownership or signal events. |
| `sync.Once`? | Run something exactly once, even from many goroutines. |
| `atomic` vs mutex? | `atomic` for a single counter or flag. Mutex for many fields together. |
| What is `init()`? | Runs before `main`. Avoid side effects there. |
| `string` vs `[]byte`? | String is immutable. Converting copies the data. |
| `rune`? | Alias for `int32`. One Unicode code point. |
| Embedding vs inheritance? | Go has no inheritance. Embedding gives composition and method promotion. |
| What is `go vet`? | Static checks for common bugs. Run it in CI with `staticcheck` or `golangci-lint`. |
| `go.mod` `replace`? | Use a local or forked module. Do not commit local-path replaces to main. |
| Value in interface and `==`? | Comparing uncomparable dynamic types (slices, maps) panics at runtime. |
| `time.After` in a loop? | Can leak timers on older Go. Use `time.NewTimer` and `Stop`. |
| `select` with many ready cases? | Go picks one at random. |

---

## Tips for the interview

1. **Say the trade-off.** "I choose X because Y. The cost is Z."
2. **Start with the failure case.** "What if the pod dies here?" This shows senior thinking.
3. **Name the guarantee.** At-most-once, at-least-once, exactly-once (usually at-least-once plus idempotency).
4. **Use the database as the judge** for uniqueness and state. Do not trust in-memory checks across pods.
5. **Show you measure first.** Profile before you optimize.
6. **Be honest.** If you do not know, say how you would find out.
