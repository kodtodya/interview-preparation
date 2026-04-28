# Java Interview Questions — Backend Scenarios

---

## API Design with Spring Boot

### 1. How would you design a REST API in Spring Boot?

**Answer:**
Use the layered architecture: **Controller → Service → Repository**.

```java
// Controller
@RestController
@RequestMapping("/api/v1/users")
public class UserController {
    private final UserService userService;

    @GetMapping("/{id}")
    public ResponseEntity<UserDto> getUser(@PathVariable Long id) {
        return ResponseEntity.ok(userService.findById(id));
    }

    @PostMapping
    public ResponseEntity<UserDto> createUser(@Valid @RequestBody CreateUserRequest req) {
        UserDto created = userService.create(req);
        URI location = URI.create("/api/v1/users/" + created.getId());
        return ResponseEntity.created(location).body(created);
    }
}
```

Key practices:
- Use `@Valid` for input validation
- Return `ResponseEntity` for full HTTP control
- Use DTOs — never expose JPA entities directly in responses

---

### 2. How do you structure a Spring Boot microservice?

**Answer:**

```
src/main/java/com/company/service/
  ├── controller/       HTTP handlers
  ├── service/          business logic
  ├── repository/       DB access (Spring Data JPA)
  ├── domain/           JPA entities
  ├── dto/              request/response objects
  ├── mapper/           entity ↔ DTO conversion
  ├── exception/        custom exceptions + global handler
  ├── config/           Spring beans configuration
  └── client/           external service HTTP clients
```

---

### 3. How do you implement middleware (filters/interceptors) in Spring?

**Answer:**

**Filter** — low-level Servlet filter, runs before/after the DispatcherServlet:

```java
@Component
public class RequestLoggingFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        long start = System.currentTimeMillis();
        chain.doFilter(req, res);
        log.info("{} {} → {} ({}ms)", req.getMethod(), req.getRequestURI(),
                res.getStatus(), System.currentTimeMillis() - start);
    }
}
```

**HandlerInterceptor** — Spring MVC level, has access to handler method info.

---

### 4. How do you handle request validation in Spring Boot?

**Answer:**
Use Bean Validation (`jakarta.validation`) with `@Valid` on controller parameters:

```java
public class CreateOrderRequest {
    @NotBlank(message = "Product ID is required")
    private String productId;

    @Min(value = 1, message = "Quantity must be at least 1")
    private int quantity;

    @DecimalMin("0.01")
    private BigDecimal price;
}
```

Handle validation errors globally:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        List<String> errors = ex.getBindingResult().getFieldErrors()
            .stream().map(e -> e.getField() + ": " + e.getDefaultMessage())
            .collect(Collectors.toList());
        return ResponseEntity.badRequest().body(new ErrorResponse(errors));
    }
}
```

---

### 5. How do you version APIs in Spring Boot?

**Answer:**
Most common approaches:

**URL path versioning** (recommended — simple, cacheable):
```java
@RequestMapping("/api/v1/orders")
@RequestMapping("/api/v2/orders")
```

**Header versioning:**
```java
@GetMapping(headers = "API-Version=2")
```

**Parameter versioning:**
```java
@GetMapping(params = "version=2")
```

URL versioning is the most straightforward and RESTful.

---

### 6. How do you implement pagination in Spring Boot?

**Answer:**
Spring Data JPA provides built-in pagination via `Pageable`:

```java
// Repository
Page<Order> findByCustomerId(Long customerId, Pageable pageable);

// Service
Pageable pageable = PageRequest.of(page, size, Sort.by("createdAt").descending());
Page<Order> orders = orderRepo.findByCustomerId(customerId, pageable);

// Response includes: content, totalElements, totalPages, number, size
return new PagedResponse<>(orders.getContent(), orders.getTotalElements(), orders.getTotalPages());
```

Client usage: `GET /api/v1/orders?page=0&size=20&sort=createdAt,desc`

---

### 7. How do you implement graceful shutdown in Spring Boot?

**Answer:**
Spring Boot 2.3+ supports graceful shutdown out of the box:

```yaml
# application.yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

In-flight requests are given 30 seconds to complete before the process exits. For custom cleanup:

```java
@PreDestroy
public void onShutdown() {
    log.info("Shutting down — draining connections...");
    executor.shutdown();
    executor.awaitTermination(20, TimeUnit.SECONDS);
}
```

---

### 8. How do you implement request timeouts?

**Answer:**
Configure at multiple levels:

```java
// RestTemplate (outbound HTTP calls)
restTemplate.setRequestFactory(new HttpComponentsClientHttpRequestFactory());
((HttpComponentsClientHttpRequestFactory) restTemplate.getRequestFactory())
    .setConnectTimeout(2000)
    .setReadTimeout(5000);

// WebClient (reactive)
webClient.get().uri("/external/api")
    .retrieve()
    .bodyToMono(String.class)
    .timeout(Duration.ofSeconds(5));

// Servlet (inbound)
// server.tomcat.connection-timeout=5000 in application.yaml
```

---

### 9. How do you implement idempotent APIs?

**Answer:**
Use an idempotency key stored in Redis/DB:

```java
@PostMapping("/payments")
public ResponseEntity<PaymentResponse> pay(
        @RequestHeader("Idempotency-Key") String idempotencyKey,
        @Valid @RequestBody PaymentRequest req) {

    // Check cache first
    PaymentResponse cached = idempotencyStore.get(idempotencyKey);
    if (cached != null) return ResponseEntity.ok(cached);

    PaymentResponse result = paymentService.process(req);
    idempotencyStore.save(idempotencyKey, result, Duration.ofHours(24));
    return ResponseEntity.ok(result);
}
```

---

### 10. How do you handle global exception handling in Spring Boot?

**Answer:**

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse("NOT_FOUND", ex.getMessage()));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneral(Exception ex) {
        log.error("Unhandled exception", ex);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred"));
    }
}
```

---

## Concurrency in Backend

### 11. How do you design a worker pool in Java?

**Answer:**
Use `ExecutorService` with a fixed thread pool and a bounded work queue:

```java
BlockingQueue<Runnable> queue = new LinkedBlockingQueue<>(1000);
ExecutorService pool = new ThreadPoolExecutor(
    4, 8,                          // core and max threads
    60L, TimeUnit.SECONDS,         // idle timeout
    queue,                         // work queue
    new ThreadPoolExecutor.CallerRunsPolicy() // backpressure: caller executes on queue full
);

for (Order order : orders) {
    pool.submit(() -> processOrder(order));
}

pool.shutdown();
pool.awaitTermination(60, TimeUnit.SECONDS);
```

---

### 12. How do you handle parallel API calls?

**Answer:**
Use `CompletableFuture.allOf()` for fan-out:

```java
CompletableFuture<UserProfile> profileFuture = CompletableFuture.supplyAsync(() -> userService.getProfile(id));
CompletableFuture<List<Order>> ordersFuture  = CompletableFuture.supplyAsync(() -> orderService.getOrders(id));
CompletableFuture<List<Review>> reviewsFuture = CompletableFuture.supplyAsync(() -> reviewService.getReviews(id));

CompletableFuture.allOf(profileFuture, ordersFuture, reviewsFuture).join();

