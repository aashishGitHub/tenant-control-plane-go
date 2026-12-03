# Go interview questions and sample answers for mid-to-senior developers

**For a first pass**, practise questions 2, 6, 10–16 and 19 aloud. Then pick one production scenario from questions 20–28. Explain what you would check first, what finding would change your mind, and how you would know the fix worked.

Code blocks are small examples. Some belong inside a function and omit package and import lines. All incidents and numbers below are **illustrative**. For experience questions, use your own role, observations and results.

## Language fundamentals

### 1. Does Go pass arguments by value or by reference?

**Go copies every argument.** If I pass a struct, the function gets a copy. If I pass a pointer, the function gets a copy of the address and can change the original value.

```go
type Account struct{ Balance int }

func deposit(a *Account, amount int) {
    a.Balance += amount
}

// Inside main:
a := Account{Balance: 10}
deposit(&a, 5)
fmt.Println(a.Balance) // 15
```

**Follow-up.** Copying a struct is shallow. If it contains a slice, both structs can still reach the same underlying elements.

### 2. What is the difference between an array and a slice? What will this print?

**An array has a fixed length. A slice is a view into an underlying array.** Its length tells me how many elements I can access. Its capacity tells me how far it can grow from its starting position before it needs another array.

```go
values := []int{10, 20, 30}
first := values[:1]        // length 1, capacity 3
first = append(first, 99)
fmt.Println(values)        // [10 99 30]
```

**Why?** There was space after the first element, so append reused the array and overwrote 20. To give the caller an independent slice of integers, use `slices.Clone(values[:1])`. That costs a copy. To prevent only the append from overwriting later elements, use `values[:1:1]`. Its existing first element is still shared.

### 3. What do nil, make and new mean?

**Nil is the zero value for types such as pointers, slices, maps and channels.** A nil slice is ready for append. A nil map allows reads, but assigning a key panics. A send or receive on a nil channel waits forever.

```go
var names []string
names = append(names, "Ada")

counts := make(map[string]int)
counts["go"]++
n := new(int)              // pointer to an int initially holding 0
fmt.Println(counts["go"], *n) // 1 0
```

Use `make` to initialize a slice, map or channel. If the zero value already does what you need, a plain declaration is enough.

### 4. How do you distinguish a missing map key from a stored zero?

**Read the second return value.** This matters when zero is a valid business value, such as an account with zero credits.

```go
credits := map[string]int{"Ada": 0}
amount, found := credits["Ada"]
fmt.Println(amount, found) // 0 true
amount, found = credits["Li"]
fmt.Println(amount, found) // 0 false
```

**Follow-up.** Go leaves map iteration order unspecified. If an API promises sorted results, collect the keys and sort them before building the response.

### 5. Why does len on a string sometimes give a surprising answer?

**It counts bytes.** Go strings hold bytes. When a string contains UTF-8 text, a character can take several bytes. A rune represents a Unicode code point.

```go
s := "Go界"
fmt.Println(len(s))                    // 5 bytes
fmt.Println(utf8.RuneCountInString(s)) // 3 code points
for offset, r := range s {
    fmt.Printf("%d %c\n", offset, r)   // offsets 0, 1, 2
}
```

**Follow-up.** A visible symbol such as a family emoji can contain several code points. Clarify what “100 characters” means before implementing a user-facing limit.

### 6. What is an interface, and where would you define one?

**An interface describes behavior a caller needs.** A type satisfies it by having the required methods. I usually define a small interface near the code that uses it.

```go
func writeReceipt(w io.Writer, id string) error {
    _, err := fmt.Fprintln(w, "Receipt", id)
    return err
}
```

A file and a `*bytes.Buffer` both satisfy `io.Writer`. Production can write a file and a test can inspect a buffer. If there is only one implementation and the caller needs the whole concrete type, returning that type keeps the API simple.

### 7. When do you use a pointer receiver? Can a value call its methods?

**Use a pointer receiver when a method changes the original value**, or when copying the value would be expensive or unsafe. A receiver is the value before the method name.

```go
type Counter struct{ N int }
func (c *Counter) Inc() { c.N++ }

// Inside main:
var c Counter
c.Inc()                           // Go can take the address of c
var incrementer interface{ Inc() } = &c
incrementer.Inc()
fmt.Println(c.N)                  // 2
```

