# Go Interview Questions — Backend Scenarios

---

## API Design

### 1. How would you design a REST API in Go?

**Answer:**
Use `net/http` (standard library) or a framework like **Gin** or **Chi**. Structure it in layers:

```
handler → service → repository
```

```go
// Handler layer
func (h *UserHandler) GetUser(w http.ResponseWriter, r *http.Request) {
    id := chi.URLParam(r, "id")
    user, err := h.svc.GetUser(r.Context(), id)
    if err != nil {
        http.Error(w, err.Error(), http.StatusNotFound)
        return
    }
    json.NewEncoder(w).Encode(user)
}
```

Key practices:
- Use middleware for logging, auth, rate limiting
- Validate input with struct tags + a validator library
- Return proper HTTP status codes
- Use `context` for deadlines and cancellation

---

### 2. How do you structure a Go microservice project?

**Answer:**
Standard project layout:

```
cmd/
  server/main.go       # entry point
internal/
  handler/             # HTTP handlers
  service/             # business logic
  repository/          # DB access
  middleware/          # auth, logging, rate limit
pkg/                   # shared, reusable code
configs/               # config loading
```

Keep `internal/` for code that should not be imported by other services. Put reusable utilities in `pkg/`.

---

### 3. How do you implement middleware in Go?

**Answer:**
Middleware wraps an `http.Handler`, adding behavior before and/or after the next handler.

```go
func LoggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}
```

Common middleware: logging, authentication, rate limiting, CORS, request ID injection.

---

### 4. How do you handle request validation?

**Answer:**
Use struct tags with a validation library like `github.com/go-playground/validator`:

```go
type CreateUserRequest struct {
    Name  string `json:"name"  validate:"required,min=2,max=50"`
    Email string `json:"email" validate:"required,email"`
    Age   int    `json:"age"   validate:"gte=0,lte=130"`
}

func (h *Handler) Create(w http.ResponseWriter, r *http.Request) {
    var req CreateUserRequest
    json.NewDecoder(r.Body).Decode(&req)
    if err := validate.Struct(req); err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
}
```

---

### 5. How do you version APIs?

**Answer:**
Two common strategies:

- **URL path versioning** (most common): `/api/v1/users`, `/api/v2/users`
- **Header versioning**: `Accept: application/vnd.myapp.v2+json`

URL versioning is simpler, more discoverable, and easier to test.

---

### 6. How do you handle large payload uploads?

**Answer:**
Stream the request body using `io.Reader` instead of loading it entirely into memory:

```go
func uploadHandler(w http.ResponseWriter, r *http.Request) {
    r.Body = http.MaxBytesReader(w, r.Body, 10<<20) // 10MB limit
    defer r.Body.Close()

    // stream directly to storage
    _, err := io.Copy(storageWriter, r.Body)
}
```

For multipart uploads, use `r.ParseMultipartForm()` with a size limit.

---

### 7. How do you implement pagination?

**Answer:**
Two approaches:

**Offset-based** (simpler, but degrades at scale):
```go
// GET /users?page=2&limit=20
offset := (page - 1) * limit
rows, _ := db.QueryContext(ctx, "SELECT * FROM users LIMIT $1 OFFSET $2", limit, offset)
```

**Cursor-based** (preferred for large datasets):
```go
// GET /users?cursor=<last_id>&limit=20
rows, _ := db.QueryContext(ctx, "SELECT * FROM users WHERE id > $1 ORDER BY id LIMIT $2", cursor, limit)
```

Cursor-based avoids the performance O(n) cost of large offsets.

---

### 8. How do you design idempotent APIs?

**Answer:**
Assign a unique **idempotency key** per request (typically provided by the client). Before processing, check if the key has been seen before. If yes, return the cached response.

```go
// Client sends: Idempotency-Key: abc123
key := r.Header.Get("Idempotency-Key")
if cached, ok := redisGet(ctx, key); ok {
    json.NewEncoder(w).Encode(cached)
    return
}
result := processPayment(ctx, req)
redisSet(ctx, key, result, 24*time.Hour)
json.NewEncoder(w).Encode(result)
```

---

### 9. How do you handle API timeouts?

**Answer:**
Use `context.WithTimeout` to enforce a maximum duration per request:

```go
ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
defer cancel()

result, err := svc.FetchData(ctx)
if errors.Is(err, context.DeadlineExceeded) {
    http.Error(w, "request timed out", http.StatusGatewayTimeout)
}
```

---

### 10. How do you implement graceful shutdown?

**Answer:**
Listen for OS signals, then give the server time to drain existing connections before exiting:

```go
srv := &http.Server{Addr: ":8080", Handler: router}

go srv.ListenAndServe()

quit := make(chan os.Signal, 1)
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit

ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
srv.Shutdown(ctx)
```

---

## Concurrency & Performance

### 11. How would you design a worker pool in Go?

**Answer:**
Use a jobs channel and a fixed number of worker goroutines:

```go
func workerPool(numWorkers int, jobs <-chan Job) {
    var wg sync.WaitGroup
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for job := range jobs {
                process(job)
            }
        }()
    }
    wg.Wait()
}
```

Close the `jobs` channel when all jobs are enqueued so workers exit cleanly.

---

### 12. How do you limit goroutine explosion?

**Answer:**
Use a buffered channel as a semaphore to cap concurrent goroutines:

```go
sem := make(chan struct{}, 10) // max 10 concurrent

for _, task := range tasks {
    sem <- struct{}{}        // acquire
    go func(t Task) {
        defer func() { <-sem }() // release
        process(t)
    }(task)
}
```

