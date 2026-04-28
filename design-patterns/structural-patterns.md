# Design Patterns — Structural Patterns

Structural patterns deal with **object composition**, creating relationships between objects to form larger structures. They ensure that changes to one part of a system don't require changes to other parts.

---

## Adapter

### 1. What is the Adapter pattern?

**Answer:**
Adapter converts the **interface of a class into another interface** that clients expect. It lets incompatible interfaces work together.

**Analogy:** A power adapter converts a US plug to a European socket. The underlying voltage is the same; only the interface differs.

**Use when:**
- You want to use an existing class but its interface doesn't match what you need
- You want to create a reusable class that cooperates with classes with incompatible interfaces

---

### 2. How do you implement Adapter in Java?

**Answer:**

```java
// Legacy/incompatible interface
class LegacyPaymentProcessor {
    public void processPayment(double amount, String currency) {
        System.out.println("Processing " + amount + " " + currency);
    }
}

// Target interface (what our code uses)
interface PaymentGateway {
    void pay(PaymentRequest request);
}

// Adapter wraps the incompatible class
class PaymentProcessorAdapter implements PaymentGateway {
    private final LegacyPaymentProcessor legacy;

    PaymentProcessorAdapter(LegacyPaymentProcessor legacy) {
        this.legacy = legacy;
    }

    @Override
    public void pay(PaymentRequest req) {
        // Translate from new interface to old interface
        legacy.processPayment(req.getAmount().doubleValue(), req.getCurrency());
    }
}

// Client
PaymentGateway gateway = new PaymentProcessorAdapter(new LegacyPaymentProcessor());
gateway.pay(new PaymentRequest(BigDecimal.valueOf(100.0), "USD"));
```

---

### 3. How do you implement Adapter in Go?

**Answer:**

```go
// Legacy system
type LegacyLogger struct{}
func (l *LegacyLogger) LogMessage(level, msg, timestamp string) {
    fmt.Printf("[%s] %s at %s\n", level, msg, timestamp)
}

// Target interface (what our app uses)
type Logger interface {
    Info(msg string)
    Error(msg string)
}

// Adapter
type LoggerAdapter struct {
    legacy *LegacyLogger
}

func (a *LoggerAdapter) Info(msg string) {
    a.legacy.LogMessage("INFO", msg, time.Now().Format(time.RFC3339))
}
func (a *LoggerAdapter) Error(msg string) {
    a.legacy.LogMessage("ERROR", msg, time.Now().Format(time.RFC3339))
}
```

---

### 4. What is the difference between Adapter and Decorator?

**Answer:**

| | Adapter | Decorator |
|--|---------|-----------|
| Purpose | **Interface conversion** — make incompatible things work together | **Add behavior** to an object without changing its interface |
| Interface | Changes the interface | Keeps the same interface |
| Wrapping | Wraps one incompatible object | Wraps an object of the same interface |
| Use case | Legacy integration, third-party library wrapping | Logging, caching, auth wrappers |

---

## Decorator

### 5. What is the Decorator pattern?

**Answer:**
Decorator **attaches additional responsibilities to an object dynamically** at runtime without modifying its class. It provides a flexible alternative to subclassing for extending functionality.

**Components:**
- `Component` — interface defining the base behavior
- `ConcreteComponent` — the real object being decorated
- `Decorator` — wraps a `Component`, delegates to it, and adds behavior
- `ConcreteDecorator` — specific decoration(s)

---

### 6. How do you implement Decorator in Java?

**Answer:**

```java
// Component
interface DataSource {
    void write(String data);
    String read();
}

// Concrete component
class FileDataSource implements DataSource {
    private String filename;
    FileDataSource(String filename) { this.filename = filename; }
    public void write(String data) { /* write to file */ }
    public String read()           { return "raw file content"; }
}

// Base decorator
abstract class DataSourceDecorator implements DataSource {
    protected DataSource wrapped;
    DataSourceDecorator(DataSource source) { this.wrapped = source; }
    public void write(String data) { wrapped.write(data); }
    public String read()           { return wrapped.read(); }
}

// Encryption decorator
class EncryptionDecorator extends DataSourceDecorator {
    EncryptionDecorator(DataSource source) { super(source); }

    @Override public void write(String data) {
        super.write(encrypt(data));  // encrypt then delegate
    }
    @Override public String read() {
        return decrypt(super.read()); // delegate then decrypt
    }
    private String encrypt(String data) { return Base64.getEncoder().encodeToString(data.getBytes()); }
    private String decrypt(String data) { return new String(Base64.getDecoder().decode(data)); }
}

// Compression decorator
class CompressionDecorator extends DataSourceDecorator {
    CompressionDecorator(DataSource source) { super(source); }
    @Override public void write(String data) { super.write(compress(data)); }
    @Override public String read()           { return decompress(super.read()); }
    // ... compress/decompress implementations
}

// Usage — stack decorators dynamically
DataSource source = new FileDataSource("data.txt");
source = new EncryptionDecorator(source);   // add encryption
source = new CompressionDecorator(source);  // add compression on top
source.write("sensitive data");             // compressed then encrypted then written
```

