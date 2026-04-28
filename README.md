# Interview Preparation

A structured collection of technical interview questions and answers organized by language, level, and topic. Every answer includes detailed explanations and working code examples.

---

## 📁 Repository Structure

```
interview-preparation/
├── golang/
│   ├── golang-begineer.md          (95+ questions)
│   ├── golang-intermediate.md      (95+ questions)
│   └── golang-backend-scenarios.md (75+ questions)
├── java/
│   ├── java-beginner.md            (95+ questions)
│   ├── java-intermediate.md        (95+ questions)
│   └── java-backend-scenarios.md   (95+ questions)
├── design-patterns/
│   ├── creational-patterns.md      (24 questions)
│   ├── structural-patterns.md      (22 questions)
│   └── behavioral-patterns.md      (27 questions)
├── aws/
│   ├── compute.md                  (20 questions)
│   ├── storage-and-databases.md    (22 questions)
│   └── networking-security-messaging.md (25 questions)
└── system-design/
    ├── url-shortener.md
    ├── rate-limiter.md
    ├── social-media-feed.md
    └── notification-system.md
```

---

## 🐹 Go (Golang)

| File | Level | Topics |
|------|-------|--------|
| [golang-begineer.md](./golang/golang-begineer.md) | Beginner | Syntax, types, slices, maps, structs, pointers, testing, modules, generics intro, version history |
| [golang-intermediate.md](./golang/golang-intermediate.md) | Intermediate | Interfaces, goroutines, channels, generics, reflection, JSON, advanced patterns |
| [golang-backend-scenarios.md](./golang/golang-backend-scenarios.md) | Scenarios | REST APIs, gRPC, Kafka, Kubernetes, CQRS, observability, security |

### Go Topics Covered

- Variables, constants, zero values, `iota`, named return values
- Arrays, slices (internals, traps, memory leaks), maps, blank identifier
- Pointers, escape analysis, `new()` vs `make()`, `any` keyword
- Structs, embedding, interfaces (implicit implementation), type assertions, type switches
- Error handling — wrapping (`%w`), `errors.Is`, `errors.As`, sentinel errors, custom types
- Goroutines, channels (buffered/unbuffered), `select`, done channel pattern
- Concurrency traps — deadlocks, goroutine leaks, race conditions, loop variable trap
- `sync.Mutex`, `sync.WaitGroup`, `sync.Map`, `sync.Once`, `sync.Pool`, atomic operations
- Context — timeouts, cancellation, request-scoped values, `Background` vs `TODO`
- GMP scheduler model, garbage collection, heap vs stack, preemption, GOMAXPROCS
- Go Modules — `go.mod`, `go.sum`, `replace`, `go.work` (workspaces)
- Testing — table-driven, benchmarks, `t.Parallel()`, mocks, `httptest`, fuzzing (1.18+)
- Generics — type parameters, constraints, `~T`, generic data structures (1.18+)
- `io.Reader`/`io.Writer`, `fmt` verbs, `strings`, `strconv`, `os`, `flag` packages
- `log/slog` (1.21+), `slices`/`maps` packages (1.21+), range over integers (1.22+)
- Loop variable fix (1.22+), iterators (1.23+), Go version history table
- REST API design, middleware, validation, versioning, `httputil.ReverseProxy`
- Worker pools, fan-in/fan-out, semaphore, pipeline, `errgroup` patterns
- gRPC — protobuf, server/client streaming, interceptors, error codes
- Database connection pooling, transactions, retries, Outbox pattern
- Kafka producer/consumer, at-least-once, manual commit
- Redis connection pooling, caching patterns, distributed locks
- Circuit breaker, service mesh, feature flags, blue-green deployment
- Structured logging (slog/zap), OpenTelemetry, Prometheus metrics
- JWT/OAuth2, SQL injection prevention, `bcrypt` password hashing
- CQRS, Event Sourcing, Strangler Fig, Saga pattern
- Kubernetes manifests, health probes, Docker multi-stage builds

---

## ☕ Java

| File | Level | Topics |
|------|-------|--------|
| [java-beginner.md](./java/java-beginner.md) | Beginner | OOP, types, collections, exceptions, String internals, JVM, version history (Java 8/11/17/21) |
| [java-intermediate.md](./java/java-intermediate.md) | Intermediate | Generics, concurrency, memory model, streams advanced, Testing, Spring internals |
| [java-backend-scenarios.md](./java/java-backend-scenarios.md) | Scenarios | Spring Boot, JPA, Kafka, reactive, security, observability, microservices patterns |

