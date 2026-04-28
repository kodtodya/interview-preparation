# Design Patterns — Creational Patterns

Creational patterns deal with **object creation mechanisms**, aiming to create objects in a manner suitable to the situation. They abstract the instantiation process.

---

## Singleton

### 1. What is the Singleton pattern?

**Answer:**
Singleton ensures that a class has **only one instance** and provides a global access point to it.

**Use when:** shared resources like configuration, logging, thread pools, DB connection pools.

---

### 2. How do you implement a thread-safe Singleton in Java?

**Answer:**

**Preferred — Enum Singleton (simplest, thread-safe by JVM):**

```java
public enum DatabaseConfig {
    INSTANCE;
    private final String url = System.getenv("DB_URL");
    public String getUrl() { return url; }
}
```

**Double-Checked Locking (explicit class):**

```java
public class Singleton {
    private static volatile Singleton instance;
    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) instance = new Singleton();
            }
        }
        return instance;
    }
}
```

`volatile` prevents instruction reordering during object construction.

---

### 3. How do you implement Singleton in Go?

**Answer:**
Use `sync.Once` — the idiomatic Go approach:

```go
type Config struct {
    DSN string
}

var (
    cfg      *Config
    cfgOnce  sync.Once
)

func GetConfig() *Config {
    cfgOnce.Do(func() {
        cfg = &Config{DSN: os.Getenv("DB_DSN")}
    })
    return cfg
}
```

`sync.Once` guarantees the initializer runs exactly once, safely across goroutines.

---

### 4. What are the drawbacks of Singleton?

**Answer:**

- **Global state** — makes testing hard (hard to inject mocks)
- **Tight coupling** — code depends on a concrete global
- **Concurrency issues** — must be carefully implemented
- **Violates Single Responsibility** — manages its own lifecycle

**Better alternative in modern code:** Use **dependency injection** (inject the shared instance as a constructor argument) instead of a global singleton.

---

### 5. Where is Singleton used in real frameworks?

**Answer:**

| Framework/Library | Singleton Usage |
|-------------------|----------------|
| Spring Framework | `ApplicationContext` (default bean scope is singleton) |
| Java Runtime | `Runtime.getRuntime()`, `System.out` |
| Go `database/sql` | `sql.DB` (designed to be a singleton pool) |
| Hibernate | `SessionFactory` |
| Log4j / zap | Logger instances |

---

## Factory Method

### 6. What is the Factory Method pattern?

**Answer:**
Factory Method defines an interface for creating an object but lets **subclasses decide which class to instantiate**. It promotes loose coupling by eliminating the need to bind application-specific classes into the code.

**Components:**
- `Creator` — abstract class/interface with `createProduct()` factory method
- `ConcreteCreator` — overrides factory method to return specific product
- `Product` — interface for the object being created
- `ConcreteProduct` — specific implementation

---

### 7. How do you implement Factory Method in Java?

**Answer:**

```java
// Product interface
interface Notification {
    void send(String message);
}

// Concrete products
class EmailNotification implements Notification {
    public void send(String msg) { System.out.println("Email: " + msg); }
}
class SMSNotification implements Notification {
    public void send(String msg) { System.out.println("SMS: " + msg); }
}
class PushNotification implements Notification {
    public void send(String msg) { System.out.println("Push: " + msg); }
}

// Factory
class NotificationFactory {
    public static Notification create(String type) {
        return switch (type.toLowerCase()) {
            case "email" -> new EmailNotification();
            case "sms"   -> new SMSNotification();
            case "push"  -> new PushNotification();
            default      -> throw new IllegalArgumentException("Unknown type: " + type);
        };
    }
}

// Usage
Notification n = NotificationFactory.create("email");
n.send("Welcome!"); // Email: Welcome!
```

---

### 8. How do you implement Factory Method in Go?

**Answer:**

```go
type Notifier interface {
    Send(msg string)
}

type EmailNotifier struct{}
func (e EmailNotifier) Send(msg string) { fmt.Println("Email:", msg) }

type SMSNotifier struct{}
func (s SMSNotifier) Send(msg string) { fmt.Println("SMS:", msg) }

// Factory function — idiomatic Go approach
func NewNotifier(kind string) (Notifier, error) {
    switch kind {
    case "email":
        return EmailNotifier{}, nil
    case "sms":
        return SMSNotifier{}, nil
    default:
        return nil, fmt.Errorf("unknown notifier type: %s", kind)
    }
}
```

---

### 9. What is the difference between Factory Method and Abstract Factory?

**Answer:**

| Aspect | Factory Method | Abstract Factory |
|--------|---------------|-----------------|
| Creates | **One** product | **Families** of related products |
| Structure | Subclass overrides factory method | Interface with multiple factory methods |
| Use case | Single product variation | Multiple related product families (e.g., UI toolkit) |
| Examples | Logger factory, Notification factory | Cross-platform UI: `WindowFactory` (Button, Scrollbar, Dialog) |

---

### 10. Where is Factory Method used in real frameworks?