---

### 13. How do you handle parallel API calls?

**Answer:**
Launch goroutines for each call and aggregate results via channels:

```go
type result struct {
    data interface{}
    err  error
}

ch := make(chan result, len(urls))
for _, url := range urls {
    go func(u string) {
        data, err := fetch(u)
        ch <- result{data, err}
    }(url)
}

for range urls {
    r := <-ch
    if r.err != nil { /* handle */ }
}
```

Use `errgroup` from `golang.org/x/sync` for cleaner error handling.

---

### 14. How do you avoid race conditions?

**Answer:**

- Use **channels** to communicate ownership
- Use **`sync.Mutex`** for protecting shared state
- Use **`sync/atomic`** for simple counters/flags

Always run `go test -race ./...` or `go run -race main.go` to detect data races.

---

### 15. When would you use channels over a mutex?

**Answer:**

| Channels | Mutex |
|----------|-------|
| Communicating data between goroutines | Protecting shared state |
| Pipelines and fan-out patterns | Simple counter or cache protection |
| When ownership transfer is needed | When you just need a guard around a block |

*Go proverb: "Do not communicate by sharing memory; share memory by communicating."*

---

### 16. How do you implement fan-in and fan-out?

**Answer:**

**Fan-out**: Distribute work from one source to multiple workers.

```go
for _, worker := range workers {
    go worker.Process(jobsCh)
}
```

**Fan-in**: Merge multiple channels into one.

```go
func merge(cs ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    for _, c := range cs {
        wg.Add(1)
        go func(ch <-chan int) {
            defer wg.Done()
            for v := range ch { out <- v }
        }(c)
    }
    go func() { wg.Wait(); close(out) }()
    return out
}
```

---

### 17. How do you cancel multiple goroutines?

**Answer:**
Use `context.WithCancel` and pass the context to all goroutines:

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

for i := 0; i < 5; i++ {
    go func(ctx context.Context) {
        for {
            select {
            case <-ctx.Done():
                return // exit when cancelled
            default:
                doWork()
            }
        }
    }(ctx)
}

cancel() // stops all goroutines
```

---

### 18. How do you prevent goroutine leaks?

**Answer:**

- Always close channels when senders are done
- Always respect `context.Done()` in goroutines
- Use `context.WithCancel` or `context.WithTimeout` for goroutine lifecycle
- Use `WaitGroup` to track and wait for goroutines

---

### 19. How would you implement a task queue?

**Answer:**

- **In-process**: Use a buffered channel as the queue
- **Distributed**: Use Redis (RPUSH/BLPOP), Kafka, or RabbitMQ

```go
// Simple in-memory task queue
queue := make(chan Task, 1000)
queue <- task           // enqueue
t := <-queue            // dequeue
```

---

### 20. How do you optimize a slow Go API?

**Answer:**
Approach in steps:

1. **Profile first** with `pprof` to find the actual bottleneck
2. **Optimize DB queries** — add indexes, avoid N+1, use joins
3. **Reduce allocations** — use `sync.Pool`, avoid unnecessary copies
4. **Connection pooling** — configure `db.SetMaxOpenConns`, `db.SetMaxIdleConns`
5. **Parallel I/O** — use goroutines for independent external calls
6. **Caching** — cache frequently read data in Redis or in-memory
7. **Timeout handling** — prevent slow upstream calls from blocking

---

## Database & Storage

### 21. How do you manage DB connections in Go?

**Answer:**
Use `database/sql`'s built-in connection pool. Configure it appropriately:

```go
db, _ := sql.Open("postgres", dsn)
db.SetMaxOpenConns(25)        // max concurrent connections
db.SetMaxIdleConns(25)        // connections to keep open when idle
db.SetConnMaxLifetime(5 * time.Minute)
```

Always use `db.QueryContext(ctx, ...)` to respect timeouts.

---

### 22. How do you handle transactions?

**Answer:**

```go
tx, err := db.BeginTx(ctx, nil)
if err != nil {
    return err
}
defer tx.Rollback() // safe to call after commit

_, err = tx.ExecContext(ctx, "INSERT INTO orders ...")
if err != nil {
    return err // Rollback() called by defer
}

_, err = tx.ExecContext(ctx, "UPDATE inventory ...")
if err != nil {
    return err
}

return tx.Commit()
```

---

### 23. How do you avoid N+1 queries?

**Answer:**
Instead of querying for each related record individually, use **JOINs** or **batch queries**:

```go
// N+1 anti-pattern (don't do this)
for _, user := range users {
    posts, _ := db.QueryContext(ctx, "SELECT * FROM posts WHERE user_id = $1", user.ID)
}

// Better: JOIN
rows, _ = db.QueryContext(ctx, `
    SELECT u.id, u.name, p.title
    FROM users u
    JOIN posts p ON p.user_id = u.id
    WHERE u.id = ANY($1)
`, pq.Array(userIDs))
```

---

### 24. How do you handle DB query timeouts?

**Answer:**
Pass a context with a timeout to every query:

```go
ctx, cancel := context.WithTimeout(r.Context(), 3*time.Second)
defer cancel()