UserDashboard dashboard = new UserDashboard(
    profileFuture.get(),
    ordersFuture.get(),
    reviewsFuture.get()
);
```

---

### 13. How do you avoid thread safety issues in Spring beans?

**Answer:**
Spring beans are **singleton** by default — shared across threads. Best practices:

- Keep beans **stateless** — no instance variables that change per request
- Store request state in local variables or pass via method parameters
- Use `ThreadLocal` for request-scoped data (e.g., current user context)
- Use `@Scope("request")` or `@Scope("prototype")` for stateful beans

```java
@Service
public class OrderService {
    // Safe: no mutable state
    private final OrderRepository repo;

    public List<Order> findByUser(Long userId) {
        return repo.findByUserId(userId); // local variable
    }
}
```

---

### 14. How do you limit concurrent access to a resource?

**Answer:**
Use a `Semaphore` to cap concurrency:

```java
Semaphore semaphore = new Semaphore(10); // max 10 concurrent operations

public String callExternalApi(String request) throws InterruptedException {
    semaphore.acquire();
    try {
        return externalClient.call(request);
    } finally {
        semaphore.release();
    }
}
```

---

### 15. How do you implement rate limiting in Java?

**Answer:**

**Single instance** — use Guava's `RateLimiter`:

```java
RateLimiter limiter = RateLimiter.create(10.0); // 10 permits per second

@GetMapping("/search")
public ResponseEntity<List<Result>> search(@RequestParam String q) {
    if (!limiter.tryAcquire()) {
        return ResponseEntity.status(HttpStatus.TOO_MANY_REQUESTS).build();
    }
    return ResponseEntity.ok(searchService.search(q));
}
```

**Distributed** — use Redis with a sliding window counter or token bucket (e.g., Bucket4j + Redis).

---

## Database & JPA

### 16. How do you manage DB connections in Spring Boot?

**Answer:**
Spring Boot auto-configures **HikariCP** (the fastest JDBC connection pool):

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb
    username: user
    password: secret
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
```

---

### 17. How do you handle transactions in Spring?

**Answer:**
Use `@Transactional` — Spring wraps the method in a DB transaction:

```java
@Service
public class OrderService {
    @Transactional
    public Order placeOrder(OrderRequest req) {
        Order order = orderRepo.save(new Order(req));
        inventoryService.decreaseStock(req.getProductId(), req.getQty()); // same tx
        paymentService.charge(req.getCustomerId(), req.getAmount());      // same tx
        return order;
    }
}
```

If any step throws a `RuntimeException`, the entire transaction rolls back. For checked exceptions, add `rollbackFor`:

```java
@Transactional(rollbackFor = Exception.class)
```

---

### 18. What is the N+1 problem and how do you solve it?

**Answer:**
The N+1 problem occurs when fetching N parent records causes N additional queries for their related records.

```java
// N+1 anti-pattern
List<Author> authors = authorRepo.findAll(); // 1 query
for (Author a : authors) {
    System.out.println(a.getBooks().size()); // 1 query per author = N queries
}
```

**Solutions:**

1. **Fetch join (JPQL):**
```java
@Query("SELECT a FROM Author a JOIN FETCH a.books")
List<Author> findAllWithBooks();
```

2. **Entity Graph:**
```java
@EntityGraph(attributePaths = "books")
List<Author> findAll();
```

3. **Batch fetching:**
```java
@OneToMany
@BatchSize(size = 25)
private List<Book> books;
```

---

### 19. How do you handle optimistic locking in JPA?

**Answer:**
Add a `@Version` field to the entity. JPA checks the version on update and throws `OptimisticLockException` if another transaction has already modified the record.

```java
@Entity
public class Product {
    @Id Long id;
    String name;
    BigDecimal price;

    @Version
    Long version; // auto-managed by JPA
}
```

Catch `OptimisticLockException` at the service or controller level and return `409 Conflict`.

---

### 20. How do you implement soft delete in JPA?

**Answer:**

```java
@Entity
@SQLDelete(sql = "UPDATE orders SET deleted_at = NOW() WHERE id = ?")
@Where(clause = "deleted_at IS NULL")
public class Order {
    @Id Long id;
    // ...
    LocalDateTime deletedAt;
}

// delete (soft)
orderRepo.deleteById(id); // sets deleted_at, does not DELETE row

// all queries automatically filter WHERE deleted_at IS NULL
orderRepo.findAll();
```

---

### 21. How do you avoid lazy loading exceptions (`LazyInitializationException`)?

**Answer:**
`LazyInitializationException` occurs when accessing a lazy-loaded association outside a Hibernate session.

Solutions:

1. Use `JOIN FETCH` or `@EntityGraph` to load associations eagerly in the query
2. Keep the Hibernate session open with `spring.jpa.open-in-view=true` (convenient but couples HTTP layer to persistence — not recommended for production)
3. Map to DTOs in the service layer (within transaction) and avoid passing entities to controllers

---

### 22. How do you implement caching in Spring Boot?

**Answer:**
Use Spring Cache abstraction with Redis:

```java
// Enable caching
@SpringBootApplication
@EnableCaching
public class App {}

// Cache method results
@Service
public class ProductService {
    @Cacheable(value = "products", key = "#id")
    public Product findById(Long id) {
        return productRepo.findById(id).orElseThrow();
    }

    @CacheEvict(value = "products", key = "#product.id")
    public Product update(Product product) {
        return productRepo.save(product);
    }
}
```

```yaml
spring:
  cache:
    type: redis
  data:
    redis:
      host: localhost
      port: 6379
```

---

### 23. How do you handle DB migrations?

**Answer:**
Use **Flyway** (or Liquibase). Flyway applies versioned SQL scripts automatically on startup:

```
src/main/resources/db/migration/
  V1__create_users_table.sql
  V2__add_email_index.sql
  V3__create_orders_table.sql
```

```sql
-- V1__create_users_table.sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);
```

Flyway tracks applied migrations in `flyway_schema_history`.

---

### 24. How do you implement retry logic in Spring?

**Answer:**
Use Spring Retry:

```java
@EnableRetry
@SpringBootApplication
public class App {}

@Service
public class ExternalService {
    @Retryable(
        retryFor = {ResourceAccessException.class},
        maxAttempts = 3,
        backoff = @Backoff(delay = 1000, multiplier = 2.0)
    )
    public String callApi() {
        return restTemplate.getForObject(url, String.class);
    }

    @Recover
    public String recover(ResourceAccessException ex) {
        return "fallback response";
    }
}
```

---

### 25. How do you ensure data consistency across microservices?

**Answer:**

- **Saga pattern** (preferred): chain of local transactions; on failure, run compensating transactions
  - *Choreography*: services emit events; others react
  - *Orchestration*: a central saga orchestrator directs the flow
- **Outbox pattern**: write the event to a DB table in the same transaction as the data change; a relay publishes it to the message broker
- **Idempotent consumers**: make event processing safe to retry

Avoid distributed transactions (2PC) — they are slow, fragile, and couple services tightly.

---

## Distributed Systems

### 26. How do you implement a circuit breaker in Java?

**Answer:**
Use **Resilience4j** (Spring Cloud Circuit Breaker):

```java
@CircuitBreaker(name = "orderService", fallbackMethod = "fallback")
@TimeLimiter(name = "orderService")
@Retry(name = "orderService")
public CompletableFuture<OrderDto> getOrder(Long id) {
    return CompletableFuture.supplyAsync(() -> orderClient.getOrder(id));
}

public CompletableFuture<OrderDto> fallback(Long id, Throwable ex) {
    log.warn("Circuit breaker activated for order {}: {}", id, ex.getMessage());
    return CompletableFuture.completedFuture(OrderDto.empty());
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      orderService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
```

---

### 27. How do you implement event-driven communication between microservices?