---

### 7. How is Decorator used in Java's standard library?

**Answer:**

`java.io` is the canonical example of Decorator in action:

```java
// Stacking I/O decorators
InputStream raw         = new FileInputStream("data.txt");      // concrete
InputStream buffered    = new BufferedInputStream(raw);          // decorator: buffering
InputStream gzip        = new GZIPInputStream(buffered);         // decorator: decompression
InputStreamReader reader = new InputStreamReader(gzip, "UTF-8"); // decorator: charset
BufferedReader brdr      = new BufferedReader(reader);           // decorator: line-by-line reading

String line = brdr.readLine();
```

Each layer adds one responsibility without modifying the others.

---

### 8. How do you implement Decorator in Go?

**Answer:**
In Go, Decorator is naturally expressed as function wrapping or interface wrapping:

```go
type Handler func(req Request) Response

// Decorator: adds logging
func WithLogging(h Handler) Handler {
    return func(req Request) Response {
        start := time.Now()
        resp := h(req)
        log.Printf("%s %s → %d (%v)", req.Method, req.Path, resp.Status, time.Since(start))
        return resp
    }
}

// Decorator: adds auth check
func WithAuth(h Handler) Handler {
    return func(req Request) Response {
        if req.Token == "" {
            return Response{Status: 401, Body: "Unauthorized"}
        }
        return h(req)
    }
}

// Stack decorators
var handler Handler = coreHandler
handler = WithAuth(handler)
handler = WithLogging(handler)
```

This is exactly how `net/http` middleware chains work in Go.

---

## Facade

### 9. What is the Facade pattern?

**Answer:**
Facade provides a **simplified interface to a complex subsystem**. It hides the complexity and provides a single clean entry point.

**Use when:**
- You want to provide a simple interface to a complex library or framework
- You want to layer your subsystems — each layer gets a facade as entry point
- You want to reduce dependencies on internals

---

### 10. How do you implement Facade in Java?

**Answer:**

```java
// Complex subsystems
class VideoDecoder   { void decode(String file) { /* ... */ } }
class AudioDecoder   { void decode(String file) { /* ... */ } }
class BitrateReader  { int read(String file)    { return 1080; } }
class AudioMixer     { void mix(String file)    { /* ... */ } }
class CodecFactory   { VideoDecoder getVideoCodec() { return new VideoDecoder(); } }

// Facade — hides all subsystem complexity
class VideoConversionFacade {
    private CodecFactory factory  = new CodecFactory();
    private AudioMixer mixer      = new AudioMixer();
    private BitrateReader reader  = new BitrateReader();

    public File convertVideo(String filename, String format) {
        System.out.println("Converting " + filename + " to " + format);
        VideoDecoder codec  = factory.getVideoCodec();
        AudioDecoder audio  = new AudioDecoder();
        int bitrate         = reader.read(filename);
        codec.decode(filename);
        audio.decode(filename);
        mixer.mix(filename);
        return new File("result." + format);
    }
}

// Client uses only the facade
VideoConversionFacade converter = new VideoConversionFacade();
File result = converter.convertVideo("movie.avi", "mp4"); // dead simple
```

---

### 11. Where is Facade used in real systems?

**Answer:**

| System | Facade |
|--------|--------|
| Spring `JdbcTemplate` | Hides connection management, statement creation, exception mapping |
| AWS SDK | `S3Client.putObject()` hides HTTP signing, retry, multipart logic |
| `SLF4J` | Logging facade over Log4j, Logback, JUL |
| Go `database/sql` | Hides driver-specific connection management |
| Spring `RestTemplate` | Hides HTTP client setup, serialization |