rows, err := db.QueryContext(ctx, "SELECT * FROM products WHERE category = $1", cat)
```

---

### 25. How do you implement retries with exponential backoff?

**Answer:**

```go
func withRetry(ctx context.Context, maxAttempts int, fn func() error) error {
    backoff := 100 * time.Millisecond
    for i := 0; i < maxAttempts; i++ {
        if err := fn(); err == nil {
            return nil
        }
        select {
        case <-ctx.Done():
            return ctx.Err()
        case <-time.After(backoff):
            backoff *= 2
        }
    }
    return errors.New("max retries exceeded")
}
```

---

### 26. How do you design a read-heavy system?

**Answer:**

- Add a **caching layer** (Redis) in front of the DB for frequently read data
- Use **read replicas** for scaling read traffic
- Apply **CDN** for static or semi-static responses
- Set appropriate TTLs to keep caches fresh

---

### 27. How do you implement caching in Go?

**Answer:**

In-process (single instance):
```go
var cache sync.Map
cache.Store("key", value)
v, ok := cache.Load("key")
```

Distributed (multi-instance):
```go
val, err := redisClient.Get(ctx, "key").Result()
if err == redis.Nil {
    val = fetchFromDB()
    redisClient.Set(ctx, "key", val, 5*time.Minute)
}
```

---

### 28. What are cache invalidation strategies?

**Answer:**

| Strategy | Description |
|----------|-------------|
| **TTL (Time-to-Live)** | Cache expires after a set duration |
| **Write-through** | Update cache and DB simultaneously |
| **Write-back** | Update cache immediately; sync DB asynchronously |
| **Cache-aside** | App checks cache first; on miss, loads from DB and populates cache |
| **Event-driven** | Invalidate cache on DB change events (via CDC or message queue) |

---

### 29. How do you handle DB failover?

**Answer:**

- Use **read replicas** and **primary-replica failover** (e.g., PostgreSQL with Patroni)
- Implement **retries with backoff** for transient connection errors
- Use a **circuit breaker** to stop hammering a failing DB
- Pool connections so reconnection is handled at the pool level

---

### 30. How do you ensure data consistency?

**Answer:**

- **Strong consistency**: Use ACID transactions within a single DB
- **Eventual consistency**: Use message queues (Kafka) and idempotent consumers for distributed updates
- Use **optimistic locking** (`version` column) to detect concurrent updates
- Use **distributed transactions** (Saga pattern) sparingly in microservices

---

## Distributed Systems

### 31. How do you implement rate limiting in Go?

**Answer:**

**Single instance** — use `golang.org/x/time/rate` (token bucket):

```go
limiter := rate.NewLimiter(rate.Every(time.Second), 10) // 10 req/sec

func handler(w http.ResponseWriter, r *http.Request) {
    if !limiter.Allow() {
        http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
        return
    }
    // process request
}
```

**Distributed** — use Redis with a sliding window or token bucket implemented via Lua scripts.

---

### 32. How do you implement distributed locks?

**Answer:**
Use Redis `SET NX PX` (set if not exists, with expiry):

```go
ok, err := redisClient.SetNX(ctx, "lock:order:123", "owner-token", 10*time.Second).Result()
if !ok {
    return errors.New("resource is locked")
}
defer redisClient.Del(ctx, "lock:order:123")
```

For production, use **Redlock** (multi-node Redis) for stronger guarantees.

---

### 33. How do you handle service-to-service communication?

**Answer:**

- **REST** (HTTP/JSON): simple, human-readable, good for external APIs
- **gRPC** (HTTP/2 + Protobuf): efficient, type-safe, ideal for internal microservices

```go
// gRPC client call
resp, err := client.GetUser(ctx, &pb.GetUserRequest{Id: userID})
```

Use a **service mesh** (e.g., Istio) or a **sidecar proxy** (e.g., Envoy) for service discovery, retries, and observability.

---

### 34. How do you implement a circuit breaker?

**Answer:**
A circuit breaker stops calling a failing service to give it time to recover.

States: **Closed** (normal) → **Open** (failing, reject calls fast) → **Half-Open** (test recovery)

Use libraries like `github.com/sony/gobreaker`:

```go
cb := gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "order-service",
    MaxRequests: 3,
    Timeout:     30 * time.Second,
})

result, err := cb.Execute(func() (interface{}, error) {
    return orderClient.GetOrder(ctx, id)
})
```

---

### 35. How do you design an event-driven system?

**Answer:**
Use a message broker (Kafka, RabbitMQ, NATS) to decouple producers and consumers:

```
Producer → Kafka Topic → Consumer Group → DB/Cache
```

Key design decisions:
- Partition by entity key for ordering guarantees
- Make consumers **idempotent** (same message processed twice = same result)
- Use a **Dead Letter Queue (DLQ)** for failed messages

---

### 36. How do you handle message retries?

**Answer:**
Use a **Dead Letter Queue (DLQ)**:

1. Attempt to process the message
2. If it fails N times, move it to the DLQ
3. Alert on DLQ messages for manual review or automated reprocessing

```go
// Kafka consumer example using DLQ pattern
func processMessage(msg kafka.Message) error {
    if err := handle(msg); err != nil {
        if msg.Retries >= maxRetries {
            dlqProducer.Send(dlqTopic, msg) // send to DLQ
            return nil
        }
        return err // retry
    }
    return nil
}
```

---

### 37. How do you ensure message ordering?

**Answer:**
In Kafka:
- Messages within a **single partition** are ordered
- Route related messages (e.g., same user ID) to the **same partition** using a consistent key

```go
producer.Produce(&kafka.Message{
    TopicPartition: kafka.TopicPartition{Topic: &topic},
    Key:            []byte(userID), // same key → same partition
    Value:          payload,
})
```

Do not spread related events across partitions if ordering matters.

---

### 38. How do you handle duplicate messages?

**Answer:**
Make consumers **idempotent** using an idempotency key:

```go
func consumeOrder(ctx context.Context, msg OrderEvent) error {
    exists, _ := db.ExecContext(ctx,
        "INSERT INTO processed_events (id) VALUES ($1) ON CONFLICT DO NOTHING",
        msg.EventID,
    )
    if exists.RowsAffected() == 0 {
        return nil // already processed
    }
    return processOrder(ctx, msg)
}
```

---

### 39. How do you scale Go services?

**Answer:**

- Design services to be **stateless** (no in-memory session state)
- Use **horizontal scaling** — run multiple instances behind a load balancer
- Externalize state to Redis, PostgreSQL, or a shared cache
- Use **Kubernetes** with HPA (Horizontal Pod Autoscaler) for automatic scaling
- Profile and optimize before scaling (scaling a slow service just multiplies the problem)

---

### 40. How do you design a high-availability system?

**Answer:**

- **Load balancer** distributes traffic across multiple instances
- **Health checks** remove unhealthy instances from rotation
- **Replicas** for stateful services (DB primary + replicas, Redis Sentinel/Cluster)
- **Multi-region deployment** for disaster recovery
- **Circuit breakers** and **retries** to handle partial failures gracefully

---

## Observability & Debugging

### 41. How do you implement structured logging in Go?

**Answer:**
Use a structured logging library (**zap** or **slog** from Go 1.21+):

```go
logger, _ := zap.NewProduction()
defer logger.Sync()