**Answer:**

| Framework | Usage |
|-----------|-------|
| Java `java.util.Calendar` | `Calendar.getInstance()` returns locale-specific subclass |
| Java `java.sql.DriverManager` | `getConnection()` returns driver-specific `Connection` |
| Spring | `BeanFactory.getBean()` |
| Hibernate | `SessionFactory.openSession()` |
| Go `database/sql` | `sql.Open("postgres", dsn)` — driver-specific connection |

---

## Abstract Factory

### 11. What is the Abstract Factory pattern?

**Answer:**
Abstract Factory provides an interface for creating **families of related objects** without specifying their concrete classes. It groups factories that share a common theme.

**Classic example:** Cross-platform UI toolkit — `WindowsFactory` creates Windows Button + Windows Scrollbar; `MacFactory` creates Mac Button + Mac Scrollbar. Client code works through the abstract interface and doesn't care which family it gets.

---

### 12. How do you implement Abstract Factory in Java?

**Answer:**

```java
// Abstract products
interface Button    { void render(); }
interface Checkbox  { void render(); }

// Windows family
class WinButton  implements Button   { public void render() { System.out.println("Windows Button"); } }
class WinCheckbox implements Checkbox { public void render() { System.out.println("Windows Checkbox"); } }

// Mac family
class MacButton  implements Button   { public void render() { System.out.println("Mac Button"); } }
class MacCheckbox implements Checkbox { public void render() { System.out.println("Mac Checkbox"); } }

// Abstract factory
interface GUIFactory {
    Button   createButton();
    Checkbox createCheckbox();
}

// Concrete factories
class WinFactory implements GUIFactory {
    public Button   createButton()   { return new WinButton(); }
    public Checkbox createCheckbox() { return new WinCheckbox(); }
}
class MacFactory implements GUIFactory {
    public Button   createButton()   { return new MacButton(); }
    public Checkbox createCheckbox() { return new MacCheckbox(); }
}

// Client — works with any factory
class Application {
    private final Button button;
    private final Checkbox checkbox;
    Application(GUIFactory factory) {
        button   = factory.createButton();
        checkbox = factory.createCheckbox();
    }
    void draw() { button.render(); checkbox.render(); }
}
```

---

## Builder

### 13. What is the Builder pattern?

**Answer:**
Builder separates the **construction of a complex object from its representation**, allowing the same construction process to create different representations. It is especially useful for objects with many optional parameters.

**Problems it solves:**
- Telescoping constructors (too many `new User(a, b, null, null, c, null, ...)`)
- Immutable objects with many optional fields
- Step-by-step construction of composite objects

---

### 14. How do you implement Builder in Java?

**Answer:**

```java
public final class HttpRequest {
    private final String url;
    private final String method;
    private final Map<String, String> headers;
    private final String body;
    private final int timeoutMs;

    private HttpRequest(Builder b) {
        this.url       = b.url;
        this.method    = b.method;
        this.headers   = Collections.unmodifiableMap(b.headers);
        this.body      = b.body;
        this.timeoutMs = b.timeoutMs;
    }

    public static class Builder {
        private final String url;
        private String method = "GET";
        private Map<String, String> headers = new HashMap<>();
        private String body;
        private int timeoutMs = 5000;

        public Builder(String url) { this.url = url; }

        public Builder method(String method)          { this.method = method; return this; }
        public Builder header(String k, String v)     { this.headers.put(k, v); return this; }
        public Builder body(String body)              { this.body = body; return this; }
        public Builder timeoutMs(int t)               { this.timeoutMs = t; return this; }
        public HttpRequest build()                    { return new HttpRequest(this); }
    }
}

// Usage
HttpRequest req = new HttpRequest.Builder("https://api.example.com/users")
    .method("POST")
    .header("Content-Type", "application/json")
    .body("{\"name\":\"Alice\"}")
    .timeoutMs(3000)
    .build();
```

With **Lombok**: just add `@Builder` annotation to the class.

---

### 15. How do you implement Builder in Go?

**Answer:**
Go typically uses functional options (more idiomatic than a Builder struct):

```go
type Server struct {
    host    string
    port    int
    timeout time.Duration
    maxConn int
}

type Option func(*Server)

func WithTimeout(d time.Duration) Option { return func(s *Server) { s.timeout = d } }
func WithMaxConn(n int) Option           { return func(s *Server) { s.maxConn = n } }
func WithPort(p int) Option              { return func(s *Server) { s.port = p } }

func NewServer(host string, opts ...Option) *Server {
    s := &Server{host: host, port: 8080, timeout: 30 * time.Second, maxConn: 100}
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// Usage
srv := NewServer("localhost",
    WithPort(9090),
    WithTimeout(10*time.Second),
    WithMaxConn(500),
)
```

---

### 16. What is the difference between Builder and Constructor injection?

**Answer:**