**Answer:**
Use **Apache Kafka** with Spring Kafka:

```java
// Producer
@Service
public class OrderProducer {
    @Autowired KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public void publishOrder(Order order) {
        OrderEvent event = new OrderEvent(order.getId(), "ORDER_PLACED", order.getCustomerId());
        kafkaTemplate.send("orders", order.getId().toString(), event);
    }
}

// Consumer
@Service
public class InventoryConsumer {
    @KafkaListener(topics = "orders", groupId = "inventory-service")
    public void handleOrder(OrderEvent event) {
        inventoryService.reserveStock(event.getOrderId());
    }
}
```

---

### 28. How do you handle duplicate messages in Kafka?

**Answer:**
Make consumers **idempotent**:

```java
@KafkaListener(topics = "orders")
@Transactional
public void process(OrderEvent event) {
    // Check if already processed
    if (processedEventRepo.existsById(event.getEventId())) {
        log.info("Duplicate event {}, skipping", event.getEventId());
        return;
    }
    orderService.processOrder(event);
    processedEventRepo.save(new ProcessedEvent(event.getEventId()));
}
```

---

### 29. How do you implement distributed locks in Java?

**Answer:**
Use **Redisson** (Redis-based distributed lock):

```java
RLock lock = redissonClient.getLock("order:lock:" + orderId);

try {
    if (lock.tryLock(5, 30, TimeUnit.SECONDS)) {
        try {
            processOrder(orderId);
        } finally {
            lock.unlock();
        }
    } else {
        throw new ConflictException("Order is being processed");
    }
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

---

### 30. How do you implement service discovery?

**Answer:**
Use **Spring Cloud Netflix Eureka** or **Consul**:

```java
// Service registration
@SpringBootApplication
@EnableEurekaClient
public class OrderServiceApp {}

// Client-side load balancing with @LoadBalanced
@Bean
@LoadBalanced
public RestTemplate restTemplate() { return new RestTemplate(); }

// Service call by logical name (resolved via Eureka)
String url = "http://inventory-service/api/v1/inventory/" + productId;
restTemplate.getForObject(url, InventoryDto.class);
```

---

## Observability & Debugging

### 31. How do you implement structured logging in Spring Boot?

**Answer:**
Use **SLF4J** with **Logback** and output JSON for log aggregation:

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.slf4j.MDC;

@Service
public class OrderService {
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    public Order place(OrderRequest req) {
        MDC.put("orderId", UUID.randomUUID().toString());
        MDC.put("customerId", req.getCustomerId().toString());
        try {
            log.info("Placing order for customer {}", req.getCustomerId());
            // ...
        } finally {
            MDC.clear();
        }
    }
}
```

Logback JSON layout via `logstash-logback-encoder` outputs structured JSON to stdout.

---

### 32. How do you implement distributed tracing?

**Answer:**
Use **Micrometer Tracing** with **OpenTelemetry** (Spring Boot 3+):

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
  otlp:
    tracing:
      endpoint: http://tempo:4318/v1/traces
```

Each request automatically gets a `traceId` and `spanId` injected into logs and propagated to downstream services via HTTP headers (`traceparent`). Visualize in **Grafana Tempo** or **Jaeger**.

---

### 33. How do you expose and monitor metrics in Spring Boot?

**Answer:**
Use **Spring Boot Actuator** + **Micrometer** + **Prometheus**:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  metrics:
    export:
      prometheus:
        enabled: true
```

Custom metrics:

```java
@Service
public class OrderService {
    private final Counter orderCounter;
    private final Timer orderTimer;

    public OrderService(MeterRegistry registry) {
        this.orderCounter = Counter.builder("orders.placed").register(registry);
        this.orderTimer   = Timer.builder("orders.processing.time").register(registry);
    }

    public Order place(OrderRequest req) {
        return orderTimer.record(() -> {
            Order order = processOrder(req);
            orderCounter.increment();
            return order;
        });
    }
}
```

---

### 34. How do you profile a Java application?

**Answer:**

- **JVM flags**: `-Xss`, `-Xmx`, `-XX:+HeapDumpOnOutOfMemoryError`
- **JFR (Java Flight Recorder)**: low-overhead continuous profiling — `jcmd <pid> JFR.start`
- **Async Profiler**: CPU and allocation profiling without safepoint bias
- **VisualVM / JConsole**: GUI-based heap and thread monitoring
- **Spring Boot Actuator** `/actuator/metrics` — application-level counters and gauges

---

### 35. How do you detect and fix memory leaks in Java?

**Answer:**

1. **Take a heap dump**: `-XX:+HeapDumpOnOutOfMemoryError` or `jmap -dump:format=b,file=heap.hprof <pid>`
2. **Analyze with Eclipse MAT** or **VisualVM** — find dominator objects and GC roots
3. Common causes:
   - Static collections accumulating entries
   - `ThreadLocal` not cleared after use
   - Listeners/callbacks not unregistered
   - Unclosed streams or connections
   - Long-lived caches with no eviction policy

---

## Security

### 36. How do you implement JWT authentication in Spring Boot?

**Answer:**
Use **Spring Security** with a custom JWT filter:

```java
@Component
public class JwtAuthFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String header = req.getHeader("Authorization");
        if (header == null || !header.startsWith("Bearer ")) {
            chain.doFilter(req, res);
            return;
        }
        String token = header.substring(7);
        if (jwtService.isValid(token)) {
            UsernamePasswordAuthenticationToken auth = new UsernamePasswordAuthenticationToken(
                jwtService.extractUsername(token), null, jwtService.extractAuthorities(token));
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        chain.doFilter(req, res);
    }
}
```

---

### 37. How do you prevent SQL injection in Java?

**Answer:**
Always use **parameterized queries** — never string concatenation:

```java
// SAFE: parameterized
String sql = "SELECT * FROM users WHERE email = ?";
PreparedStatement ps = conn.prepareStatement(sql);
ps.setString(1, email);

// SAFE: Spring Data JPA
userRepo.findByEmail(email); // parameterized internally

// SAFE: JPQL
@Query("SELECT u FROM User u WHERE u.email = :email")
User findByEmail(@Param("email") String email);

// UNSAFE: never do this
String sql = "SELECT * FROM users WHERE email = '" + email + "'";
```

---

### 38. How do you implement role-based access control (RBAC)?

**Answer:**

```java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .requestMatchers(HttpMethod.DELETE).hasAnyRole("ADMIN", "MANAGER")
                .requestMatchers("/api/v1/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .build();
    }
}

// Method-level security
@PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.id")
public UserDto getUser(Long userId) { /* ... */ }
```

---

### 39. How do you handle secrets management?

**Answer:**

- **Never hardcode** secrets in source code or `application.properties`
- Use **environment variables** injected at runtime
- Use a secrets manager: **HashiCorp Vault**, **AWS Secrets Manager**, **GCP Secret Manager**
- Spring Cloud Vault integrates directly with Spring Boot:

```yaml
spring:
  cloud:
    vault:
      host: vault.company.com
      token: ${VAULT_TOKEN}
      kv:
        enabled: true
        backend: secret
        application-name: order-service
```

---

### 40. How do you prevent CSRF attacks in Spring Security?

**Answer:**