logger.Info("user created",
    zap.String("user_id", user.ID),
    zap.String("email", user.Email),
    zap.Duration("latency", time.Since(start)),
)
```

Always include: request ID, user ID, latency, status code, error (if any).

---

### 42. How do you trace requests across services?

**Answer:**
Use **OpenTelemetry** for distributed tracing:

```go
tracer := otel.Tracer("order-service")
ctx, span := tracer.Start(ctx, "ProcessOrder")
defer span.End()

span.SetAttributes(attribute.String("order.id", orderID))
```

Export traces to **Jaeger** or **Tempo**, visualize in **Grafana**.

---

### 43. How do you monitor performance?

**Answer:**
Use **Prometheus** for metrics and **Grafana** for dashboards:

```go
requestDuration := prometheus.NewHistogramVec(
    prometheus.HistogramOpts{Name: "http_request_duration_seconds"},
    []string{"method", "path", "status"},
)

// in middleware:
timer := prometheus.NewTimer(requestDuration.WithLabelValues(method, path, status))
defer timer.ObserveDuration()
```

Key metrics to track: request rate, error rate, latency percentiles (P50, P95, P99), goroutine count, GC pause time.

---

### 44. How do you profile a Go application?

**Answer:**
Use `net/http/pprof` to expose profiling endpoints:

```go
import _ "net/http/pprof"
go http.ListenAndServe(":6060", nil)
```

Then:
```bash
go tool pprof http://localhost:6060/debug/pprof/profile   # CPU
go tool pprof http://localhost:6060/debug/pprof/heap      # memory
```

---

### 45. How do you detect memory leaks?

**Answer:**

1. **Heap profiling** — capture heap snapshots over time and compare
2. Watch for growing **goroutine count** (`/debug/pprof/goroutine`)
3. Common sources: goroutine leaks, slice references to large arrays, unclosed HTTP response bodies, global caches with no eviction

```bash
go tool pprof -http :8080 heap.prof
```

---

## Security & Reliability

### 46. How do you secure APIs in Go?

**Answer:**

- **Authentication**: JWT tokens or OAuth2 (e.g., via `github.com/golang-jwt/jwt`)
- **Authorization**: Role/scope checks in middleware
- **HTTPS only**: Use TLS certificates (Let's Encrypt via `autocert`)
- **Rate limiting**: Prevent brute force and abuse

```go
func AuthMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := r.Header.Get("Authorization")
        claims, err := validateJWT(token)
        if err != nil {
            http.Error(w, "unauthorized", http.StatusUnauthorized)
            return
        }
        ctx := context.WithValue(r.Context(), "claims", claims)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

---

### 47. How do you prevent DoS attacks?

**Answer:**

- **Rate limiting** per IP or API key
- **Request body size limits** (`http.MaxBytesReader`)
- **Timeouts** on all connections and requests
- **Connection limits** on the server
- Use a **WAF** or **CDN** (Cloudflare) in front of the service

---

### 48. How do you manage secrets in Go?

**Answer:**

- **Never hardcode** secrets in source code
- Use **environment variables** loaded at startup
- Use a **secrets manager**: HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager
- Rotate secrets regularly and audit access

```go
dsn := os.Getenv("DATABASE_URL")
if dsn == "" {
    log.Fatal("DATABASE_URL is not set")
}
```

---

### 49. How do you validate and sanitize input to prevent injection?

**Answer:**

- **SQL injection**: Always use parameterized queries (`$1`, `$2`) — never string interpolation
- **JSON injection**: Use `encoding/json` decoder — never `fmt.Sprintf` into JSON
- **Input validation**: Use the `validator` package with struct tags
- Sanitize HTML output with `html/template` (auto-escapes)

```go
// Safe: parameterized query
db.QueryContext(ctx, "SELECT * FROM users WHERE email = $1", email)

// Unsafe: never do this
db.QueryContext(ctx, "SELECT * FROM users WHERE email = '"+email+"'")
```

---

### 50. How do you design a fault-tolerant system?

**Answer:**
Layer multiple reliability patterns:

| Pattern | Purpose |
|---------|---------|
| **Retries + exponential backoff** | Handle transient failures |
| **Circuit breaker** | Prevent cascading failures |
| **Timeout** | Bound worst-case latency |
| **Bulkhead** | Isolate failure domains |
| **Fallback** | Return degraded response instead of error |
| **Health checks + auto-restart** | Self-healing via Kubernetes |

No single technique is sufficient — combine them appropriately based on the criticality of each operation.

---

---

## gRPC in Go

### 51. What is gRPC and when do you use it over REST?

**Answer:**

| | REST (HTTP/JSON) | gRPC (HTTP/2 + Protobuf) |
|--|-----------------|--------------------------|
| Protocol | HTTP/1.1 | HTTP/2 |
| Serialization | JSON (text) | Protobuf (binary, 5-10× smaller) |
| Schema | Optional (OpenAPI) | Required (.proto files) |
| Streaming | Polling/SSE | Native bi-directional streaming |
| Type safety | Optional | Strong (generated code) |
| Browser support | Native | Limited (grpc-web) |
| Use case | External APIs, mobile | Internal microservices, high-throughput |

---

### 52. How do you create a gRPC service in Go?

**Answer:**

**1. Define the service in a `.proto` file:**

```protobuf
syntax = "proto3";
package user;
option go_package = "./userpb";

service UserService {
    rpc GetUser(GetUserRequest) returns (User);
    rpc ListUsers(ListUsersRequest) returns (stream User);
}

message GetUserRequest { int64 id = 1; }
message User { int64 id = 1; string name = 2; string email = 3; }
```

**2. Generate Go code:** `protoc --go_out=. --go-grpc_out=. user.proto`

**3. Implement the server:**

```go
type UserServer struct {
    userpb.UnimplementedUserServiceServer
    repo UserRepository
}

func (s *UserServer) GetUser(ctx context.Context, req *userpb.GetUserRequest) (*userpb.User, error) {
    u, err := s.repo.FindByID(ctx, req.Id)
    if err != nil { return nil, status.Errorf(codes.NotFound, "user %d not found", req.Id) }
    return &userpb.User{Id: u.ID, Name: u.Name, Email: u.Email}, nil
}
```

**4. Start server:**
```go
lis, _ := net.Listen("tcp", ":50051")
grpcServer := grpc.NewServer()
userpb.RegisterUserServiceServer(grpcServer, &UserServer{repo: repo})
grpcServer.Serve(lis)
```

---

### 53. How do you add middleware (interceptors) to a gRPC server?

**Answer:**

```go
// Unary interceptor (for simple request/response RPCs)
func loggingInterceptor(ctx context.Context, req interface{}, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (interface{}, error) {
    start := time.Now()
    resp, err := handler(ctx, req)
    log.Printf("method=%s duration=%v err=%v", info.FullMethod, time.Since(start), err)
    return resp, err
}

func authInterceptor(ctx context.Context, req interface{}, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (interface{}, error) {
    md, ok := metadata.FromIncomingContext(ctx)
    if !ok { return nil, status.Error(codes.Unauthenticated, "missing metadata") }
    token := md["authorization"]
    if !validateToken(token) { return nil, status.Error(codes.Unauthenticated, "invalid token") }
    return handler(ctx, req)
}

// Chain interceptors
grpcServer := grpc.NewServer(
    grpc.ChainUnaryInterceptor(loggingInterceptor, authInterceptor),
)
```

---

### 54. What are the gRPC error codes?

**Answer:**

| Code | Name | HTTP Equivalent | Use Case |
|------|------|----------------|----------|
| 0 | OK | 200 | Success |
| 1 | CANCELLED | 499 | Client cancelled |
| 3 | INVALID_ARGUMENT | 400 | Bad input |
| 4 | DEADLINE_EXCEEDED | 504 | Timeout |
| 5 | NOT_FOUND | 404 | Resource not found |
| 6 | ALREADY_EXISTS | 409 | Duplicate |
| 7 | PERMISSION_DENIED | 403 | Insufficient permission |
| 8 | RESOURCE_EXHAUSTED | 429 | Rate limit exceeded |
| 10 | ABORTED | 409 | Concurrent modification |
| 13 | INTERNAL | 500 | Server error |
| 14 | UNAVAILABLE | 503 | Service down |
| 16 | UNAUTHENTICATED | 401 | Missing credentials |

---

### 55. How do you implement gRPC server-side streaming?

**Answer:**

```protobuf
rpc ListOrders(ListOrdersRequest) returns (stream Order);
```

```go
func (s *OrderServer) ListOrders(req *pb.ListOrdersRequest, stream pb.OrderService_ListOrdersServer) error {
    orders, _ := s.repo.FindByCustomer(stream.Context(), req.CustomerId)
    for _, order := range orders {
        if err := stream.Send(&pb.Order{Id: order.ID, Status: order.Status}); err != nil {
            return err  // client disconnected
        }
    }
    return nil
}
```

---

## Configuration Management

### 56. How do you manage configuration in a Go service?

**Answer:**
Use **Viper** for flexible config loading from multiple sources:

```go
func LoadConfig() (*Config, error) {
    viper.SetConfigName("config")
    viper.SetConfigType("yaml")
    viper.AddConfigPath(".")
    viper.AddConfigPath("/etc/myapp")
    
    // Environment variable override: APP_DB_HOST → db.host
    viper.SetEnvPrefix("APP")
    viper.SetEnvKeyReplacer(strings.NewReplacer(".", "_"))
    viper.AutomaticEnv()
    
    // Defaults
    viper.SetDefault("server.port", 8080)
    viper.SetDefault("db.pool_size", 10)
    
    if err := viper.ReadInConfig(); err != nil { return nil, err }
    
    var cfg Config
    return &cfg, viper.Unmarshal(&cfg)
}
```