---

## Proxy

### 12. What is the Proxy pattern?

**Answer:**
Proxy provides a **surrogate or placeholder** for another object to control access to it. The proxy and the real subject share the same interface.

**Types of proxies:**
- **Virtual proxy** — delays expensive object creation until needed (lazy loading)
- **Protection proxy** — controls access based on permissions
- **Remote proxy** — represents an object in another process/network (gRPC stub)
- **Caching proxy** — caches results of expensive operations
- **Logging proxy** — adds logging around method calls

---

### 13. How do you implement Caching Proxy in Java?

**Answer:**

```java
interface UserService {
    User findById(Long id);
}

// Real service (expensive DB call)
class UserServiceImpl implements UserService {
    public User findById(Long id) {
        System.out.println("DB query for user " + id);
        return new User(id, "Alice");
    }
}

// Caching Proxy
class CachingUserServiceProxy implements UserService {
    private final UserService real;
    private final Map<Long, User> cache = new ConcurrentHashMap<>();

    CachingUserServiceProxy(UserService real) { this.real = real; }

    @Override
    public User findById(Long id) {
        return cache.computeIfAbsent(id, key -> {
            System.out.println("Cache miss for user " + key);
            return real.findById(key);
        });
    }
}

// Client
UserService svc = new CachingUserServiceProxy(new UserServiceImpl());
svc.findById(1L); // cache miss → DB query
svc.findById(1L); // cache hit → no DB query
```

---

### 14. How does Spring AOP use Proxy?

**Answer:**
Spring AOP uses **dynamic proxies** (JDK or CGLIB) to intercept method calls and apply cross-cutting concerns like `@Transactional`, `@Cacheable`, `@Async`.

```java
@Service
public class OrderService {
    @Transactional  // Spring wraps this via a proxy
    public void placeOrder(Order order) {
        // Spring generates a proxy that begins a transaction before this
        // and commits/rolls back after this method returns
    }

    @Cacheable("products")  // Spring proxy intercepts and returns cached value
    public Product getProduct(Long id) { return productRepo.findById(id).get(); }
}
```

The injected bean is not the actual class — it's a proxy that delegates to the real object.

---

### 15. How do you implement Proxy in Go?

**Answer:**

```go
type Database interface {
    Query(ctx context.Context, sql string, args ...interface{}) ([]Row, error)
}

// Real implementation
type PostgresDB struct{}
func (p *PostgresDB) Query(ctx context.Context, sql string, args ...interface{}) ([]Row, error) {
    // actual DB query
    return nil, nil
}

// Logging proxy
type LoggingDBProxy struct {
    real   Database
    logger *zap.Logger
}

func (p *LoggingDBProxy) Query(ctx context.Context, sql string, args ...interface{}) ([]Row, error) {
    start := time.Now()
    rows, err := p.real.Query(ctx, sql, args...)
    p.logger.Info("query executed",
        zap.String("sql", sql),
        zap.Duration("duration", time.Since(start)),
        zap.Error(err),
    )
    return rows, err
}
```

---

## Composite

### 16. What is the Composite pattern?

**Answer:**
Composite composes objects into **tree structures** to represent part-whole hierarchies. It lets clients treat individual objects and compositions uniformly.

**Use when:** File systems (file and folder), UI component trees (widget contains panels containing buttons), org charts.

---

### 17. How do you implement Composite in Java?

**Answer:**

```java
// Component
interface FileSystemItem {
    String getName();
    long getSize();
    void display(String indent);
}

// Leaf
class File implements FileSystemItem {
    private String name;
    private long size;
    File(String name, long size) { this.name = name; this.size = size; }
    public String getName()        { return name; }
    public long getSize()          { return size; }
    public void display(String indent) { System.out.println(indent + name + " (" + size + "b)"); }
}

// Composite
class Directory implements FileSystemItem {
    private String name;
    private List<FileSystemItem> children = new ArrayList<>();
    Directory(String name) { this.name = name; }
    public void add(FileSystemItem item) { children.add(item); }
    public String getName() { return name; }
    public long getSize()   { return children.stream().mapToLong(FileSystemItem::getSize).sum(); }
    public void display(String indent) {
        System.out.println(indent + name + "/");
        children.forEach(c -> c.display(indent + "  "));
    }
}

// Usage
Directory root = new Directory("root");
root.add(new File("readme.md", 1024));
Directory src = new Directory("src");
src.add(new File("main.go", 2048));
src.add(new File("handler.go", 4096));
root.add(src);
root.display(""); // recursive, works for both files and dirs
```