### Java LTS Versions At-a-Glance

| Feature | Java 8 | Java 11 | Java 17 | Java 21 |
|---------|:---:|:---:|:---:|:---:|
| Lambdas & Streams | ✅ | ✅ | ✅ | ✅ |
| `var` (local) | ❌ | ✅ | ✅ | ✅ |
| HTTP Client | ❌ | ✅ | ✅ | ✅ |
| Text Blocks | ❌ | ❌ | ✅ | ✅ |
| Records | ❌ | ❌ | ✅ | ✅ |
| Sealed Classes | ❌ | ❌ | ✅ | ✅ |
| Pattern matching `instanceof` | ❌ | ❌ | ✅ | ✅ |
| Switch expressions | ❌ | ❌ | ✅ | ✅ |
| Virtual Threads | ❌ | ❌ | ❌ | ✅ |
| Pattern matching for switch | ❌ | ❌ | ❌ | ✅ |
| Sequenced Collections | ❌ | ❌ | ❌ | ✅ |

### Java Topics Covered

- JDK, JRE, JVM — structure and differences, class loading, JIT compilation
- Primitives, autoboxing/unboxing pitfalls (Integer cache), type conversion
- OOP — encapsulation, inheritance, polymorphism, abstraction, covariant return
- Abstract classes vs interfaces, `final`, `static`, `this`, `super`, method hiding vs overriding
- `String` immutability, String pool, `StringBuilder` vs `StringBuffer`, `StringJoiner`, `String.format`
- New String methods (Java 11), Text Blocks (17), `String.chars()`, `formatted()`
- Collections — `ArrayList`, `LinkedList`, `HashMap`, `HashSet`, `TreeMap`, `ArrayDeque`, `PriorityQueue`
- `CopyOnWriteArrayList`, `ConcurrentHashMap`, `Collections.unmodifiableList()` vs `List.of()`
- `Comparable` vs `Comparator`, `equals`/`hashCode` contract, defensive copying
- Exception hierarchy — checked vs unchecked, `multi-catch`, chained exceptions, `try-with-resources`
- Java 8 — lambdas, streams (`map`, `flatMap`, `filter`, `reduce`, `collect`), `Optional`, method references
- `Function.compose()` vs `andThen()`, `Stream.iterate()`, `takeWhile()`, `dropWhile()`, `peek()`
- `Collectors.groupingBy()`, `teeing()` (Java 12), `toUnmodifiableList()`, custom `Collector`
- Java 9–21 — `var`, records, sealed classes, text blocks, pattern matching, switch expressions
- Virtual Threads (Java 21), Sequenced Collections (Java 21), `Optional.or()` (Java 9)
- Generics — type erasure, wildcards (PECS), bounded types, `TypeToken`, generic type limitations
- Concurrency — `ExecutorService`, `ScheduledExecutorService`, `Future`, `CompletableFuture`, `ForkJoinPool`
- `StampedLock`, `Phaser`, `Semaphore`, `TransferQueue`, `CyclicBarrier`, `CountDownLatch`
- Java Memory Model — happens-before, false sharing, `volatile`, `synchronized` semantics
- JVM internals — heap, stack, Metaspace, GC (G1, ZGC), JIT, `invokedynamic`, JFR, GraalVM
- Design principles — SOLID, DRY, KISS, YAGNI, Law of Demeter
- Testing — JUnit 5 (`@ParameterizedTest`, `@ExtendWith`), Mockito, `@WebMvcTest`, `@DataJpaTest`, Testcontainers
- Spring Boot — auto-configuration, Actuator, health checks, `@Async`, `@Scope`, AOP
- Spring Data JPA — N+1, transactions, `@Lock`, `@EntityGraph`, `@BatchSize`, `Specification`, `@Modifying`
- Spring Security — JWT, OAuth2, RBAC, CSRF, method-level security
- Reactive Spring WebFlux — `Mono`/`Flux`, backpressure, `R2DBC`
- Kafka in Spring — consumer groups, rebalancing, exactly-once semantics, `@KafkaListener`
- Spring Cache — Redis, `@Cacheable`, `@CacheEvict`, cache stampede prevention
- Observability — Micrometer, Prometheus, distributed tracing (OTel), Micrometer Observation API
- Microservices — Saga, CQRS, Outbox, API Gateway, Eureka, Spring Cloud Config
- Performance — HikariCP tuning, GC flags, JFR profiling, batch processing, virtual threads