---

## Kafka in Go

### 57. How do you produce messages to Kafka in Go?

**Answer:**

```go
// Using confluent-kafka-go
producer, _ := kafka.NewProducer(&kafka.ConfigMap{
    "bootstrap.servers": "localhost:9092",
    "acks":              "all",
    "retries":           3,
})
defer producer.Close()

event := OrderEvent{OrderID: "123", Status: "PLACED"}
data, _ := json.Marshal(event)

producer.Produce(&kafka.Message{
    TopicPartition: kafka.TopicPartition{Topic: &topic, Partition: kafka.PartitionAny},
    Key:            []byte(event.OrderID), // consistent partition key
    Value:          data,
}, nil)

// Flush (ensure all messages sent before shutdown)
producer.Flush(15 * 1000)
```

---

### 58. How do you consume messages from Kafka in Go?

**Answer:**

```go
consumer, _ := kafka.NewConsumer(&kafka.ConfigMap{
    "bootstrap.servers": "localhost:9092",
    "group.id":          "order-processor",
    "auto.offset.reset": "earliest",
})

consumer.SubscribeTopics([]string{"orders"}, nil)
defer consumer.Close()

for {
    msg, err := consumer.ReadMessage(5 * time.Second)
    if err != nil {
        if err.(kafka.Error).Code() == kafka.ErrTimedOut { continue }
        log.Printf("consumer error: %v", err)
        continue
    }
    
    if err := processMessage(ctx, msg.Value); err != nil {
        log.Printf("processing error: %v (key=%s)", err, msg.Key)
        // do NOT commit offset — let it retry or go to DLQ
        continue
    }
    
    consumer.CommitMessage(msg) // manual commit after successful processing
}
```

---

## Kubernetes Deployment

### 59. What is a Deployment manifest for a Go service?

**Answer:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
        - name: user-service
          image: myregistry/user-service:v1.2.3
          ports:
            - containerPort: 8080
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: url
          resources:
            requests: { cpu: "100m", memory: "64Mi" }
            limits:   { cpu: "500m", memory: "256Mi" }
          readinessProbe:
            httpGet: { path: /health, port: 8080 }
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /health, port: 8080 }
            initialDelaySeconds: 15
            periodSeconds: 20
```

---

### 60. How do you implement health check endpoints?

**Answer:**

```go
type HealthResponse struct {
    Status string            `json:"status"`
    Checks map[string]string `json:"checks"`
}

func (h *HealthHandler) Health(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 3*time.Second)
    defer cancel()

    checks := map[string]string{}
    status := "healthy"

    // DB check
    if err := h.db.PingContext(ctx); err != nil {
        checks["database"] = "unhealthy: " + err.Error()
        status = "unhealthy"
    } else {
        checks["database"] = "healthy"
    }

    // Redis check
    if err := h.redis.Ping(ctx).Err(); err != nil {
        checks["redis"] = "unhealthy: " + err.Error()
        status = "degraded"
    } else {
        checks["redis"] = "healthy"
    }

    code := http.StatusOK
    if status == "unhealthy" { code = http.StatusServiceUnavailable }

    w.WriteHeader(code)
    json.NewEncoder(w).Encode(HealthResponse{Status: status, Checks: checks})
}
```

---

### 61. What is a Docker multi-stage build for Go?

**Answer:**

```dockerfile
# Stage 1: Build
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o server ./cmd/server

# Stage 2: Minimal runtime image
FROM scratch
# OR: FROM gcr.io/distroless/static (includes CA certs, timezone data)
COPY --from=builder /app/server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

Result: <10MB final image (scratch) vs >800MB with full Go base image. `-ldflags="-s -w"` strips debug symbols.

---

### 62. How do you implement CQRS in Go?

**Answer:**
CQRS (Command Query Responsibility Segregation) separates write (commands) from read (queries) paths:

```go
// Command side — write, returns no data
type CreateOrderCommand struct {
    CustomerID string
    Items      []OrderItem
}

type CommandHandler[T any] interface {
    Handle(ctx context.Context, cmd T) error
}

type CreateOrderHandler struct {
    repo     OrderRepository
    producer EventProducer
}

func (h *CreateOrderHandler) Handle(ctx context.Context, cmd CreateOrderCommand) error {
    order := NewOrder(cmd.CustomerID, cmd.Items)
    if err := h.repo.Save(ctx, order); err != nil { return err }
    return h.producer.Publish(ctx, OrderPlacedEvent{OrderID: order.ID})
}

// Query side — read, returns data (from separate read model / materialized view)
type GetOrderQuery struct{ OrderID string }

type OrderReadModel struct {
    OrderID    string
    CustomerID string
    Status     string
    TotalAmount float64
}

type OrderQueryService struct{ readDB *sql.DB }

func (s *OrderQueryService) GetOrder(ctx context.Context, q GetOrderQuery) (*OrderReadModel, error) {
    // Query from a read-optimized DB / view
    var model OrderReadModel
    err := s.readDB.QueryRowContext(ctx,
        "SELECT order_id, customer_id, status, total FROM order_views WHERE order_id = $1",
        q.OrderID,
    ).Scan(&model.OrderID, &model.CustomerID, &model.Status, &model.TotalAmount)
    return &model, err
}
```

---

### 63. What is Event Sourcing?

**Answer:**
Event Sourcing stores the **history of all events** that changed an entity, rather than the current state. Current state is derived by replaying events.