- For **browser-based apps** (HTML forms): Spring Security includes CSRF protection by default — use `_csrf` token in forms
- For **stateless REST APIs** with JWT: **disable CSRF** (no server-side session means CSRF doesn't apply)

```java
http.csrf(csrf -> csrf.disable()) // for stateless JWT-authenticated APIs
```

For browser apps with session cookies, always keep CSRF protection enabled.

---

## System Design

### 41. How do you design a high-throughput order processing system?

**Answer:**

```
Client → API Gateway → Order Service → Kafka
                                         ↓
                              ┌──────────┴──────────┐
                        Inventory Svc          Payment Svc
                              └──────────┬──────────┘
                                   Notification Svc
```

Key decisions:
- **Async** order placement via Kafka — fast response to client
- **Saga pattern** for consistency (inventory reserve → payment charge → confirm order)
- **Outbox pattern** ensures no event loss even if Kafka is down
- **Idempotent consumers** for safe retries

---

### 42. How do you scale a Spring Boot application?

**Answer:**

- Make the service **stateless** — no in-memory session state (use Redis for sessions)
- Package as a Docker container, deploy on Kubernetes
- Use **HPA** (Horizontal Pod Autoscaler) to scale based on CPU/queue depth metrics
- Use **connection pooling** to not exhaust DB connections under scale
- Cache aggressively with Redis to reduce DB load
- Profile before scaling — scaling a slow service just multiplies problems

---

### 43. How do you implement a health check in Spring Boot?

**Answer:**
Spring Boot Actuator's `/actuator/health` endpoint provides built-in health checks:

```java
@Component
public class ExternalApiHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        try {
            ResponseEntity<String> resp = restTemplate.getForEntity(externalUrl + "/health", String.class);
            return resp.getStatusCode().is2xxSuccessful()
                ? Health.up().withDetail("url", externalUrl).build()
                : Health.down().withDetail("status", resp.getStatusCode()).build();
        } catch (Exception ex) {
            return Health.down(ex).build();
        }
    }
}
```

Spring Boot auto-checks: disk space, DB connectivity, Redis, Kafka — all aggregated at `/actuator/health`.

---

### 44. How do you implement feature flags?

**Answer:**

Simple approach — environment variables or DB:

```java
@Service
public class FeatureFlagService {
    @Value("${feature.new-checkout:false}")
    private boolean newCheckoutEnabled;

    public boolean isEnabled(String feature) {
        return switch (feature) {
            case "new-checkout" -> newCheckoutEnabled;
            default -> false;
        };
    }
}
```

Production approach: use **LaunchDarkly**, **Unleash**, or **Flagsmith** for runtime toggling without redeployment.

---

### 45. How do you implement a background job scheduler?

**Answer:**
Use Spring's `@Scheduled` for simple cron jobs:

```java
@Component
public class ReportScheduler {
    @Scheduled(cron = "0 0 2 * * ?") // 2 AM daily
    public void generateDailyReport() {
        reportService.generate();
    }

    @Scheduled(fixedDelay = 30_000) // every 30 seconds, after previous finishes
    public void syncInventory() {
        inventorySync.run();
    }
}
```

For distributed scheduling (avoid multiple instances running the same job), use **ShedLock** or **Quartz** with a DB-backed lock.

---

## Performance Optimization

### 46. How do you optimize a slow Spring Boot API?

**Answer:**
Approach in steps:

1. **Profile first** — use JFR or Async Profiler to find the real bottleneck
2. **Check DB queries** — enable SQL logging, look for N+1, missing indexes, full table scans
3. **Add caching** — Redis for hot data; `@Cacheable` on read-heavy methods
4. **Reduce serialization overhead** — use projections/DTOs instead of fetching full entities
5. **Make independent calls parallel** — `CompletableFuture.allOf()`
6. **Connection pool tuning** — increase HikariCP `maximum-pool-size`
7. **HTTP client optimization** — reuse `RestTemplate` / `WebClient`; enable Keep-Alive

---

### 47. What is the difference between `@Transactional(readOnly = true)` and without it?

**Answer:**

`readOnly = true` hints to the JPA provider:
- **Hibernate skips dirty checking** (no need to track entity changes for flushing)
- Database may use read-optimized paths (e.g., skip row locks)
- **Performance gains** on read-heavy endpoints

```java
@Transactional(readOnly = true)
public List<ProductDto> getProductsByCateogry(String category) {
    return productRepo.findByCategory(category)
        .stream().map(mapper::toDto).collect(Collectors.toList());
}
```

---

### 48. How do you reduce object creation and GC pressure?

**Answer:**

- Use **`StringBuilder`** for string concatenation in loops
- Use **`sync.Pool`** equivalent — `ThreadLocal` for reusable objects (parsers, formatters)
- Prefer **primitive arrays** over boxed collections for bulk data
- Use **pagination** to avoid loading entire result sets into memory
- Avoid creating new `ObjectMapper` / `RestTemplate` per request — inject as singleton beans
- Use **Caffeine** over `HashMap` for in-memory caches (supports eviction + stats)

---

### 49. How do you write efficient JPQL queries?

**Answer:**

```java
// Use projections instead of fetching entire entities
@Query("SELECT new com.company.dto.UserSummary(u.id, u.name, u.email) FROM User u WHERE u.active = true")
List<UserSummary> findActiveSummaries();

// Avoid SELECT * — fetch only needed columns
@Query("SELECT u.email FROM User u WHERE u.id IN :ids")
List<String> findEmailsByIds(@Param("ids") List<Long> ids);

// Use native query for complex SQL
@Query(value = "SELECT * FROM users WHERE age BETWEEN :min AND :max", nativeQuery = true)
List<User> findByAgeRange(@Param("min") int min, @Param("max") int max);
```

---

### 50. How do you design a fault-tolerant Java backend?

**Answer:**
Layer multiple reliability patterns:

| Pattern | Library / Mechanism |
|---------|-------------------|
| **Retry** | Spring Retry, Resilience4j |
| **Circuit Breaker** | Resilience4j `@CircuitBreaker` |
| **Timeout** | Resilience4j `@TimeLimiter`, `WebClient.timeout()` |
| **Bulkhead** | Resilience4j `@Bulkhead` (thread pool isolation) |
| **Rate Limiter** | Resilience4j `@RateLimiter`, Bucket4j |
| **Graceful degradation** | `fallbackMethod` returning cached or empty response |
| **Health checks** | Spring Boot Actuator + Kubernetes liveness/readiness probes |
| **Observability** | Micrometer + Prometheus + Grafana for alerting |

---

---

## Spring Boot Advanced

### 51. What is Spring Boot Auto-configuration?

**Answer:**
Auto-configuration automatically configures beans based on the dependencies present on the classpath, using `@Conditional` annotations:

```java
// Spring Boot checks: is HikariCP on classpath? If yes, configure DataSource
@Configuration
@ConditionalOnClass(HikariDataSource.class)
@ConditionalOnMissingBean(DataSource.class)  // only if user hasn't defined one
@EnableConfigurationProperties(DataSourceProperties.class)
class DataSourceAutoConfiguration {
    @Bean
    DataSource dataSource(DataSourceProperties props) {
        return props.initializeDataSourceBuilder().build();
    }
}
```

You can see all auto-configurations via: `--debug` flag or `/actuator/conditions` endpoint.

---

### 52. How do you customize Spring Boot auto-configuration?

**Answer:**

```yaml
# application.yml — override auto-configured defaults
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb
    hikari:
      maximum-pool-size: 20
      connection-timeout: 30000
  jpa:
    show-sql: false
    hibernate:
      ddl-auto: validate
```

Or exclude unwanted auto-configs:

```java
@SpringBootApplication(exclude = {
    DataSourceAutoConfiguration.class,
    SecurityAutoConfiguration.class
})
```

---

### 53. What is Spring Boot Actuator?

**Answer:**
Actuator exposes operational endpoints for monitoring and management:

| Endpoint | Default | Description |
|----------|---------|-------------|
| `/actuator/health` | exposed | Health status |
| `/actuator/info` | exposed | App info |
| `/actuator/metrics` | JMX only | Metrics via Micrometer |
| `/actuator/env` | JMX only | Environment properties |
| `/actuator/loggers` | JMX only | Logging level management |
| `/actuator/threads` | JMX only | Thread dump (Java 21+) |
| `/actuator/heapdump` | JMX only | Heap dump |

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
  endpoint:
    health:
      show-details: when-authorized
```

---

### 54. How do you implement custom health checks?

**Answer:**

```java
@Component
public class KafkaHealthIndicator implements HealthIndicator {
    private final KafkaAdmin kafkaAdmin;

    @Override
    public Health health() {
        try {
            kafkaAdmin.describeTopics("orders"); // check connectivity
            return Health.up()
                .withDetail("topics", "accessible")
                .build();
        } catch (Exception e) {
            return Health.down()
                .withException(e)
                .build();
        }
    }
}
```

Exposed at `/actuator/health` with aggregated status.

---

### 55. What is Spring Cloud Config?

**Answer:**
Spring Cloud Config provides centralized external configuration across all microservices:

```yaml
# bootstrap.yml (loads before application.yml)
spring:
  config:
    import: "configserver:http://config-server:8888"
  application:
    name: order-service    # determines which properties to load
  profiles:
    active: prod
```

Config server stores properties in: Git, S3, Vault, or a DB. Supports profile-specific configs (`order-service-prod.yaml`). Changes pushed via `/actuator/refresh` or Spring Cloud Bus.

---

## Reactive Programming (Spring WebFlux)

### 56. What is reactive programming and when to use it?

**Answer:**
Reactive programming models data as asynchronous streams with backpressure support. 

| | Spring MVC (Servlet) | Spring WebFlux (Reactive) |
|--|---------------------|--------------------------|
| Model | Thread-per-request (blocking) | Event-loop, non-blocking |
| Max connections | ~200 (threads) | Millions (connections don't hold threads) |
| Backpressure | ❌ | ✅ |
| Programming model | Familiar, synchronous | Different, Reactor API |
| Use case | Typical CRUD apps | High-concurrency I/O, streaming |

With Java 21 **Virtual Threads**, Spring MVC can handle similar concurrency to WebFlux without reactive complexity.

---

### 57. What is `Mono` vs `Flux`?

**Answer:**

```java
// Mono — 0 or 1 element
Mono<User> user = userRepository.findById(id);

Mono<User> created = Mono.just(new User("Alice"))
    .flatMap(u -> userRepository.save(u))
    .doOnSuccess(u -> log.info("saved: {}", u.id()));

// Flux — 0 or N elements
Flux<Order> orders = orderRepository.findByCustomerId(customerId);

Flux.range(1, 100)
    .filter(n -> n % 2 == 0)
    .map(n -> n * n)
    .take(5)
    .subscribe(System.out::println); // 4, 16, 36, 64, 100
```

---

### 58. What is backpressure in reactive streams?

**Answer:**
Backpressure allows the **consumer** to signal to the **producer** how many elements it can handle, preventing memory overflow:

```java
Flux.range(1, 1_000_000)
    .onBackpressureBuffer(1000)          // buffer up to 1000 if consumer slow
    .limitRate(100)                       // request 100 at a time from source
    .flatMap(n -> processAsync(n), 10)   // max 10 concurrent at a time
    .subscribe(System.out::println);
```

Without backpressure: producer overwhelms consumer → OOM.

---

## Kafka Advanced

### 59. What is Kafka consumer group rebalancing?

**Answer:**
When consumers join/leave a group, Kafka triggers a **rebalance** — reassigning partitions to consumers.

```java
@KafkaListener(
    topics = "orders",
    groupId = "order-processors"
)
@KafkaHandler
public class OrderConsumer {

    @KafkaListener(topics = "orders", groupId = "order-processors")
    public void consume(Order order, Acknowledgment ack) {
        try {
            process(order);
            ack.acknowledge(); // manual commit after success
        } catch (Exception e) {
            // don't ack — let it retry
            log.error("processing failed, will retry", e);
        }
    }
}
```

**Strategies:** `eager` (stop-the-world), `cooperative-sticky` (incremental — preferred, minimal disruption).

---

### 60. What is Kafka exactly-once semantics?

**Answer:**
Kafka's EOS guarantees each message is processed exactly once, end-to-end:

**Components:**
1. **Idempotent producer** — enables deduplication of retried sends: `enable.idempotence=true`
2. **Transactions** — atomic write to multiple topics/partitions
3. **Read committed isolation** — consumer only reads committed messages

```java
// Producer transactions
producer.initTransactions();
try {
    producer.beginTransaction();
    producer.send(new ProducerRecord<>("output", key, value));
    producer.sendOffsetsToTransaction(offsets, groupMetadata);
    producer.commitTransaction();
} catch (Exception e) {
    producer.abortTransaction();
}
```

Performance cost: ~20% throughput reduction vs at-least-once.

---

## Database Patterns

### 61. What is optimistic vs pessimistic locking in JPA?

**Answer:**

```java
// Optimistic locking — version field, no DB lock
@Entity
public class Account {
    @Version
    private Long version; // automatically managed by JPA
    private BigDecimal balance;
}
// If two transactions update same row, second throws OptimisticLockException
// Retry logic needed in application layer

// Pessimistic locking — DB-level lock
@Repository
interface AccountRepository extends JpaRepository<Account, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT a FROM Account a WHERE a.id = :id")
    Optional<Account> findByIdForUpdate(@Param("id") Long id);
}
// SELECT ... FOR UPDATE — blocks other transactions until this one completes
```

| | Optimistic | Pessimistic |
|--|------------|-------------|
| DB lock | No | Yes |
| Conflict detection | At commit time | At read time |
| Retry needed | Yes | No |
| Best for | Low contention | High contention |

---

### 62. What is the `@QueryHints` and when do you use it?

**Answer:**

```java
@Repository
interface ProductRepository extends JpaRepository<Product, Long> {