Only `*Counter` satisfies this interface. Calling a method on an addressable variable is more permissive than assigning a value to an interface. A struct containing a mutex should also use pointer receivers to avoid copying the lock after use.

### 8. How can an error look nil and still pass an err != nil check?

**An interface holds a concrete type and a value.** A typed nil pointer stored in an error still has a concrete type.

```go
type LookupError struct{}
func (*LookupError) Error() string { return "lookup failed" }

func lookup() error {
    var problem *LookupError
    return problem
}

// Inside main:
fmt.Println(lookup() == nil) // false
```

**Fix.** Return `nil` explicitly on success. Return a populated error on failure.

### 9. When would you use generics?

**Use a type parameter when the same algorithm works for several types.** A constraint tells the compiler what operations the algorithm needs.

```go
func contains[T comparable](items []T, target T) bool {
    for _, item := range items {
        if item == target {
            return true
        }
    }
    return false
}
```

Here `comparable` allows equality checks, so the same function works for strings and integers. In production, `slices.Contains` already handles this case. If different types each implement their own behavior, a small interface is usually easier to explain.

## Errors and concurrency

### 10. How do you add context to an error and still let the caller inspect it?

**Wrap the error with %w.** I add the operation that failed. The caller can use `errors.Is` to look for a known error or `errors.As` to inspect a particular error type.

```go
func readConfig(path string) ([]byte, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("read config %q: %w", path, err)
    }
    return data, nil
}
```

For example, `errors.Is(err, fs.ErrNotExist)` still works. Comparing message strings breaks as soon as someone improves the wording. Log the error where the request or job outcome is decided so one failure produces one useful event.

### 11. When do defer, panic and recover make sense?

**Defer schedules cleanup for when the surrounding function returns.** Deferred calls run in reverse order. Use ordinary errors for expected failures such as a missing file.

```go
func printOrder() {
    n := 1
    defer fmt.Println(n) // argument evaluated now
    n = 2
    fmt.Println(n)
} // prints 2, then 1
```

A panic unwinds the current goroutine and runs its deferred calls. A deferred function in that goroutine can call `recover()`, for example at a request boundary to record an unexpected failure. A parent goroutine cannot recover a child’s panic. Inside a long loop, use a per-item helper when each resource needs closing before the next iteration.

### 12. What is a goroutine? How do you know its work has finished?

**A goroutine is a task scheduled by the Go runtime.** The runtime runs many goroutines on operating-system threads. Concurrency lets tasks make progress independently. Parallelism means work actually runs at the same time.

```go
var wg sync.WaitGroup
wg.Add(1) // register the task before starting it
go func() {
    defer wg.Done()
    fmt.Println("receipt sent")
}()
wg.Wait()
```

`Wait` joins the tasks. A sleep only guesses when they might finish. A WaitGroup tracks completion. If a caller also needs errors, design a result path for them.

### 13. Buffered or unbuffered channel? Who closes it?

**An unbuffered send waits for a receiver. A buffered channel holds a limited number of values.** Once the buffer fills, the next send waits. That slowing of the producer is called **backpressure**.

```go
jobs := make(chan string, 2)
jobs <- "A"
jobs <- "B"
close(jobs)
for job := range jobs {
    fmt.Println(job) // A, then B, then the loop ends
}
```

The sender side closes a channel when it can guarantee all sends are finished. With several senders, a coordinator can wait for them and close it once. Sending after close panics. A receiver can drain buffered values after close. A one-shot exchange can finish without closing the channel.

### 14. How do context and select stop wasted work?

**A context carries a deadline or cancellation signal across calls.** Cancellation is cooperative. A goroutine must check the signal or call an operation that observes it. A select waits for a channel operation that can proceed.

```go
func sendResult(ctx context.Context, out chan<- int, n int) error {
    select {
    case out <- n:
        return nil
    case <-ctx.Done():
        return ctx.Err()
    }
}
```