---

## Flyweight

### 18. What is the Flyweight pattern?

**Answer:**
Flyweight minimizes memory usage by sharing **common intrinsic state** among many fine-grained objects. Extrinsic state (unique to each instance) is passed in from outside.

**Use when:** Large numbers of similar objects (characters in a text editor, trees in a forest game, particles in a simulation).

---

### 19. How do you implement Flyweight in Java?

**Answer:**

```java
// Flyweight — shared state
class TreeType {
    private final String name;
    private final String color;
    private final BufferedImage texture; // expensive shared resource
    TreeType(String name, String color, String texturePath) {
        this.name = name; this.color = color;
        this.texture = loadTexture(texturePath); // loaded once
    }
    void draw(int x, int y) { /* draw at position x,y using shared texture */ }
}

// Flyweight factory — caches instances
class TreeTypeFactory {
    private static Map<String, TreeType> types = new HashMap<>();

    static TreeType get(String name, String color, String texture) {
        String key = name + color + texture;
        return types.computeIfAbsent(key, k -> new TreeType(name, color, texture));
    }
}

// Context — holds extrinsic (unique) state
class Tree {
    private final int x, y;            // extrinsic — unique per tree
    private final TreeType type;       // intrinsic — shared

    Tree(int x, int y, TreeType type) { this.x = x; this.y = y; this.type = type; }
    void draw() { type.draw(x, y); }
}

// 1 million trees but only N TreeType objects (one per species)
```

---

## Bridge

### 20. What is the Bridge pattern?

**Answer:**
Bridge **decouples an abstraction from its implementation** so that both can vary independently. It replaces inheritance with composition at the abstraction level.

**Problem:** Without Bridge, you'd need `N × M` subclasses for N shapes × M renderers. With Bridge, you have N shape classes + M renderer implementations.

---

### 21. How do you implement Bridge in Java?

**Answer:**

```java
// Implementation interface
interface Renderer {
    void renderCircle(float x, float y, float radius);
}

// Concrete implementations
class VectorRenderer implements Renderer {
    public void renderCircle(float x, float y, float radius) {
        System.out.printf("Drawing vector circle at (%.0f,%.0f) r=%.0f%n", x, y, radius);
    }
}
class RasterRenderer implements Renderer {
    public void renderCircle(float x, float y, float radius) {
        System.out.printf("Drawing raster circle at (%.0f,%.0f) r=%.0f%n", x, y, radius);
    }
}

// Abstraction — has a reference to implementation
abstract class Shape {
    protected Renderer renderer; // Bridge reference
    Shape(Renderer renderer) { this.renderer = renderer; }
    abstract void draw();
    abstract void resize(float factor);
}

// Refined abstraction
class Circle extends Shape {
    private float x, y, radius;
    Circle(float x, float y, float radius, Renderer renderer) {
        super(renderer);
        this.x = x; this.y = y; this.radius = radius;
    }
    public void draw()              { renderer.renderCircle(x, y, radius); }
    public void resize(float f)     { radius *= f; }
}

// Both abstraction (Circle) and implementation (Renderer) can vary independently
Shape c1 = new Circle(0, 0, 5, new VectorRenderer());
Shape c2 = new Circle(5, 5, 3, new RasterRenderer());
```

---

### 22. Structural Patterns — Quick Reference

| Pattern | Intent | Key Benefit |
|---------|--------|------------|
| **Adapter** | Convert interface to match expected | Integrate incompatible code |
| **Decorator** | Add behavior dynamically | Flexible extension without subclassing |
| **Facade** | Simplify complex subsystem | Single entry point, hide complexity |
| **Proxy** | Control access to an object | Lazy loading, caching, logging, auth |
| **Composite** | Tree structure for part-whole hierarchy | Uniform treatment of objects and containers |
| **Flyweight** | Share common state among many objects | Memory efficiency at scale |
| **Bridge** | Decouple abstraction from implementation | Independent variation of abstraction and implementation |

---