---

## 🎨 Design Patterns

| File | Patterns Covered |
|------|-----------------|
| [creational-patterns.md](./design-patterns/creational-patterns.md) | Singleton, Factory Method, Abstract Factory, Builder, Prototype, Object Pool |
| [structural-patterns.md](./design-patterns/structural-patterns.md) | Adapter, Decorator, Facade, Proxy, Composite, Flyweight, Bridge |
| [behavioral-patterns.md](./design-patterns/behavioral-patterns.md) | Strategy, Observer, Command, Chain of Responsibility, Template Method, State, Mediator, Iterator, Memento, Visitor |

All patterns include:
- **What and why** — intent and use cases
- **Go implementation** — idiomatic Go code
- **Java implementation** — modern Java (17/21) code
- **Real-world examples** — where it's used in frameworks
- **Trade-offs** — when NOT to use it

---

## ☁️ AWS

| File | Services Covered |
|------|----------------|
| [compute.md](./aws/compute.md) | EC2, Auto Scaling, ALB/NLB, Lambda, ECS, EKS, Fargate, placement groups, IMDS |
| [storage-and-databases.md](./aws/storage-and-databases.md) | S3, EBS, EFS, RDS, Aurora, DynamoDB, ElastiCache (Redis/Memcached), Redshift |
| [networking-security-messaging.md](./aws/networking-security-messaging.md) | VPC, Security Groups, NACLs, NAT Gateway, Transit Gateway, IAM, KMS, Secrets Manager, SQS, SNS, EventBridge, Kinesis, CloudWatch, CloudTrail, X-Ray, Route53, WAF |

---

## 🏗️ System Design

| File | Scenario |
|------|----------|
| [url-shortener.md](./system-design/url-shortener.md) | URL shortener with capacity estimation, Base62 encoding, Redis cache, click analytics |
| [rate-limiter.md](./system-design/rate-limiter.md) | All 5 algorithms (Token Bucket, Sliding Window, etc.), Redis Lua scripts, distributed considerations |
| [social-media-feed.md](./system-design/social-media-feed.md) | Hybrid fan-out (push/pull), Redis sorted sets, Cassandra graph, feed ranking, pagination |
| [notification-system.md](./system-design/notification-system.md) | Multi-channel (push/email/SMS/in-app), priority queues, retry/DLQ, idempotency, delivery tracking |

Each system design document includes:
- **Functional & non-functional requirements**
- **Capacity estimation** (traffic, storage, bandwidth)
- **Architecture diagram** (ASCII)
- **API design** with request/response examples
- **Data models** (SQL schema)
- **Detailed component design** with code
- **Key trade-offs** table
- **Interview follow-up questions**

---

## 💡 How to Use This Repository

1. **Start with Beginner** for your language — verify fundamentals are solid
2. **Work through Intermediate** — focus on code traps and concurrency
3. **Study Backend Scenarios** before system design or practical interview rounds
4. **Study Design Patterns** — understand *intent*, not just code
5. **Review AWS** — essential for any backend/cloud role
6. **Practice System Design** — trace through each design aloud as if in an interview
7. **Cross-reference Go ↔ Java** — comparing approaches accelerates learning

---

## ✅ Interview Preparation Checklist

- [ ] Can you explain every Go/Java concept without looking it up?
- [ ] Can you write goroutines/CompletableFuture code without syntax errors?
- [ ] Can you identify the N+1 problem and fix it immediately?
- [ ] Can you design a URL shortener from scratch in 45 minutes?
- [ ] Do you know 3 rate limiting algorithms and when to use each?
- [ ] Can you explain the difference between Kafka and SQS, and when to use each?
- [ ] Do you know the Java LTS feature table (8 → 11 → 17 → 21)?
- [ ] Can you implement Singleton in Go using `sync.Once`?
- [ ] Can you describe the Strategy vs Command vs Template Method difference?
- [ ] Do you know what IAM roles vs users are, and which to use for EC2?