| | Builder | Constructor Injection |
|--|---------|----------------------|
| Optional fields | ✅ Easy — just omit | ❌ Requires overloads or nulls |
| Immutability | ✅ Can build immutable object | ✅ Natural |
| Readability | ✅ Self-documenting fluent API | ❌ Many parameters unclear |
| Validation | ✅ `build()` can validate | ✅ Can validate in constructor |
| Overhead | Small extra class/object | None |

Builder wins for objects with 4+ fields where many are optional.

---

## Prototype

### 17. What is the Prototype pattern?

**Answer:**
Prototype creates new objects by **cloning an existing object** (the prototype). Used when object creation is expensive and a similar object already exists.

**Use when:**
- Object creation is costly (e.g., DB query, complex calculation)
- You need many slightly different instances of an object
- You want to avoid subclassing for object creation

---

### 18. How do you implement Prototype in Java?

**Answer:**

```java
public class Document implements Cloneable {
    private String title;
    private String content;
    private List<String> tags;

    public Document(String title, String content, List<String> tags) {
        this.title   = title;
        this.content = content;
        this.tags    = new ArrayList<>(tags); // defensive copy
    }

    @Override
    public Document clone() {
        try {
            Document copy = (Document) super.clone();
            copy.tags = new ArrayList<>(this.tags); // deep copy mutable fields
            return copy;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError();
        }
    }

    public Document withTitle(String newTitle) {
        Document copy = this.clone();
        copy.title = newTitle;
        return copy;
    }
}

// Usage — clone expensive template, customize cheaply
Document template = new Document("Report Template", "...", List.of("report", "monthly"));
Document jan = template.withTitle("January Report");
Document feb = template.withTitle("February Report");
```

---

### 19. How do you implement Prototype in Go?

**Answer:**

```go
type Config struct {
    Host     string
    Port     int
    Tags     []string
    Settings map[string]string
}

// Clone performs a deep copy
func (c *Config) Clone() *Config {
    tags := make([]string, len(c.Tags))
    copy(tags, c.Tags)

    settings := make(map[string]string, len(c.Settings))
    for k, v := range c.Settings { settings[k] = v }

    return &Config{
        Host:     c.Host,
        Port:     c.Port,
        Tags:     tags,
        Settings: settings,
    }
}

// Usage
base := &Config{Host: "localhost", Port: 5432, Tags: []string{"prod"}}
devConfig := base.Clone()
devConfig.Host = "dev.db.local"
```

---

## Object Pool

### 20. What is the Object Pool pattern?

**Answer:**
Object Pool maintains a pool of **reusable objects** that are expensive to create. Clients borrow an object from the pool, use it, and return it instead of creating and destroying objects repeatedly.

**Use when:** DB connections, thread pools, network sockets, Bytebuffer pools.

---

### 21. How do you implement Object Pool in Java?

**Answer:**
`HikariCP` is a production-grade connection pool. For custom pools, use `BlockingQueue`:

```java
public class ObjectPool<T> {
    private final BlockingQueue<T> pool;
    private final Supplier<T> factory;

    public ObjectPool(int size, Supplier<T> factory) {
        this.pool    = new LinkedBlockingQueue<>(size);
        this.factory = factory;
        for (int i = 0; i < size; i++) pool.offer(factory.get());
    }

    public T borrow() throws InterruptedException {
        T obj = pool.poll(5, TimeUnit.SECONDS);
        return obj != null ? obj : factory.get(); // create if pool exhausted
    }

    public void release(T obj) {
        pool.offer(obj); // return to pool
    }
}
```

---

### 22. How do you implement Object Pool in Go?

**Answer:**
Go has `sync.Pool` built-in:

```go
var bufPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

func processRequest(data []byte) string {
    buf := bufPool.Get().(*bytes.Buffer) // borrow
    defer func() {
        buf.Reset()
        bufPool.Put(buf) // return
    }()
    buf.Write(data)
    return buf.String()
}
```

**Note:** `sync.Pool` objects may be evicted by the GC at any time — suitable for temporary reuse, not long-lived resources. Use a channel-based pool for DB connections.

---

### 23. What is the difference between Prototype and Object Pool?

**Answer:**

| | Prototype | Object Pool |
|--|-----------|------------|
| Purpose | Create similar new objects cheaply | Reuse expensive objects |
| Lifecycle | New object each time | Objects returned and reused |
| State | Each clone is independent | Objects must be reset before reuse |
| GC impact | More garbage | Less garbage |
| Use case | Document templates, game entities | DB connections, threads, buffers |

---

### 24. Creational Patterns — Quick Reference

| Pattern | Intent | Key Benefit |
|---------|--------|------------|
| **Singleton** | One instance, global access | Shared resource coordination |
| **Factory Method** | Delegate instantiation to subclasses | Loose coupling, extensibility |
| **Abstract Factory** | Create families of related objects | Consistent product families |
| **Builder** | Step-by-step complex object creation | Readable construction of complex objects |
| **Prototype** | Clone existing objects | Cheap creation of similar objects |
| **Object Pool** | Reuse expensive objects | Performance, resource management |

---