```go
// Events are the source of truth
type OrderEvent interface{ isOrderEvent() }
type OrderCreated struct{ CustomerID string; Items []Item; CreatedAt time.Time }
type OrderShipped struct{ TrackingNumber string; ShippedAt time.Time }
type OrderCancelled struct{ Reason string; CancelledAt time.Time }

// Current state derived by replaying events
type Order struct {
    ID       string
    Status   string
    Customer string
}

func Replay(events []OrderEvent) *Order {
    order := &Order{}
    for _, e := range events {
        switch e := e.(type) {
        case OrderCreated:
            order.Customer = e.CustomerID
            order.Status = "PENDING"
        case OrderShipped:
            order.Status = "SHIPPED"
        case OrderCancelled:
            order.Status = "CANCELLED"
        }
    }
    return order
}
```

**Benefits:** Full audit trail, temporal queries (what was the state at time T?), ability to replay events to rebuild read models.

---

## Service Patterns

### 64. How do you implement the Outbox pattern in Go?

**Answer:**
The Outbox pattern ensures events are published to Kafka even if the service crashes after DB write but before Kafka produce:

```go
// Write event to DB outbox table in SAME TRANSACTION as business data
func (s *OrderService) PlaceOrder(ctx context.Context, req PlaceOrderRequest) error {
    tx, _ := s.db.BeginTx(ctx, nil)
    defer tx.Rollback()

    order := NewOrder(req)
    _, err := tx.ExecContext(ctx, "INSERT INTO orders ...", order.ID, ...)
    if err != nil { return err }

    eventJSON, _ := json.Marshal(OrderPlacedEvent{OrderID: order.ID})
    _, err = tx.ExecContext(ctx, "INSERT INTO outbox (event_type, payload, status) VALUES ($1,$2,'PENDING')",
        "ORDER_PLACED", eventJSON)
    if err != nil { return err }

    return tx.Commit()
}

// Separate Outbox relay (polls and publishes)
func (r *OutboxRelay) Run(ctx context.Context) {
    ticker := time.NewTicker(1 * time.Second)
    for {
        select {
        case <-ticker.C:
            r.publishPending(ctx)
        case <-ctx.Done():
            return
        }
    }
}
```

---

### 65. How do you implement feature flags in Go?

**Answer:**

```go
type FeatureFlags struct {
    mu    sync.RWMutex
    flags map[string]bool
}

func (f *FeatureFlags) IsEnabled(feature string) bool {
    f.mu.RLock()
    defer f.mu.RUnlock()
    return f.flags[feature]
}

func (f *FeatureFlags) Refresh(ctx context.Context, configService ConfigService) {
    ticker := time.NewTicker(30 * time.Second)
    for {
        select {
        case <-ticker.C:
            flags, err := configService.GetFeatureFlags(ctx)
            if err == nil {
                f.mu.Lock()
                f.flags = flags
                f.mu.Unlock()
            }
        case <-ctx.Done():
            return
        }
    }
}

// Usage in handler
func (h *CheckoutHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    if h.flags.IsEnabled("new-checkout-flow") {
        h.newCheckout(w, r)
    } else {
        h.legacyCheckout(w, r)
    }
}
```

---

### 66. How do you build a concurrent batch processor in Go?

**Answer:**

```go
func BatchProcess(ctx context.Context, items []Item, batchSize int, workers int, process func([]Item) error) error {
    batches := make(chan []Item, workers*2)
    g, ctx := errgroup.WithContext(ctx)

    // Producer: split items into batches
    g.Go(func() error {
        defer close(batches)
        for i := 0; i < len(items); i += batchSize {
            end := i + batchSize
            if end > len(items) { end = len(items) }
            select {
            case batches <- items[i:end]:
            case <-ctx.Done():
                return ctx.Err()
            }
        }
        return nil
    })

    // Workers: process batches concurrently
    for i := 0; i < workers; i++ {
        g.Go(func() error {
            for batch := range batches {
                if err := process(batch); err != nil {
                    return err  // cancels all other workers via errgroup
                }
            }
            return nil
        })
    }

    return g.Wait()
}
```

---

### 67. How do you implement OpenTelemetry tracing in Go?

**Answer:**

```go
// Setup
tp, _ := tracesdk.NewTracerProvider(
    tracesdk.WithBatcher(otlptracehttp.NewExporter()),
    tracesdk.WithResource(resource.NewWithAttributes(
        semconv.SchemaURL,
        semconv.ServiceName("order-service"),
    )),
)
otel.SetTracerProvider(tp)

// Instrument handler
func (h *OrderHandler) GetOrder(w http.ResponseWriter, r *http.Request) {
    ctx, span := otel.Tracer("order-service").Start(r.Context(), "GetOrder")
    defer span.End()

    id := chi.URLParam(r, "id")
    span.SetAttributes(attribute.String("order.id", id))

    order, err := h.svc.GetOrder(ctx, id) // ctx propagates trace
    if err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, err.Error())
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    json.NewEncoder(w).Encode(order)
}
```

---

### 68. How do you implement Prometheus metrics in Go?

**Answer:**