    // Read-only hint — avoids dirty checking overhead
    @QueryHints(@QueryHint(name = HINT_READONLY, value = "true"))
    @Query("SELECT p FROM Product p WHERE p.category = :cat")
    List<Product> findByCategory(@Param("cat") String category);

    // Timeout hint
    @QueryHints(@QueryHint(name = HINT_QUERY_TIMEOUT, value = "5000"))
    List<Product> findByPriceBelow(BigDecimal maxPrice);
}
```

---

### 63. What is Spring Data's `Specification` for dynamic queries?

**Answer:**

```java
// Build dynamic WHERE clauses type-safely
public class ProductSpec {
    static Specification<Product> hasCategory(String cat) {
        return (root, query, cb) -> cat == null ? null : cb.equal(root.get("category"), cat);
    }
    static Specification<Product> priceBetween(BigDecimal min, BigDecimal max) {
        return (root, query, cb) -> cb.between(root.get("price"), min, max);
    }
    static Specification<Product> isActive() {
        return (root, query, cb) -> cb.isTrue(root.get("active"));
    }
}

// Usage
Specification<Product> spec = ProductSpec.isActive()
    .and(ProductSpec.hasCategory(filter.getCategory()))
    .and(ProductSpec.priceBetween(filter.getMinPrice(), filter.getMaxPrice()));