If the receiver leaves, cancelling the context gives this sender an exit. If both cases are ready, either may run. In an HTTP handler, start with `r.Context()`, pass it to downstream calls, and call the cancel function when you create a child with `context.WithTimeout`. [Go context documentation](https://pkg.go.dev/context)

### 15. When would you use a mutex, a channel or an atomic operation?

**I choose based on what needs protecting.** For a map used by several handlers, a mutex can keep a whole update together. For handing a job to another goroutine, a channel expresses the handoff. For an independent request counter, an atomic increment can be enough.

```go
type Counts struct {
    mu sync.Mutex
    byName map[string]int
}

func (c *Counts) Add(name string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    if c.byName == nil {
        c.byName = make(map[string]int)
    }
    c.byName[name]++
}
```

Readers must use the same lock too. Keep network calls outside the lock. Consider `RWMutex` when concurrent reads could help, and benchmark with realistic contention. Two atomic increments alone cannot enforce a rule that involves two balances together.

### 16. How would you process many jobs with limited concurrency?

**Start a fixed number of workers and let them pull from one queue.** This bounds active work and makes the producer wait when workers are busy. Here the input is finite and each job runs to completion.

```go
func processAll(ids []int, handle func(int)) {
    jobs := make(chan int)
    var wg sync.WaitGroup
    for w := 0; w < 4; w++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for id := range jobs {
                handle(id)
            }
        }()
    }
    for _, id := range ids {
        jobs <- id
    }
    close(jobs)
    wg.Wait()
}
```

**Senior follow-up.** Four workers means at most four active calls per invocation. If every HTTP request starts its own pool, total concurrency still grows. To protect one shared downstream system, enforce a shared limit, decide how long callers can queue, and make queue waits and I/O cancellable. Decide with the caller whether one failed job should stop the batch.

### 17. How would you explain a data race versus a deadlock?

**A data race means goroutines access the same memory without synchronization and at least one writes. A deadlock means tasks are waiting for each other and cannot progress.**

```go
ch := make(chan int)
// ch <- 1            // would wait forever here
// fmt.Println(<-ch)  // this line could never run

go func() { ch <- 1 }()
fmt.Println(<-ch)     // prints 1
```

For a race, run `go test -race ./...` on tests that actually run the conflicting paths. For a hang, inspect goroutine stacks to see who is waiting for whom. A server can keep serving health checks while some handlers are deadlocked.

## Testing and service design

### 18. How would you test Go code without a database or network?

**Test the rule directly, then test the real boundary separately.** A table-driven test puts inputs and expected outputs next to each other. For the receipt writer in question 6, a buffer gives the test a real writer it can inspect.

```go
func TestWriteReceipt(t *testing.T) {
    for _, id := range []string{"A1", "B2"} {
        t.Run(id, func(t *testing.T) {
            var out bytes.Buffer
            if err := writeReceipt(&out, id); err != nil {
                t.Fatal(err)
            }
            if got, want := out.String(), "Receipt "+id+"\n"; got != want {
                t.Fatalf("got %q, want %q", got, want)
            }
        })
    }
}
```

**Follow-up.** Add a writer that returns an error to test the failure path. For HTTP, send an `httptest.NewRequest` into the handler with an `httptest.NewRecorder` and check status and body. Use a real test database for constraints, transactions and SQL behavior.

### 19. How would you structure a small Go API?

**I follow one request through the code.** The handler parses input and writes the HTTP response. A service function applies the business rule. The database code reads or writes records. I pass dependencies into the code that needs them.

**Illustrative example.** For “reserve a seat,” the handler validates the seat ID. The service asks the store to reserve it. The database enforces one reservation per seat. The handler maps “already reserved” to HTTP 409. A fake store can test that mapping, and a database integration test can send two competing reservations and check that only one succeeds.

**Trade-off.** A small endpoint can begin with a handler and a function. A separate interface earns its place when a caller needs a clear boundary. Keep the database constraint even if the handler checks availability first, because another request can arrive between the check and the write.

## Production scenarios and performance troubleshooting

### 20. An endpoint’s p95 rose from 150 ms to 2 s, but CPU looks normal. Where do you start?

**I first find where the request spent those two seconds.** p95 means 95% of measured requests finished within that time. I compare the same route, traffic level, error rate and deployment version. Then I inspect a slow request trace. A trace breaks one request into timed steps, such as waiting for a connection, running SQL and calling another service.

**Illustrative finding.** SQL execution takes 25 ms, but most of the request is spent acquiring a connection. I check `db.Stats()`. If `InUse` stays at the configured maximum while `WaitCount` and `WaitDuration` grow, callers are queuing for connections. I check for unclosed rows and long transactions before raising the limit. A bigger pool can push the bottleneck into the database. [Managing Go database connections](https://go.dev/doc/database/manage-connections)

**Verify.** Repeat the same load. Compare route p95, errors, database CPU and the increase in pool wait time over equal intervals. A CPU profile alone would miss most of the waiting.

### 21. CPU jumped after a release. How would you find the expensive code?

**I collect a CPU profile while the service is doing the slow work.** A CPU profile samples which functions are running. On an instance with a private local profiling listener enabled, I can capture 30 seconds like this:

```sh
go tool pprof -top "http://localhost:6060/debug/pprof/profile?seconds=30"
```

**Read the output.** A high **flat** time points to work inside that function. High **cumulative** time includes its callees. If a handler has high cumulative time and JSON encoding has high flat time, I inspect what the handler encodes and how often it does it. [Go diagnostics](https://go.dev/doc/diagnostics)

**Illustrative fix.** If a loop encodes the same immutable response once per recipient, encode it once and reuse the bytes. Compare CPU per completed request and p95 at the same throughput. Check response correctness, especially if any fields vary by recipient.

### 22. Memory keeps rising. How do you separate a leak from heavy allocation?

**I ask whether objects stay alive or whether we create lots of short-lived objects.** I compare heap profiles from the same process under similar load, far enough apart for growth to show up. This example assumes the same private profiling listener as question 21.

```sh
go tool pprof -top -inuse_space http://localhost:6060/debug/pprof/heap
go tool pprof -top -alloc_space http://localhost:6060/debug/pprof/allocs
```

**Read the output.** In-use space shows sampled bytes still live as of the profile’s reported GC cycle. Allocation space counts sampled bytes allocated over time, including objects already freed. GC means garbage collection, when Go reclaims unreachable memory. A high cumulative allocation count alone is expected in a busy service.

**Illustrative finding.** A cache keeps every customer ID it has seen. The live heap and cache entry count grow together. I bound the cache, then watch live heap across GC cycles, cache hit rate and database traffic. A lower hit rate is the cost of a smaller cache. If process memory rises while the Go heap stays flat, I also investigate stacks and memory allocated outside the Go heap.

### 23. Goroutine count climbs whenever clients disconnect. How do you find the leak?

**I look for goroutines that still exist after their request has ended.** On a private profiling listener I take two goroutine snapshots after similar bursts of traffic.

```sh
go tool pprof -top http://localhost:6060/debug/pprof/goroutine
```

If the same stack accumulates at a channel send, I inspect who receives the result. A handler may have returned on timeout while its worker still waits to deliver a result. I use the cancellable send from question 14 and pass the request context to the worker’s I/O as well.

**Verify.** Repeatedly start and cancel requests. Check that workers exit and the goroutine count settles near its previous baseline after the burst. A larger buffer merely delays the problem if a producer can keep sending.

### 24. Adding workers made throughput worse. How can you tell why?

**I check what the extra workers are waiting for.** If every worker updates one map under a shared lock, more workers may spend more time waiting than doing useful work. On a representative benchmark I collect a mutex profile.

```sh
go test -run "^$" -bench BenchmarkAggregate -mutexprofile mutex.out ./aggregate
go tool pprof -top mutex.out
```

Here `./aggregate` and `BenchmarkAggregate` stand for the package and benchmark in the service. A hot unlock stack points to a critical section whose lock made others wait. I inspect the work done while that lock was held. If lock waits are small, I look at queue depth, DB pool waits and downstream rate limits instead.

**Illustrative fix.** Each worker counts into its own map, then merges once per batch. That uses extra memory and delays when totals become visible. Compare jobs per second, peak memory and mutex wait time at several worker counts before choosing a limit.

### 25. How would you prove a code change actually improved performance?

**I measure the operation before and after using the same inputs and environment.** A benchmark measures a small operation in isolation. A load test tells me whether users see a difference.

```go
func BenchmarkWriteReceipt(b *testing.B) {
    b.ReportAllocs()
    for i := 0; i < b.N; i++ {
        if err := writeReceipt(io.Discard, "A1"); err != nil {
            b.Fatal(err)
        }
    }
}
```

```sh
go test -run "^$" -bench BenchmarkWriteReceipt -benchmem -count=5
```

Read **ns/op** for time, **B/op** for bytes allocated and **allocs/op** for allocation count. Run the same command on both revisions. Check variation across runs. This benchmark discards output, so it measures formatting and writing to that sink. To claim an endpoint improvement, also measure end-to-end latency and throughput with realistic I/O.

### 26. A downstream times out. Should your Go client retry?

**First ask whether the operation might already have succeeded.** A timeout only tells me the caller stopped waiting. Retrying a read is often safe. Retrying a payment requires a way to recognize the original operation.

**Illustrative example.** A client sends the same idempotency key on every attempt to create an order. The service records the key, the request fingerprint and the result with the order in one transaction. A unique constraint scoped to the customer prevents two concurrent attempts from creating two orders. If a key is reused with different input, reject it. If the work calls an external payment provider, carry a stable key to that provider and reconcile uncertain outcomes.

**Go detail.** Reuse an `http.Client`, attach the caller’s context with `http.NewRequestWithContext`, and close the response body after a successful `Do` call. Retry eligible transient failures only within the remaining deadline, with a cap and randomized backoff. Watch downstream attempts per incoming request so retries do not amplify an outage.

### 27. How would you shut down a Go API during a deployment?

**Stop taking new work, give active requests time to finish, then release their dependencies.** Mark the instance unready so the load balancer can route new traffic elsewhere. Use a fresh timeout context for shutdown because the signal context has already been cancelled.

```go
func drain(srv *http.Server) error {
    ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
    defer cancel()
    return srv.Shutdown(ctx)
}
```

Call this on a termination signal and keep the main goroutine alive until it returns. Shutdown closes listeners and idle connections and waits for active HTTP connections to become idle. Track background workers and upgraded connections separately. If the grace period expires, apply an explicit force-close policy and record unfinished work.

**Verify.** Deploy with one deliberately slow request in flight. Check that it completes within the grace period, new traffic reaches healthy instances, and the old process exits within the platform deadline.

### 28. An export endpoint runs out of memory on large files. What would you change?

**I would stream rows through the encoder instead of building the whole file in memory.** For a CSV export, read a row, encode its fields and write to the response. The next write can slow down when the client reads slowly.

```go
func copyExport(dst io.Writer, src io.Reader) error {
    _, err := io.Copy(dst, src)
    return err
}
```

This is the copy step for an already encoded stream. The benefit disappears if the caller first loads the entire export into a byte slice. For SQL-to-CSV, check scan errors, `rows.Err()` and the CSV writer’s error after flushing. Pass the request context to the query and close the rows when finished.

**Trade-off.** A slow client can hold a DB connection for a long time. For very large reports, generate a file in a background job and serve the finished file. Measure peak memory, time to first byte and how long each export occupies a connection.

### 29. “Tell me about a production issue you personally fixed.” How do you answer?

**Choose one incident where you can explain your own decision.** State the symptom, the evidence that narrowed it down, your change, its cost and the result. If you only tried a technique in a practice service, describe it as a practice exercise.

**Illustrative answer to practise aloud.** “During a load test, requests got slower as we added workers. I expected CPU to rise, but it stayed flat. The DB pool showed callers waiting for connections. I traced one worker and found it held a transaction open while it waited for an HTTP call. I moved that call outside the transaction after checking that its result could be revalidated before commit. I reran the same load and compared pool wait time and p95. I also tested what happened if the data changed between the call and the transaction.”

**Make it yours.** What did *you* observe? Which competing explanation did you rule out? What happened at the same traffic level after the change? Give measured numbers when you have them. If all you verified was that a failing test passed or a queue drained, report that observation precisely.

## Quick recall before the interview

| When the interviewer says… | Start with… | Evidence to mention |
|---|---|---|
| “Why did my slice change?” | Draw the backing array and mark length and capacity. | Predict the values before running the code. |
| “Can this goroutine leak?” | Identify who owns it and how every blocking call ends. | Repeated stacks after requests finish. |
| “It’s slow but CPU is low.” | Locate the wait in one slow request. | Trace spans, pool waits, lock or channel waits. |
| “The service uses too much memory.” | Separate live objects from allocation churn. | Heap profiles across GC cycles and workload size. |
| “Did your optimization work?” | Repeat the same workload on both revisions. | Time per operation, throughput, p95 and errors. |