```go
var (
    httpRequestsTotal = prometheus.NewCounterVec(
        prometheus.CounterOpts{Name: "http_requests_total", Help: "Total HTTP requests"},
        []string{"method", "path", "status"},
    )
    httpRequestDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request latency",
            Buckets: prometheus.DefBuckets,
        },
        []string{"method", "path"},
    )
)

func init() {
    prometheus.MustRegister(httpRequestsTotal, httpRequestDuration)
}

// Middleware
func MetricsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        rw := &responseWriter{ResponseWriter: w}
        next.ServeHTTP(rw, r)
        
        duration := time.Since(start).Seconds()
        status := strconv.Itoa(rw.statusCode)
        httpRequestsTotal.WithLabelValues(r.Method, r.URL.Path, status).Inc()
        httpRequestDuration.WithLabelValues(r.Method, r.URL.Path).Observe(duration)
    })
}

// Expose
http.Handle("/metrics", promhttp.Handler())
```

---

### 69. What is the Strangler Fig pattern?

**Answer:**
The Strangler Fig pattern migrates a monolith to microservices incrementally by:

1. Deploying new service alongside the monolith
2. **Routing** specific traffic to the new service (via API gateway rules, feature flags, or proxy)
3. Gradually expanding the new service's scope
4. Eventually decommissioning the corresponding monolith code

```
Client → API Gateway
              ├── /users/*     → New User Microservice
              ├── /payments/*  → New Payment Microservice
              └── /*           → Legacy Monolith (shrinking)
```

In Go: use `httputil.ReverseProxy` to forward traffic conditionally.

---

### 70. How do you implement connection pooling for Redis in Go?

**Answer:**

```go
import "github.com/redis/go-redis/v9"

rdb := redis.NewClient(&redis.Options{
    Addr:         "localhost:6379",
    Password:     os.Getenv("REDIS_PASSWORD"),
    DB:           0,
    PoolSize:     20,               // max concurrent connections
    MinIdleConns: 5,                // keep N idle
    PoolTimeout:  30 * time.Second, // wait time if pool exhausted
    DialTimeout:  5 * time.Second,
    ReadTimeout:  3 * time.Second,
    WriteTimeout: 3 * time.Second,
})

// For Redis Cluster (horizontal scaling)
rdb := redis.NewClusterClient(&redis.ClusterOptions{
    Addrs: []string{":7000", ":7001", ":7002"},
})
```

---

### 71. How do you implement blue-green deployment for a Go service?

**Answer:**
Blue-green runs two identical environments (Blue = current, Green = new):

```
Load Balancer
  ├── Blue  (v1.0) ← 100% traffic
  └── Green (v2.0) ← 0% traffic (deploy, test, warm up)

After validation:
  ├── Blue  (v1.0) ← 0% traffic (standby for rollback)
  └── Green (v2.0) ← 100% traffic
```

In Kubernetes, use weighted routing via Ingress or Service Mesh (Istio):

```yaml
# Gradually shift traffic
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
spec:
  http:
    - route:
        - destination: { host: user-svc-v1 }
          weight: 0
        - destination: { host: user-svc-v2 }
          weight: 100
```

---

### 72. How do you implement distributed tracing propagation across HTTP services?

**Answer:**
Use HTTP headers to propagate trace context (W3C `traceparent` header or `X-B3-TraceId`):

```go
// Outbound HTTP client with trace propagation
func NewTracedClient() *http.Client {
    return &http.Client{
        Transport: otelhttp.NewTransport(http.DefaultTransport),
    }
}

// Inbound HTTP server with trace extraction
router.Use(otelhttp.NewMiddleware("my-service"))

// The middleware automatically:
// 1. Extracts trace context from incoming request headers
// 2. Creates a span for each request
// 3. Injects the span into the request context
// All child calls using ctx will be part of the same trace
```

---

## Security

### 73. How do you implement JWT authentication middleware in Go?

**Answer:**

```go
func JWTMiddleware(secret []byte) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            authHeader := r.Header.Get("Authorization")
            if !strings.HasPrefix(authHeader, "Bearer ") {
                http.Error(w, "missing token", http.StatusUnauthorized)
                return
            }

            tokenStr := strings.TrimPrefix(authHeader, "Bearer ")
            token, err := jwt.Parse(tokenStr, func(t *jwt.Token) (interface{}, error) {
                if _, ok := t.Method.(*jwt.SigningMethodHMAC); !ok {
                    return nil, fmt.Errorf("unexpected signing method: %v", t.Header["alg"])
                }
                return secret, nil
            })
            if err != nil || !token.Valid {
                http.Error(w, "invalid token", http.StatusUnauthorized)
                return
            }

            claims := token.Claims.(jwt.MapClaims)
            ctx := context.WithValue(r.Context(), "user_id", claims["sub"])
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}
```

---

### 74. How do you prevent SQL injection in Go?

**Answer:**
Always use parameterized queries — never string interpolation:

```go
// SAFE — parameterized
rows, err := db.QueryContext(ctx,
    "SELECT id, name, email FROM users WHERE email = $1 AND active = $2",
    email, true,
)

// SAFE — named parameters with sqlx
var user User
err = db.GetContext(ctx, &user, "SELECT * FROM users WHERE id = :id", map[string]interface{}{"id": id})

// NEVER DO THIS
query := "SELECT * FROM users WHERE email = '" + email + "'" // SQL injection risk!
```

---

### 75. How do you hash passwords in Go?

**Answer:**
Use `bcrypt` — never store plain text or MD5/SHA1 passwords:

```go
import "golang.org/x/crypto/bcrypt"

// Hash on registration
func HashPassword(password string) (string, error) {
    bytes, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
    return string(bytes), err
}

// Verify on login
func CheckPassword(password, hash string) bool {
    err := bcrypt.CompareHashAndPassword([]byte(hash), []byte(password))
    return err == nil
}
```

`bcrypt` includes a random salt and is intentionally slow — prevents brute force attacks.

---