List<Product> products = productRepo.findAll(spec, pageable);
```

---

### 64. What is Spring Data's `@Modifying` annotation?

**Answer:**

```java
@Repository
interface UserRepository extends JpaRepository<User, Long> {

    // Requires @Modifying for UPDATE/DELETE queries
    @Modifying
    @Transactional
    @Query("UPDATE User u SET u.lastLoginAt = :now WHERE u.id = :id")
    int updateLastLogin(@Param("id") Long id, @Param("now") Instant now);

    // Bulk delete
    @Modifying
    @Transactional
    @Query("DELETE FROM User u WHERE u.createdAt < :cutoff AND u.active = false")
    int deleteInactiveUsersBefore(@Param("cutoff") Instant cutoff);
}
```

`clearAutomatically = true` clears the first-level cache after modification.

---

## Caching Patterns

### 65. What is Spring Cache with Redis?

**Answer:**

```java
@Configuration
@EnableCaching
class CacheConfig {
    @Bean
    RedisCacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeValuesWith(SerializationPair.fromSerializer(new GenericJackson2JsonRedisSerializer()));
        return RedisCacheManager.builder(factory).cacheDefaults(config).build();
    }
}

@Service
class ProductService {
    @Cacheable(value = "products", key = "#id",
               condition = "#id > 0",
               unless = "#result == null")
    public Product findById(Long id) { return repo.findById(id).orElse(null); }

    @CacheEvict(value = "products", key = "#product.id")
    public Product update(Product product) { return repo.save(product); }

    @CachePut(value = "products", key = "#result.id")  // update without evict
    public Product create(Product product) { return repo.save(product); }
}
```

---

### 66. What is cache stampede and how do you prevent it?

**Answer:**
Cache stampede (dog-pile effect) occurs when many requests simultaneously hit an expired cache entry and all go to the database:

**Prevention strategies:**

1. **Mutex/Lock** — only one request rebuilds the cache; others wait

```java
public Product findWithLock(Long id) {
    String lockKey = "lock:product:" + id;
    Boolean acquired = redis.opsForValue().setIfAbsent(lockKey, "1", 5, TimeUnit.SECONDS);
    if (acquired) {
        try {
            Product p = db.findById(id);
            redis.opsForValue().set("product:" + id, p, Duration.ofMinutes(10));
            return p;
        } finally {
            redis.delete(lockKey);
        }
    }
    // Others wait briefly and retry
    Thread.sleep(50);
    return getCached(id);
}
```

2. **Probabilistic early expiration** — randomly refresh before actual expiry
3. **Background refresh** — refresh cache asynchronously before it expires

---

## Microservices Patterns

### 67. What is the Saga pattern for distributed transactions?

**Answer:**
Saga manages distributed transactions as a sequence of local transactions, each publishing events or messages:

```
Order Saga:
1. OrderService: CreateOrder     → success → emit OrderCreated
2. PaymentService: ChargeCard    → success → emit PaymentCharged
3. InventoryService: ReserveItem → success → emit ItemReserved
4. DeliveryService: Schedule     → success → emit DeliveryScheduled

On failure at step 3 (inventory):
  Compensating transactions:
3. Skip (inventory not changed)
2. PaymentService: RefundCard → emit PaymentRefunded
1. OrderService: CancelOrder  → emit OrderCancelled
```

**Choreography:** Each service reacts to events (decentralized, complex to track)  
**Orchestration:** Saga orchestrator directs each step (centralized, easier to monitor with Spring Statemachine or Temporal)

---

### 68. What is the API Gateway pattern?

**Answer:**
API Gateway is a single entry point for all clients, providing:

```
Clients → API Gateway
              │
              ├── /users/** → User Service
              ├── /orders/** → Order Service
              ├── /products/** → Product Service
              │
Cross-cutting concerns (applied at gateway level):
  - Rate limiting
  - Authentication/JWT validation
  - SSL termination
  - Request/response transformation
  - Load balancing
  - Caching
  - Logging/tracing
```

Tools: Spring Cloud Gateway, AWS API Gateway, Kong, Nginx.

---

### 69. What is Spring Cloud Gateway?

**Answer:**

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://user-service   # lb:// = load-balanced via Eureka
          predicates:
            - Path=/api/v1/users/**
          filters:
            - StripPrefix=2          # strip /api/v1 before forwarding
            - name: RequestRateLimiter
              args:
                redis-rate-limiter:
                  replenishRate: 100
                  burstCapacity: 200
            - name: CircuitBreaker
              args:
                name: userServiceCB
                fallbackUri: forward:/fallback/users
```

---

### 70. What is service discovery with Eureka?

**Answer:**
Eureka is a Netflix service registry where microservices register their addresses and discover others:

```java
// Server
@SpringBootApplication
@EnableEurekaServer
class EurekaServerApplication {}

// Client (each microservice)
@SpringBootApplication
@EnableDiscoveryClient
class UserServiceApplication {}
```

```yaml
# Each service's application.yml
eureka:
  client:
    serviceUrl:
      defaultZone: http://eureka-server:8761/eureka/
  instance:
    preferIpAddress: true
    lease-renewal-interval-in-seconds: 10
```

---

## Security Advanced

### 71. What is CSRF protection in Spring?

**Answer:**
CSRF (Cross-Site Request Forgery) attacks trick authenticated users into submitting malicious requests. Spring Security's CSRF protection:

```java
@Configuration
class SecurityConfig {
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            // CSRF enabled by default for browser clients
            .csrf(csrf -> csrf
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
            );

        // For REST APIs with JWT (stateless), disable CSRF:
        http.csrf(AbstractHttpConfigurer::disable)
            .sessionManagement(sm -> sm
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS));
        return http.build();
    }
}
```

REST APIs using JWT in `Authorization` header are not vulnerable to CSRF (browser doesn't auto-send the header).

---

### 72. What is OAuth2/OIDC and how does Spring Security support it?

**Answer:**

```
OAuth2 Flow (Authorization Code):
1. User clicks "Login with Google"
2. App redirects to Google with: client_id, redirect_uri, scope, state
3. User authenticates on Google
4. Google redirects to app with: authorization_code
5. App exchanges code for: access_token + id_token (OIDC)
6. App uses access_token for API calls on behalf of user
```

```java
@Configuration
class OAuth2Config {
    @Bean
    SecurityFilterChain oauth2(HttpSecurity http) throws Exception {
        http
            .oauth2Login(login -> login
                .successHandler(customSuccessHandler)
            )
            .oauth2ResourceServer(server -> server
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(jwtConverter())
                )
            );
        return http.build();
    }
}
```

---

### 73. What is RBAC (Role-Based Access Control) in Spring?

**Answer:**

```java
// Method-level security
@Service
public class OrderService {
    @PreAuthorize("hasRole('ADMIN') or (hasRole('USER') and #userId == authentication.principal.id)")
    public List<Order> getOrdersByUser(Long userId) { ... }

    @PreAuthorize("hasAuthority('orders:delete') and hasRole('ADMIN')")
    public void deleteOrder(Long orderId) { ... }

    @PostAuthorize("returnObject.userId == authentication.principal.id")
    public Order getOrder(Long orderId) { ... }  // check after return
}
```

```java
// Configure roles
@Bean
SecurityFilterChain security(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(auth -> auth
        .requestMatchers("/api/admin/**").hasRole("ADMIN")
        .requestMatchers(HttpMethod.DELETE).hasAuthority("delete:orders")
        .requestMatchers("/api/public/**").permitAll()
        .anyRequest().authenticated()
    );
    return http.build();
}
```

---

## Observability

### 74. What is Micrometer and how does it differ from OpenTelemetry?

**Answer:**

| | Micrometer | OpenTelemetry (OTel) |
|--|-----------|---------------------|
| Focus | **Metrics** primarily | Metrics + Traces + Logs |
| Java standard | De facto Spring standard | Cross-language standard |
| Backends | Prometheus, Datadog, NewRelic, CloudWatch | OTLP → any backend |
| Spring integration | First-class (`spring-boot-starter-actuator`) | Via `micrometer-tracing` (bridges OTel) |

Spring Boot 3+ integrates both via Micrometer Observation API:

```java
@Observed(name = "order.processing", contextualName = "process-order")
public Order processOrder(OrderRequest req) { ... }
// Automatically creates: timer metric + trace span
```

---

### 75. How do you export metrics to Prometheus?

**Answer:**

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: prometheus
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true  # enables histogram for P95, P99 calculation
```

Prometheus scrapes `/actuator/prometheus`. Grafana visualizes:
- `http_server_requests_seconds_count` — request rate
- `http_server_requests_seconds_bucket` — latency percentiles

---

### 76. How do you implement distributed tracing in Spring Boot?

**Answer:**

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry.instrumentation</groupId>
    <artifactId>opentelemetry-spring-boot-starter</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 0.1  # sample 10% of requests
otel:
  exporter:
    otlp:
      endpoint: http://jaeger:4318/v1/traces
```

Spring Boot auto-instruments: HTTP client/server, JDBC, Kafka, Redis. Trace IDs propagated via `traceparent` header.

---

## Performance

### 77. How do you profile a Spring Boot application?

**Answer:**

```bash
# JFR profiling (1 minute)
java -XX:StartFlightRecording=duration=60s,filename=app.jfr -jar app.jar

# Or via JCmd on running process
jcmd $(pgrep java) JFR.start duration=60s filename=app.jfr

# Analyze with JDK Mission Control (JMC)
jmc app.jfr
```

**What to look for:**
- Flamegraph: hottest methods by CPU time
- Lock contention: threads blocked waiting for locks
- GC pressure: too frequent GC, long GC pauses
- Memory allocation: which classes allocate most

---

### 78. What is the `@Profile` annotation?

**Answer:**

```java
@Configuration
@Profile("production")  // only loaded in production
class ProductionConfig {
    @Bean DataSource dataSource() { return productionDS(); }
}

@Configuration
@Profile("test")        // only in test
class TestConfig {
    @Bean DataSource dataSource() { return h2InMemoryDS(); }
}

// Activate via:
// -Dspring.profiles.active=production
// SPRING_PROFILES_ACTIVE=production
```

---

### 79. What is connection pool tuning for HikariCP?

**Answer:**

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20         # max concurrent connections
      minimum-idle: 5               # keep warm
      connection-timeout: 30000     # ms to wait for connection (30s)
      idle-timeout: 600000          # remove idle after 10 min
      max-lifetime: 1800000         # max connection lifetime (30 min)
      keepalive-time: 300000        # ping idle connections (5 min)
      leak-detection-threshold: 60000 # warn if connection held > 60s
```

**Formula:** `max-pool-size = (Ncores × 2) + effective_spindle_count`  
For most web apps behind a DB: start with 10-20; tune by observing pool wait times.

---

### 80. What are JVM GC tuning flags for production?

**Answer:**

```bash
# G1GC (default Java 9+) — good for most applications
-XX:+UseG1GC
-Xms2g -Xmx4g                    # always set both equal to avoid resizing
-XX:MaxGCPauseMillis=200          # target max pause (G1 tries to meet this)
-XX:G1HeapRegionSize=16m          # larger regions for large heap

# ZGC (Java 15+ production) — sub-millisecond pauses
-XX:+UseZGC
-Xms4g -Xmx4g
-XX:+ZGenerational                # generational ZGC (Java 21 default)

# Monitoring
-Xlog:gc*:gc.log:time,uptime      # GC log to file
-XX:+HeapDumpOnOutOfMemoryError   # heap dump on OOM
-XX:HeapDumpPath=/tmp/heapdump.hprof
```

---

### 81. What is Spring's `@Cacheable` `sync` attribute?

**Answer:**
`sync = true` prevents the cache stampede by using a lock so only one thread loads the value:

```java
@Cacheable(value = "products", key = "#id", sync = true)
public Product findById(Long id) {
    // Only one thread executes this for a given key
    // Other concurrent threads wait for the result
    return expensiveDbLookup(id);
}
```

---

### 82. What is Spring Retry?

**Answer:**

```java
@Configuration
@EnableRetry
class RetryConfig {}

@Service
class PaymentService {
    @Retryable(
        retryFor = {WebClientException.class, TimeoutException.class},
        maxAttempts = 3,
        backoff = @Backoff(delay = 1000, multiplier = 2, maxDelay = 8000)
    )
    public Receipt chargeCard(ChargeRequest request) {
        return paymentGateway.charge(request); // retried with exponential backoff
    }

    @Recover  // called after all retries exhausted
    public Receipt fallback(WebClientException e, ChargeRequest req) {
        alertOncall("Payment gateway down: " + e.getMessage());
        throw new ServiceUnavailableException("Payment temporarily unavailable");
    }
}
```

---

## gRPC with Spring

### 83. How do you integrate gRPC with Spring Boot?

**Answer:**

```xml
<dependency>
    <groupId>net.devh</groupId>
    <artifactId>grpc-spring-boot-starter</artifactId>
</dependency>
```

```java
@GrpcService
public class UserGrpcService extends UserServiceGrpc.UserServiceImplBase {

    @Autowired UserService userService; // Spring-managed dependency

    @Override
    public void getUser(GetUserRequest request, StreamObserver<UserResponse> observer) {
        try {
            User user = userService.findById(request.getId());
            observer.onNext(UserResponse.newBuilder()
                .setId(user.getId())
                .setName(user.getName())
                .build());
            observer.onCompleted();
        } catch (UserNotFoundException e) {
            observer.onError(Status.NOT_FOUND
                .withDescription(e.getMessage())
                .asRuntimeException());
        }
    }
}
```

---

### 84. What is database migration strategy for zero-downtime deployments?

**Answer:**
Safe migration sequence (expand-contract pattern):

```
Phase 1: Expand (backward compatible):
  - Add new nullable column (old code unaffected)
  - Add new table
  - Add index CONCURRENTLY (PostgreSQL)

Phase 2: Deploy new code (reads/writes new column)

Phase 3: Backfill data in batches
  UPDATE table SET new_col = ... WHERE new_col IS NULL LIMIT 1000;

Phase 4: Contract:
  - Add NOT NULL constraint (after backfill complete)
  - Drop old column (after all code uses new one)
```

**Flyway baseline for existing DBs:**

```bash
flyway baseline  # marks existing DB state as version 1
# All future migrations apply on top
```

---

### 85. What is multi-tenancy in Spring Boot?

**Answer:**
Multi-tenancy serves multiple clients (tenants) from one application, isolating their data:

**Schema-based isolation (each tenant has own schema):**

```java
@Component
public class TenantIdentifierResolver implements CurrentTenantIdentifierResolver {
    @Override
    public String resolveCurrentTenantIdentifier() {
        return TenantContext.getCurrentTenant(); // from request header/JWT
    }
}

@Component
public class MultiTenantConnectionProvider extends AbstractMultiTenantConnectionProvider {
    @Override
    protected ConnectionProvider getAnyConnectionProvider() { return defaultProvider; }

    @Override
    protected ConnectionProvider selectConnectionProvider(String tenant) {
        return connectionProviders.computeIfAbsent(tenant, this::createProvider);
    }
}
```

---

### 86. What is Spring Batch?

**Answer:**
Spring Batch provides batch processing: reading large datasets, processing, and writing results:

```java
@Configuration
class BatchConfig {
    @Bean
    Job importUsersJob(JobRepository repo, Step step1) {
        return new JobBuilder("importUsersJob", repo)
            .start(step1)
            .build();
    }

    @Bean
    Step step1(JobRepository repo, PlatformTransactionManager tm) {
        return new StepBuilder("step1", repo)
            .<User, User>chunk(100, tm)   // process 100 at a time
            .reader(csvItemReader())
            .processor(userItemProcessor())
            .writer(dbItemWriter())
            .faultTolerant()
            .retry(Exception.class).retryLimit(3)
            .skip(ValidationException.class).skipLimit(10)
            .build();
    }
}
```

---

### 87. What is Spring Integration?

**Answer:**
Spring Integration implements Enterprise Integration Patterns (EIP) — connecting applications via message channels:

```java
@Configuration
@EnableIntegration
class IntegrationConfig {

    @Bean
    IntegrationFlow orderProcessingFlow() {
        return IntegrationFlow
            .from(orderChannel())                // receive from channel
            .transform(orderTransformer())       // transform message
            .filter(order -> order.isValid())    // filter invalid orders
            .<Order, String>route(
                Order::getType,
                mapping -> mapping
                    .subFlowMapping("EXPRESS", sf -> sf.channel(expressChannel()))
                    .subFlowMapping("STANDARD", sf -> sf.channel(standardChannel()))
            )
            .get();
    }
}
```

---

### 88. What is HATEOAS in REST APIs?

**Answer:**
HATEOAS (Hypermedia As The Engine Of Application State) includes links in responses to tell clients what they can do next:

```java
@RestController
class OrderController {
    @GetMapping("/orders/{id}")
    EntityModel<Order> getOrder(@PathVariable Long id) {
        Order order = service.findById(id);
        return EntityModel.of(order,
            linkTo(methodOn(OrderController.class).getOrder(id)).withSelfRel(),
            linkTo(methodOn(OrderController.class).cancelOrder(id)).withRel("cancel"),
            linkTo(methodOn(OrderController.class).getInvoice(id)).withRel("invoice")
        );
    }
}
// Response includes:
// "_links": { "self": {"href":"/orders/1"}, "cancel": {"href":"/orders/1/cancel"} }
```

---

### 89. What is `@DataJpaTest` vs `@AutoConfigureTestDatabase`?

**Answer:**

```java
// @DataJpaTest — uses embedded H2 by default
@DataJpaTest
class UserRepositoryTest {
    @Autowired UserRepository repo;
    @Autowired TestEntityManager em;

    @Test
    void findByEmail() {
        em.persist(new User("Alice", "alice@example.com"));
        em.flush();
        assertThat(repo.findByEmail("alice@example.com")).isPresent();
    }
}

// Use real DB (e.g., Testcontainers)
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class UserRepositoryIntTest {
    // uses actual datasource from properties
}
```

---

### 90. What is EventSourcing with Spring and Axon Framework?

**Answer:**
Axon Framework implements Event Sourcing + CQRS for Spring applications:

```java
// Aggregate — applies events to change state
@Aggregate
class OrderAggregate {
    @AggregateIdentifier
    private String orderId;
    private String status;

    @CommandHandler
    public OrderAggregate(PlaceOrderCommand cmd) {
        AggregateLifecycle.apply(new OrderPlacedEvent(cmd.getOrderId(), cmd.getItems()));
    }

    @EventSourcingHandler
    void on(OrderPlacedEvent event) {
        this.orderId = event.getOrderId();
        this.status = "PLACED";
    }
}

// Query model (projection)
@EventHandler
class OrderProjection {
    @EventHandler
    void on(OrderPlacedEvent event) {
        repo.save(new OrderView(event.getOrderId(), "PLACED"));
    }
}
```

---

### 91. What is JPA `@BatchSize` and when do you use it?

**Answer:**
`@BatchSize(size = N)` controls how many entities Hibernate loads in a single SQL query for lazily loaded associations:

```java
@Entity
class Department {
    @OneToMany(fetch = FetchType.LAZY)
    @BatchSize(size = 25)  // load up to 25 departments' employees in one query
    List<Employee> employees;
}

// Without @BatchSize: N+1 — one query per department
// With @BatchSize(25): ceil(N/25) queries
```

---

### 92. What is the `@EntityGraph` annotation?

**Answer:**
`@EntityGraph` specifies which associations to eagerly load for a specific query, without changing the entity mapping:

```java
@NamedEntityGraph(
    name = "Order.detail",
    attributeNodes = {
        @NamedAttributeNode("items"),
        @NamedAttributeNode(value = "customer", subgraph = "customer-address")
    },
    subgraphs = @NamedSubgraph(name = "customer-address",
        attributeNodes = @NamedAttributeNode("address"))
)
@Entity
class Order { ... }

// Repository
@EntityGraph("Order.detail")
Optional<Order> findWithDetailById(Long id);
// SELECT order + JOIN items + JOIN customer + JOIN address in ONE query
```

---

### 93. What is Testcontainers with Kafka?

**Answer:**

```java
@Testcontainers
@SpringBootTest
class OrderEventConsumerTest {

    @Container
    static KafkaContainer kafka = new KafkaContainer(DockerImageName.parse("confluentinc/cp-kafka:7.5.0"));

    @DynamicPropertySource
    static void kafkaProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
    }

    @Autowired KafkaTemplate<String, String> template;
    @Autowired OrderRepository orderRepo;

    @Test
    void consumesOrderCreatedEvent() throws Exception {
        template.send("orders", "{\"orderId\":\"123\",\"status\":\"PLACED\"}");
        await().atMost(10, SECONDS)
               .until(() -> orderRepo.findByOrderId("123").isPresent());
    }
}
```

---

### 94. What is resilience pattern — Bulkhead?

**Answer:**
Bulkhead isolates failures — limits concurrent calls to a service so failures in one don't exhaust shared thread pools:

```java
// With Resilience4j
@Bulkhead(name = "userService", type = Bulkhead.Type.SEMAPHORE)
@GetMapping("/users/{id}")
public User getUser(@PathVariable Long id) {
    return userService.findById(id);
}

// Config
resilience4j:
  bulkhead:
    instances:
      userService:
        maxConcurrentCalls: 10          # max concurrent calls
        maxWaitDuration: 10ms           # wait for permit (0 = fail fast)
```

---

### 95. What is Spring Cloud Sleuth / Micrometer Tracing for request correlation?

**Answer:**
Every request gets a unique Trace ID and Span ID propagated through all services and logs:

```yaml
logging:
  pattern:
    console: "%d %-5level [%X{traceId},%X{spanId}] %logger{36} - %msg%n"
```

Log output:
```
2024-01-15 10:23:45 INFO  [abc123,xyz456] c.e.OrderService - Order placed: ID=789
2024-01-15 10:23:45 INFO  [abc123,def789] c.e.PaymentService - Charging: $99.99
```

Same `traceId` across services — enables end-to-end request tracing in Jaeger/Zipkin.

---
