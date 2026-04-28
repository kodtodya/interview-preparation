# Java Interview Questions — Intermediate

---

## Generics

### 1. What are generics and why are they used?

**Answer:**
Generics allow classes, interfaces, and methods to operate on **typed parameters**, providing compile-time type safety without casting.

```java
// Without generics (unsafe)
List list = new ArrayList();
list.add("hello");
String s = (String) list.get(0); // requires cast, can fail at runtime

// With generics (safe)
List<String> list = new ArrayList<>();
list.add("hello");
String s = list.get(0); // no cast needed
```

---

### 2. What is type erasure?

**Answer:**
At compile time, generic type information is removed (**erased**) and replaced with `Object` (or the upper bound). This is backward-compatible with pre-generics code.

```java
// Source
List<String> list = new ArrayList<>();

// After erasure (what JVM sees)
List list = new ArrayList();
```

Consequence: you cannot do `new T()`, `instanceof List<String>`, or `T[].class` at runtime.

---

### 3. What is the difference between `<? extends T>` and `<? super T>`?

**Answer:**

- `<? extends T>` — **upper bounded wildcard** — accepts `T` or any subclass; use for **reading**
- `<? super T>` — **lower bounded wildcard** — accepts `T` or any superclass; use for **writing**

Memory aid — **PECS** (Producer Extends, Consumer Super):

```java
void copy(List<? extends Number> source, List<? super Number> dest) {
    for (Number n : source) dest.add(n);
}
```

---

### 4. Can you create a generic array in Java?

**Answer:**
No — due to type erasure, generic array creation is not allowed and causes a compile error:

```java
T[] arr = new T[10]; // compile error
```

Workaround: use `@SuppressWarnings("unchecked")` with a cast:

```java
@SuppressWarnings("unchecked")
T[] arr = (T[]) new Object[10];
```

Or use `List<T>` instead.

---

## Concurrency

### 5. What is the difference between `Runnable` and `Callable`?

**Answer:**

| | `Runnable` | `Callable<V>` |
|--|-----------|--------------|
| Return value | `void` | Returns `V` |
| Exception | Cannot throw checked exceptions | Can throw checked exceptions |
| Used with | `Thread`, `ExecutorService` | `ExecutorService.submit()` |
| Result holder | N/A | `Future<V>` |

```java
Callable<Integer> task = () -> {
    return expensiveComputation();
};
Future<Integer> future = executor.submit(task);
Integer result = future.get(); // blocks until done
```

---

### 6. What is `ExecutorService`?

**Answer:**
`ExecutorService` manages a pool of threads, abstracting thread creation and lifecycle management.

```java
ExecutorService executor = Executors.newFixedThreadPool(4);

executor.submit(() -> processOrder(order));
executor.submit(new MyCallableTask());

executor.shutdown();              // no new tasks
executor.awaitTermination(30, TimeUnit.SECONDS); // wait for completion
```

Common factory methods: `newFixedThreadPool(n)`, `newCachedThreadPool()`, `newSingleThreadExecutor()`, `newScheduledThreadPool(n)`.

---

### 7. What is a `Future` and what are its limitations?

**Answer:**
`Future<V>` holds the result of an asynchronous computation. You can `get()` (blocking), `cancel()`, or poll with `isDone()`.

**Limitations:**
- `get()` blocks — no callback support
- Cannot chain/compose multiple futures
- No exception propagation mechanism

Use `CompletableFuture` (Java 8+) to overcome these limitations.

---

### 8. What is `CompletableFuture`?

**Answer:**
`CompletableFuture` is a non-blocking, composable async API.

```java
CompletableFuture.supplyAsync(() -> fetchUser(id))
    .thenApply(user -> enrichUser(user))
    .thenAccept(user -> sendWelcomeEmail(user))
    .exceptionally(ex -> { log.error("Failed", ex); return null; });
```

Key methods:
- `supplyAsync` / `runAsync` — start async computation
- `thenApply` / `thenAccept` / `thenRun` — chain callbacks
- `thenCombine` / `allOf` / `anyOf` — combine futures
- `exceptionally` / `handle` — handle errors

---

### 9. What is `ConcurrentHashMap` and how is it different from `synchronized HashMap`?

**Answer:**

- `Collections.synchronizedMap()` — wraps the entire map; **one lock** on the whole map
- `ConcurrentHashMap` — uses **segment-level (bucket-level) locking**; allows multiple threads to read/write different segments simultaneously

`ConcurrentHashMap` is preferred for high-concurrency scenarios due to much better throughput.

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
map.putIfAbsent("key", 1);
map.compute("key", (k, v) -> v == null ? 1 : v + 1); // atomic
```

---

### 10. What is `ThreadLocal`?

**Answer:**
`ThreadLocal` provides each thread with its own isolated copy of a variable.

```java
private static final ThreadLocal<DateFormat> dateFormatter =
    ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));

// Each thread gets its own DateFormat (not thread-safe otherwise)
String date = dateFormatter.get().format(new Date());
```

Always call `remove()` in a `finally` block to prevent memory leaks, especially in thread pools.

---

### 11. What is the `java.util.concurrent.locks` package?

**Answer:**
Provides more flexible locking than `synchronized`:

```java
ReentrantLock lock = new ReentrantLock();

lock.lock();
try {
    // critical section
} finally {
    lock.unlock(); // always unlock in finally
}
```

Key interfaces and classes:
- `ReentrantLock` — explicit lock with `tryLock()`, `lockInterruptibly()`
- `ReentrantReadWriteLock` — allows multiple concurrent readers, exclusive writers
- `StampedLock` — optimistic read locking (Java 8+)

---

### 12. What is the difference between `wait()`, `notify()`, and `notifyAll()`?

**Answer:**
These are `Object` methods for inter-thread communication within `synchronized` blocks:

- `wait()` — releases the lock and waits until notified
- `notify()` — wakes up one waiting thread (arbitrary selection)
- `notifyAll()` — wakes up all waiting threads

```java
synchronized (lock) {
    while (!condition) lock.wait();  // must check in a loop
    // proceed
}

synchronized (lock) {
    condition = true;
    lock.notifyAll();
}
```

---

### 13. What are atomic classes?

**Answer:**
Atomic classes provide lock-free, thread-safe operations on single variables using CPU-level CAS (Compare-And-Swap) instructions.

```java
AtomicInteger counter = new AtomicInteger(0);

counter.incrementAndGet();                    // thread-safe increment
counter.compareAndSet(expected, newValue);    // CAS operation
```

Available in `java.util.concurrent.atomic`: `AtomicInteger`, `AtomicLong`, `AtomicBoolean`, `AtomicReference`, `LongAdder` (high-contention counters).

---

### 14. What is `CountDownLatch` vs `CyclicBarrier`?

**Answer:**

| | `CountDownLatch` | `CyclicBarrier` |
|--|-----------------|----------------|
| Reusable | No | Yes |
| Direction | One or more threads wait for N tasks | N threads wait for each other |
| Action at zero | Releases waiters | Runs optional `Runnable`, then releases |

```java
// CountDownLatch
CountDownLatch latch = new CountDownLatch(3);
executor.submit(() -> { doWork(); latch.countDown(); });
latch.await(); // wait for all 3 tasks

// CyclicBarrier
CyclicBarrier barrier = new CyclicBarrier(3, () -> System.out.println("All arrived"));
// each thread calls barrier.await() to rendezvous
```

---

## Memory Model & Performance

### 15. What is the Java Memory Model (JMM)?

**Answer:**
The JMM defines how threads interact through memory. Two key guarantees:

- **Visibility**: Changes made by one thread become visible to others when a **happens-before** relationship exists (e.g., `synchronized`, `volatile`, thread start/join, `Lock`)
- **Ordering**: The JMM allows out-of-order execution by the JIT and CPU unless visibility barriers are in place

Without proper synchronization, one thread may never see updates made by another.

---

### 16. What is the difference between `String.intern()` and using string literals?

**Answer:**
`String.intern()` places a string into the String pool (or returns the pooled copy). String literals are automatically interned.

```java
String a = new String("hello").intern(); // now in pool
String b = "hello";                      // already in pool
System.out.println(a == b); // true
```

Useful when you have many duplicate strings and want to reduce memory via sharing.

---

### 17. What causes a `StackOverflowError`?

**Answer:**
Infinite or too-deep recursion exhausts the call stack (each method frame consumes stack space).

```java
void recurse() { recurse(); } // StackOverflowError
```

Solutions: add a base case, convert to iterative, use tail-call optimization (not native to Java), or increase stack size via `-Xss`.

---

### 18. What causes `OutOfMemoryError`?

**Answer:**
Common causes:

| Cause | Description |
|-------|-------------|
| Heap exhaustion | Too many live objects; GC cannot free enough |
| Metaspace overflow | Too many dynamically loaded classes |
| Goroutine leak equivalent — Thread leak | Too many threads consuming stack memory |
| Large allocations | Allocating huge arrays |

Diagnose with heap dumps: `-XX:+HeapDumpOnOutOfMemoryError`.

---

### 19. What is the difference between `System.gc()` and actual GC?

**Answer:**
`System.gc()` is a **hint** to the JVM to run garbage collection — it is not guaranteed to trigger GC immediately, and the JVM may ignore it. **Never rely on it** in production code.

GC is better controlled via JVM flags: `-Xmx`, `-Xms`, `-XX:+UseG1GC`, etc.

---

## Code Traps

### 20. What does this print?

```java
String s1 = "hello";
String s2 = "hello";
System.out.println(s1 == s2);
```

**Answer:** `true` — both variables point to the same interned string literal in the String pool.

---

### 21. What does this print?

```java
Integer a = 100;
Integer b = 100;
Integer c = 200;
Integer d = 200;
System.out.println(a == b);
System.out.println(c == d);
```

**Answer:** `true`, `false`.

`Integer` values between -128 and 127 are cached. 100 is cached; 200 is not, so new objects are created.

---

### 22. What is the output?

```java
public class Test {
    static int x = 10;
    public static void main(String[] args) {
        int x = 20;
        System.out.println(x);         // ?
        System.out.println(Test.x);    // ?
    }
}
```

**Answer:** `20` then `10`. Local variable `x` shadows the static field.

---

### 23. What happens here?

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
for (String s : list) {
    if (s.equals("b")) list.remove(s);
}
```

**Answer:** `ConcurrentModificationException`. You cannot modify a collection while iterating it with an enhanced for loop.

**Fix:** Use `Iterator.remove()`:

```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) it.remove(); // safe
}
```

Or use `list.removeIf(s -> s.equals("b"))` (Java 8+).

---

### 24. What does this print?

```java
int[] arr = {1, 2, 3};
int[] copy = arr;
copy[0] = 99;
System.out.println(arr[0]);
```

**Answer:** `99` — arrays are objects; `copy` holds the same reference as `arr`.

**Deep copy:** `int[] copy = Arrays.copyOf(arr, arr.length);`

---

### 25. What does this print?

```java
try {
    return 1;
} finally {
    return 2;
}
```

**Answer:** `2` — `finally` block overrides the `return` in the `try`. Avoid `return` inside `finally` — it silently discards exceptions too.

---

### 26. What happens here?

```java
public class Outer {
    int x = 10;
    class Inner {
        int x = 20;
        void print() {
            int x = 30;
            System.out.println(x);        // ?
            System.out.println(this.x);   // ?
            System.out.println(Outer.this.x); // ?
        }
    }
}
```

**Answer:** `30`, `20`, `10` — local variable, then inner class field, then outer class field via `Outer.this`.

---

### 27. What is the output?

```java
class Parent {
    String name = "Parent";
    String getName() { return "Parent"; }
}
class Child extends Parent {
    String name = "Child";
    @Override String getName() { return "Child"; }
}

Parent p = new Child();
System.out.println(p.name);      // ?
System.out.println(p.getName()); // ?
```

**Answer:** `Parent`, `Child`.

- **Fields are not polymorphic** — resolved by reference type at compile time
- **Methods are polymorphic** — resolved by actual object type at runtime

---

### 28. What does this print?

```java
public class A {
    static { System.out.println("A static"); }
    { System.out.println("A instance"); }
    A() { System.out.println("A constructor"); }
}
public class B extends A {
    static { System.out.println("B static"); }
    { System.out.println("B instance"); }
    B() { System.out.println("B constructor"); }
}
new B();
```

**Answer:**
```
A static
B static
A instance
A constructor
B instance
B constructor
```

Order: static blocks (parent then child, class load order) → instance initializer → constructor (parent first, then child).

---

### 29. What happens here?

```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
map.put("a", 2);
System.out.println(map.size());
System.out.println(map.get("a"));
```

**Answer:** `1`, `2` — duplicate keys are not allowed in `Map`; the later `put` overwrites the existing value.

---

### 30. What is the issue?

```java
class MyKey {
    int id;
    MyKey(int id) { this.id = id; }
}

Map<MyKey, String> map = new HashMap<>();
MyKey k = new MyKey(1);
map.put(k, "hello");
System.out.println(map.get(new MyKey(1)));
```

**Answer:** `null` — `MyKey` does not override `hashCode()` and `equals()`. `HashMap` uses these to find the bucket and compare keys. Two `new MyKey(1)` instances are considered different without proper overrides.

---

## Design Patterns

### 31. What is the Singleton pattern and how do you implement it thread-safely?

**Answer:**
Singleton ensures only one instance of a class exists.

Thread-safe implementation using **double-checked locking**:

```java
public class Singleton {
    private static volatile Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

Simpler alternative — **enum Singleton** (preferred):

```java
public enum Singleton {
    INSTANCE;
    public void doSomething() {}
}
```

---

### 32. What is the Builder pattern?

**Answer:**
Builder separates object construction from its representation, useful for objects with many optional fields.

```java
User user = User.builder()
    .name("Alice")
    .email("alice@example.com")
    .age(30)
    .build();
```

Libraries like **Lombok** (`@Builder`) generate the builder automatically.

---

### 33. What is the Factory pattern?

**Answer:**
Factory defines an interface for creating objects but lets subclasses decide which class to instantiate.

```java
interface Shape { void draw(); }
class Circle implements Shape { public void draw() { System.out.println("Circle"); } }
class Square implements Shape { public void draw() { System.out.println("Square"); } }

class ShapeFactory {
    public static Shape create(String type) {
        return switch (type) {
            case "circle" -> new Circle();
            case "square" -> new Square();
            default -> throw new IllegalArgumentException("Unknown: " + type);
        };
    }
}
```

---

### 34. What is the Strategy pattern?

**Answer:**
Strategy defines a family of algorithms, encapsulates each one, and makes them interchangeable.

```java
@FunctionalInterface
interface SortStrategy { void sort(int[] arr); }

class Sorter {
    private final SortStrategy strategy;
    Sorter(SortStrategy strategy) { this.strategy = strategy; }
    void sort(int[] arr) { strategy.sort(arr); }
}

Sorter sorter = new Sorter(Arrays::sort);
sorter.sort(new int[]{3, 1, 2});
```

---

### 35. What is the Observer pattern?

**Answer:**
Observer defines a one-to-many dependency — when one object changes state, all dependents are notified.

```java
interface Observer { void onEvent(String event); }

class EventBus {
    private final List<Observer> observers = new ArrayList<>();
    void subscribe(Observer o) { observers.add(o); }
    void publish(String event) { observers.forEach(o -> o.onEvent(event)); }
}
```

Java's `java.util.EventListener` and Spring's `ApplicationEvent` use this pattern.

---

## Java 8–17 Features

### 36. What are method references?

**Answer:**
Method references are shorthand for lambdas that call an existing method.

| Type | Syntax | Example |
|------|--------|---------|
| Static method | `Class::method` | `Integer::parseInt` |
| Instance method (known instance) | `instance::method` | `System.out::println` |
| Instance method (arbitrary instance) | `Class::method` | `String::toUpperCase` |
| Constructor | `Class::new` | `ArrayList::new` |

```java
List<String> names = List.of("Alice", "Bob");
names.forEach(System.out::println); // instead of n -> System.out.println(n)
```

---

### 37. What are sealed classes (Java 17)?

**Answer:**
Sealed classes restrict which classes can extend them, making class hierarchies exhaustive and explicit.

```java
public sealed interface Shape permits Circle, Rectangle, Triangle {}

public record Circle(double radius) implements Shape {}
public record Rectangle(double w, double h) implements Shape {}
```

Used with `switch` pattern matching for exhaustive handling without a default case.

---

### 38. What are records in Java (Java 16+)?

**Answer:**
Records are immutable data classes with automatically generated `constructor`, `getters`, `equals()`, `hashCode()`, and `toString()`.

```java
public record Point(int x, int y) {}

Point p = new Point(3, 4);
System.out.println(p.x());   // 3
System.out.println(p);       // Point[x=3, y=4]
```

Ideal for DTOs, value objects, and data carriers.

---

### 39. What are text blocks (Java 15)?

**Answer:**
Text blocks are multi-line string literals that preserve formatting naturally:

```java
String json = """
        {
            "name": "Alice",
            "age": 30
        }
        """;
```

Eliminates the need for `\n`, `\"`, and string concatenation for embedded text.

---

### 40. What is pattern matching for `switch` (Java 21)?

**Answer:**

```java
Object obj = getObject();

String result = switch (obj) {
    case Integer i -> "int: " + i;
    case String s  -> "string: " + s;
    case null      -> "null";
    default        -> "other";
};
```

Combines type checking, casting, and branching into a single expressive construct.

---

## Reflection & Annotations

### 41. What is reflection in Java?

**Answer:**
Reflection allows inspection and manipulation of classes, methods, and fields at **runtime**, even if they are private.

```java
Class<?> clazz = Class.forName("com.example.User");
Method method = clazz.getDeclaredMethod("getName");
method.setAccessible(true);
Object result = method.invoke(userInstance);
```

Used in frameworks (Spring, Hibernate, JUnit). Has significant performance overhead and bypasses compile-time safety — use sparingly.

---

### 42. What are annotations?

**Answer:**
Annotations are metadata attached to code elements (class, method, field). They do not directly affect program logic but are used by compilers, tools, and frameworks.

```java
@Override          // compile-time check
@Deprecated        // mark as obsolete
@SuppressWarnings  // suppress compiler warnings
@FunctionalInterface
@Retention(RetentionPolicy.RUNTIME) // custom annotation
@Target(ElementType.METHOD)
public @interface LogTime {}
```

---

## Functional Programming

### 43. What is `Collectors.groupingBy()`?

**Answer:**

```java
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDepartment));

// With downstream collector: count per department
Map<String, Long> countByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.counting()
    ));
```

---

### 44. What is `reduce()` in streams?

**Answer:**
`reduce()` combines stream elements into a single result.

```java
// Sum
int sum = IntStream.rangeClosed(1, 10).reduce(0, Integer::sum);

// Max
Optional<Integer> max = Stream.of(1, 5, 3).reduce(Integer::max);

// String join
String result = Stream.of("a", "b", "c").reduce("", (a, b) -> a + b);
```

---

### 45. What is `Predicate.and()`, `or()`, `negate()`?

**Answer:**
Predicates can be composed:

```java
Predicate<String> notEmpty = s -> !s.isEmpty();
Predicate<String> startsWithA = s -> s.startsWith("A");

Predicate<String> combined = notEmpty.and(startsWithA);

List<String> result = names.stream()
    .filter(combined)
    .collect(Collectors.toList());
```

---

## Code Quality

### 46. What is the `equals()` contract?

**Answer:**
`equals()` must be:

1. **Reflexive** — `x.equals(x)` is `true`
2. **Symmetric** — if `x.equals(y)`, then `y.equals(x)`
3. **Transitive** — if `x.equals(y)` and `y.equals(z)`, then `x.equals(z)`
4. **Consistent** — multiple invocations return the same result
5. **Non-null** — `x.equals(null)` is always `false`

---

### 47. What is `Comparable` vs `equals()`?

**Answer:**
A common mistake: `compareTo()` returning 0 does not have to mean `equals()` returns `true` (but it should be consistent for `SortedSet`/`SortedMap`).

Example of inconsistency (avoid):
```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("1.00");
a.equals(b);      // false (different scale)
a.compareTo(b);   // 0 (numerically equal)
```

---

### 48. What is immutability and how do you create an immutable class?

**Answer:**

1. Declare class `final`
2. All fields `private final`
3. No setters
4. Deep copy mutable objects in constructor and getters

```java
public final class Money {
    private final BigDecimal amount;
    private final Currency currency;

    public Money(BigDecimal amount, Currency currency) {
        this.amount = amount;
        this.currency = currency;
    }

    public BigDecimal getAmount() { return amount; }
    public Currency getCurrency() { return currency; }
}
```

---

### 49. What is the `default` method conflict in multiple interface implementation?

**Answer:**
If two interfaces have a `default` method with the same signature, the implementing class must override it:

```java
interface A { default void hello() { System.out.println("A"); } }
interface B { default void hello() { System.out.println("B"); } }

class C implements A, B {
    @Override public void hello() {
        A.super.hello(); // explicitly choose one
    }
}
```

---

### 50. What is the difference between `List.of()` and `new ArrayList()`?

**Answer:**

| | `List.of()` | `new ArrayList<>()` |
|--|------------|-------------------|
| Mutability | Immutable — throws `UnsupportedOperationException` on modification | Mutable |
| Null allowed | No — throws `NullPointerException` | Yes |
| Performance | Compact, lower memory | Standard |

Use `List.of()` for read-only data, `new ArrayList<>()` when you need to modify the list.

---

### 51. What is `var` in Java (Java 10+)?

**Answer:**
`var` enables local variable type inference — the compiler infers the type from the initializer.

```java
var list = new ArrayList<String>(); // inferred as ArrayList<String>
var map  = new HashMap<String, Integer>();
var name = "Alice"; // inferred as String
```

`var` can only be used for **local variables** with an initializer. It does not work for fields, method parameters, or return types.

---

### 52. What is the difference between fail-fast and fail-safe iterators?

**Answer:**

- **Fail-fast** — throws `ConcurrentModificationException` if the collection is modified during iteration (e.g., `ArrayList`, `HashMap` iterators)
- **Fail-safe** — iterates over a snapshot copy; no exception (e.g., `CopyOnWriteArrayList`, `ConcurrentHashMap` iterators)

```java
// Fail-fast
List<String> list = new ArrayList<>(List.of("a", "b"));
for (String s : list) list.add("c"); // ConcurrentModificationException

// Fail-safe
List<String> safe = new CopyOnWriteArrayList<>(List.of("a", "b"));
for (String s : safe) safe.add("c"); // OK, iterates snapshot
```

---

---

## Advanced Concurrency

### 53. What is `StampedLock` and why is it better than `ReentrantReadWriteLock`?

**Answer:**
`StampedLock` (Java 8) provides three locking modes and supports **optimistic reads** without acquiring a full lock:

```java
StampedLock lock = new StampedLock();

// Optimistic read — no lock acquired
long stamp = lock.tryOptimisticRead();
double x = point.x, y = point.y;  // read values
if (!lock.validate(stamp)) {       // check if write happened
    stamp = lock.readLock();       // fall back to proper read lock
    try { x = point.x; y = point.y; }
    finally { lock.unlockRead(stamp); }
}

// Write lock
long writeStamp = lock.writeLock();
try { point.x = newX; point.y = newY; }
finally { lock.unlockWrite(writeStamp); }
```

**Advantage:** Optimistic read mode allows extremely high read throughput when writes are rare — no lock contention.

---

### 54. What is `Phaser`?

**Answer:**
`Phaser` is a flexible synchronization barrier that supports multiple phases, dynamic registration, and termination:

```java
Phaser phaser = new Phaser(3); // 3 parties

// Thread 1
doPhase1Work();
phaser.arriveAndAwaitAdvance(); // wait for all 3

doPhase2Work();
phaser.arriveAndAwaitAdvance(); // wait again

phaser.arriveAndDeregister(); // remove self

// Useful for iterative algorithms where threads sync after each round
```

vs `CyclicBarrier` — Phaser supports:
- Dynamic addition/removal of parties
- Multiple phases naturally
- Termination logic via `onAdvance()` override

---

### 55. What is a `Semaphore` in Java?

**Answer:**
`Semaphore` controls access to a shared resource by maintaining a set of permits:

```java
Semaphore pool = new Semaphore(5); // max 5 concurrent DB connections

void useConnection() throws InterruptedException {
    pool.acquire();     // wait if 0 permits available
    try {
        doDBWork();
    } finally {
        pool.release(); // return permit
    }
}
```

Fair semaphore (`Semaphore(n, true)`) grants permits in FIFO order — prevents starvation.

---

### 56. What is `TransferQueue` and `LinkedTransferQueue`?

**Answer:**
`TransferQueue` extends `BlockingQueue` with `transfer()` — producer blocks until consumer takes the element (synchronous handoff):

```java
TransferQueue<String> queue = new LinkedTransferQueue<>();

// Producer
queue.transfer("message"); // blocks until consumer takes it

// Consumer
String msg = queue.take(); // takes when available
```

Unlike regular queue where producer just adds — `transfer()` ensures the consumer has processed before producer proceeds.

---

## Java Memory Model Deep Dive

### 57. What are happens-before relationships?

**Answer:**
The Java Memory Model (JMM) defines what changes are visible to other threads via happens-before (HB) relationships:

| Action | Establishes HB |
|--------|---------------|
| `volatile` write | HB any subsequent `volatile` read of same variable |
| `synchronized` block exit | HB any subsequent `synchronized` block entry on same monitor |
| `Thread.start()` | HB any action in the started thread |
| Thread completion | HB return from `Thread.join()` |
| Static initializer | HB first use of the class |
| Constructor end | HB `start()` of a thread that was given the object |

Without HB: threads may see stale cached values.

---

### 58. What is false sharing and how do you prevent it?

**Answer:**
False sharing occurs when multiple threads update different variables that happen to share a **cache line** (64 bytes). Each update invalidates the entire cache line for all other CPUs — massive performance degradation.

```java
// False sharing — both values likely in same cache line
class Counters {
    long counter1; // same 64-byte cache line as counter2
    long counter2;
}

// Solution: pad to separate cache lines
@jdk.internal.vm.annotation.Contended  // Java 8+
class Counter {
    long value; // padded to its own cache line
}

// Or manual padding (before @Contended)
class PaddedCounter {
    long value;
    long p1, p2, p3, p4, p5, p6, p7; // 56 bytes of padding = 64 total
}
```

---

### 59. What is the `ForkJoinPool` and when do you use it?

**Answer:**
`ForkJoinPool` is designed for **divide-and-conquer** tasks. It uses work-stealing — idle threads steal tasks from busy threads' queues.

```java
class SumTask extends RecursiveTask<Long> {
    private final long[] array;
    private final int start, end;
    private static final int THRESHOLD = 1000;

    @Override
    protected Long compute() {
        if (end - start <= THRESHOLD) {
            long sum = 0;
            for (int i = start; i < end; i++) sum += array[i];
            return sum;
        }
        int mid = (start + end) / 2;
        SumTask left  = new SumTask(array, start, mid);
        SumTask right = new SumTask(array, mid, end);
        left.fork();            // submit left subtask
        long rightResult = right.compute();  // compute right in this thread
        long leftResult  = left.join();      // wait for left
        return leftResult + rightResult;
    }
}

long result = ForkJoinPool.commonPool().invoke(new SumTask(array, 0, array.length));
```

`parallelStream()` uses `ForkJoinPool.commonPool()` under the hood.

---

## Java Streams Advanced

### 60. What is a `Collector` and how do you create a custom one?

**Answer:**

```java
// Built-in: Collectors.groupingBy
Map<String, List<Order>> byStatus = orders.stream()
    .collect(Collectors.groupingBy(Order::getStatus));

// Built-in: Collectors.partitioningBy
Map<Boolean, List<Order>> partitioned = orders.stream()
    .collect(Collectors.partitioningBy(o -> o.getAmount().compareTo(BigDecimal.valueOf(100)) > 0));

// Custom Collector
Collector<String, StringBuilder, String> joining = Collector.of(
    StringBuilder::new,                         // supplier
    StringBuilder::append,                      // accumulator
    StringBuilder::append,                      // combiner (for parallel)
    StringBuilder::toString                     // finisher
);

String result = Stream.of("a","b","c").collect(joining); // "abc"
```

---

### 61. What is `Stream.parallel()` and what are its pitfalls?

**Answer:**

```java
// Convert sequential stream to parallel
long count = list.stream()
    .parallel()
    .filter(x -> x > 0)
    .count();
```

**Pitfalls:**
1. **Shared mutable state** — parallel streams must use stateless operations or concurrent data structures
2. **Overhead** — for small data, parallel splits cost more than they save
3. **Ordering** — `findFirst()` may not return the actual first element without `forEachOrdered()`
4. **Common pool** — shares `ForkJoinPool.commonPool()` — blocking I/O in parallel stream blocks other tasks

**Good for:** CPU-intensive operations on large collections (>10,000 elements).

---

### 62. What is `IntStream`, `LongStream`, `DoubleStream`?

**Answer:**
Primitive specializations avoid boxing overhead:

```java
// Stream<Integer> — boxes each int (slow for large ranges)
IntStream.range(0, 1_000_000).sum(); // no boxing — fast

// Convert between
IntStream ints = list.stream().mapToInt(String::length);
Stream<Integer> boxed = ints.boxed();

// Statistics
IntSummaryStatistics stats = list.stream().mapToInt(String::length).summaryStatistics();
stats.getMin(); stats.getMax(); stats.getAverage(); stats.getSum(); stats.getCount();
```

---

## Advanced Generics

### 63. What is type erasure and what can't you do because of it?

**Answer:**
Generic type parameters are erased at runtime — `List<String>` and `List<Integer>` are both plain `List` at runtime.

**Limitations due to type erasure:**

```java
List<String> strings = new ArrayList<>();

// Cannot do:
strings instanceof List<String>   // compile error — cannot check generic type at runtime
new T()                           // cannot instantiate type parameter directly
T.class                           // no such thing
new T[]                           // cannot create generic array

// Workarounds
Class<T> clazz                    // pass Class<T> as parameter
(T) list.get(0)                   // unchecked cast — only safe if you know the type
```

---

### 64. What is a `TypeToken` (Guava) and why is it used?

**Answer:**
`TypeToken` captures generic type information at runtime by exploiting the fact that anonymous subclasses retain type parameters in their bytecode:

```java
// Without TypeToken: can't get type of List<String> at runtime
Type type = new TypeToken<List<String>>() {}.getType();
// type = java.util.List<java.lang.String>

// Used with Gson for generic deserialization
List<User> users = gson.fromJson(json, new TypeToken<List<User>>(){}.getType());

// Jackson uses TypeReference
List<User> users = mapper.readValue(json, new TypeReference<List<User>>(){});
```

---

### 65. What is a bounded wildcard with `extends` vs `super` (PECS)?

**Answer:**
PECS: **Producer Extends, Consumer Super**

```java
// Producer: reads FROM the list — use ? extends T
void printAll(List<? extends Number> numbers) {
    numbers.forEach(System.out::println);   // read OK
    numbers.add(new Integer(1));            // COMPILE ERROR — unknown exact type
}

// Consumer: writes INTO the list — use ? super T
void addNumbers(List<? super Integer> list) {
    list.add(1); list.add(2); list.add(3);  // write OK
    Integer n = list.get(0);               // COMPILE ERROR — returns Object
}

// In practice:
// Source (producer) → ? extends T
// Destination (consumer) → ? super T
public static <T> void copy(List<? extends T> src, List<? super T> dst) {
    for (T item : src) dst.add(item);
}
```

---

## Java Features by Version

### 66. What is `Optional.or()` (Java 9)?

**Answer:**

```java
// Java 8 — no way to chain Optional fallbacks
Optional<User> user = find(id).orElse(findByEmail(email)); // always evaluates both!

// Java 9 — lazy alternative Optional
Optional<User> user = find(id)
    .or(() -> findByEmail(email))  // only evaluated if first is empty
    .or(() -> createGuest());
```

---

### 67. What is `Collectors.teeing()` (Java 12)?

**Answer:**
`teeing` collects into two collectors and merges the results:

```java
// Get both min and max in one stream pass
Stats stats = stream.collect(Collectors.teeing(
    Collectors.minBy(Comparator.naturalOrder()),
    Collectors.maxBy(Comparator.naturalOrder()),
    (min, max) -> new Stats(min.orElse(null), max.orElse(null))
));
```

---

### 68. What is sealed class / interface (Java 17)?

**Answer:**
Sealed classes restrict which classes can extend them — paired with pattern matching:

```java
public sealed interface Shape
    permits Circle, Rectangle, Triangle {}  // only these can implement

public record Circle(double radius) implements Shape {}
public record Rectangle(double w, double h) implements Shape {}
public record Triangle(double a, double b, double c) implements Shape {}

// Exhaustive pattern matching — no default needed
double area = switch (shape) {
    case Circle c      -> Math.PI * c.radius() * c.radius();
    case Rectangle r   -> r.w() * r.h();
    case Triangle t    -> /* Heron's formula */ ...; 
};
```

---

### 69. What is `record` serialization?

**Answer:**
Records implement `Serializable` — but serialization uses the canonical constructor (not field manipulation like regular classes):

```java
public record Point(int x, int y) implements Serializable {}

// Deserialization calls Point(int x, int y) constructor
// This means: compact constructor validations ARE applied during deserialization
public record Range(int min, int max) implements Serializable {
    Range { if (min > max) throw new IllegalArgumentException(); }
}
// Tampered stream with min > max will throw on deserialization!
```

---

### 70. What is JVM Flight Recorder (JFR)?

**Answer:**
JFR is a production-safe profiling tool built into the JVM. It records events (GC, thread activity, I/O, exceptions, allocations) with very low overhead (~1%).

```bash
# Start with JFR enabled
java -XX:StartFlightRecording=duration=60s,filename=recording.jfr -jar app.jar

# Or dynamically
jcmd <PID> JFR.start duration=60s filename=recording.jfr
jcmd <PID> JFR.dump filename=recording.jfr
```

Analyze with JDK Mission Control (JMC): shows flamegraph, heap allocation by class, GC pauses, hot methods.

---

## Testing in Java

### 71. What is JUnit 5 vs JUnit 4?

**Answer:**

| Feature | JUnit 4 | JUnit 5 |
|---------|---------|---------|
| Annotation | `@Test` (JUnit4) | `@Test` (JUnit Jupiter) |
| Lifecycle | `@Before/@After` | `@BeforeEach/@AfterEach` |
| Suite | `@RunWith` | `@ExtendWith` |
| Assertions | `Assert.assertEquals` | `Assertions.assertEquals` |
| Extensions | Rules | ExtensionContext |
| Parameterized | `@RunWith(Parameterized)` | `@ParameterizedTest` |
| Disabled | `@Ignore` | `@Disabled` |
| Tags | `@Category` | `@Tag` |
| Exception | `@Test(expected=...)` | `assertThrows()` |
| Dynamic tests | ❌ | `@TestFactory` |

---

### 72. How do you write parameterized tests in JUnit 5?

**Answer:**

```java
@ParameterizedTest
@ValueSource(strings = {"", " ", "\t"})
void isBlankReturnsTrueForBlankStrings(String input) {
    assertTrue(input.isBlank());
}

@ParameterizedTest
@CsvSource({"foo,3", "bar,3", "hello,5"})
void lengthTest(String input, int expected) {
    assertEquals(expected, input.length());
}

@ParameterizedTest
@MethodSource("provideStringsForIsBlank")
void isBlankReturnsTrueForBlankStrings(String input, boolean expected) {
    assertEquals(expected, input.isBlank());
}

static Stream<Arguments> provideStringsForIsBlank() {
    return Stream.of(
        Arguments.of("", true),
        Arguments.of("  ", true),
        Arguments.of("not blank", false)
    );
}
```

---

### 73. How do you use Mockito to stub and verify?

**Answer:**

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock OrderRepository repo;        // mock created
    @Mock EmailService emailService;

    @InjectMocks OrderService service; // mocks injected

    @Test
    void placeOrder_sent_email() {
        // Stub
        when(repo.save(any(Order.class))).thenReturn(savedOrder);

        // Act
        service.placeOrder(request);

        // Verify
        verify(emailService).sendConfirmation(eq(savedOrder.getId()), anyString());
        verify(repo, times(1)).save(any());
    }

    @Test
    void placeOrder_propagates_db_error() {
        when(repo.save(any())).thenThrow(new DataAccessException("DB down") {});
        assertThrows(ServiceException.class, () -> service.placeOrder(request));
    }
}
```

---

### 74. What is `@SpringBootTest` vs `@WebMvcTest` vs `@DataJpaTest`?

**Answer:**

| Annotation | Context loaded | Best for |
|-----------|---------------|----------|
| `@SpringBootTest` | Full application context | Integration tests |
| `@WebMvcTest(Controller.class)` | Controller + MVC layer only | Controller unit tests |
| `@DataJpaTest` | JPA layer + embedded DB | Repository tests |
| `@MockBean` | Replace a bean with mock | Isolate layer under test |
| `@TestConfiguration` | Additional test-specific beans | Custom test setup |

---

### 75. What is Testcontainers?

**Answer:**
Testcontainers provides real dependencies (PostgreSQL, Redis, Kafka) in Docker containers for integration tests:

```java
@Testcontainers
@SpringBootTest
class OrderRepositoryTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15")
        .withDatabaseName("testdb");

    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Test
    void saveAndFind() {
        Order saved = repo.save(new Order(...));
        assertThat(repo.findById(saved.getId())).isPresent();
    }
}
```

---

## Spring Framework Advanced

### 76. What is Spring's `@Transactional` propagation?

**Answer:**

| Propagation | Behavior |
|-------------|---------|
| `REQUIRED` (default) | Join existing transaction; create new if none |
| `REQUIRES_NEW` | Always create new; suspend existing |
| `SUPPORTS` | Join if exists; run non-transactionally if not |
| `MANDATORY` | Must have existing transaction; throw if none |
| `NEVER` | Must NOT have transaction; throw if exists |
| `NOT_SUPPORTED` | Suspend existing; run non-transactionally |
| `NESTED` | Savepoint within existing transaction |

---

### 77. What are Spring `@Transactional` isolation levels?

**Answer:**

| Isolation | Dirty Read | Non-Repeatable Read | Phantom Read |
|-----------|:---:|:---:|:---:|
| `DEFAULT` | DB default | DB default | DB default |
| `READ_UNCOMMITTED` | ✅ possible | ✅ possible | ✅ possible |
| `READ_COMMITTED` | ❌ prevented | ✅ possible | ✅ possible |
| `REPEATABLE_READ` | ❌ | ❌ prevented | ✅ possible |
| `SERIALIZABLE` | ❌ | ❌ | ❌ prevented |

---

### 78. What is Spring's `@Async`?

**Answer:**
`@Async` marks a method to run in a separate thread (using a task executor):

```java
@Service
public class NotificationService {
    @Async           // runs in thread pool, not caller's thread
    public CompletableFuture<Void> sendEmail(String to, String body) {
        emailClient.send(to, body);
        return CompletableFuture.completedFuture(null);
    }
}

// Config (required to enable @Async)
@Configuration
@EnableAsync
class AsyncConfig {
    @Bean
    Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        return executor;
    }
}
```

**Important:** `@Async` doesn't work when called within the same class (proxy limitation — same as `@Transactional`).

---

### 79. What is Spring's `@Scope`?

**Answer:**

| Scope | Lifecycle | Use Case |
|-------|---------|----------|
| `singleton` (default) | One instance per Spring context | Stateless services, repositories |
| `prototype` | New instance per `getBean()` call | Stateful beans |
| `request` | One per HTTP request (web) | Request-specific data |
| `session` | One per HTTP session (web) | User session data |
| `application` | One per ServletContext | Global web-app data |

---

### 80. What is `BeanFactoryPostProcessor` vs `BeanPostProcessor`?

**Answer:**

- `BeanFactoryPostProcessor` — runs **after bean definitions are loaded** but **before beans are instantiated**. Modifies bean definitions and metadata.
- `BeanPostProcessor` — runs **after each bean is instantiated**, before and after initialization (`@PostConstruct`). Can wrap the bean (e.g., proxy for AOP).

```java
// BeanFactoryPostProcessor — modify config before beans created
@Component
public class MyBFPP implements BeanFactoryPostProcessor {
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory f) {
        BeanDefinition bd = f.getBeanDefinition("myService");
        bd.getPropertyValues().add("timeout", "5000");
    }
}
```

---

## Code Traps Advanced

### 81. What is the `HashMap` resize behavior and why can it be expensive?

**Answer:**
`HashMap` resizes (doubles) when `size > capacity × loadFactor (0.75)`. Resizing rehashes all existing entries — O(n) operation.

**Best practice:** Initialize with expected capacity to avoid resizing:

```java
// If you know you'll have ~100 entries:
Map<String, String> map = new HashMap<>(128, 0.75f); // 128 > 100/0.75 ≈ 134 → next power of 2
// Or just
Map<String, String> map = new HashMap<>((int)(expectedSize / 0.75f) + 1);
```

---

### 82. What is the `equals`-`hashCode` contract and why does it matter for HashMap?

**Answer:**
The contract: if `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` must be `true`.

Violation causes `HashMap`/`HashSet` to lose keys:

```java
class BrokenKey {
    String value;
    BrokenKey(String v) { this.value = v; }
    @Override public boolean equals(Object o) { return o instanceof BrokenKey bk && value.equals(bk.value); }
    // hashCode NOT overridden → uses identity hashCode!
}

Map<BrokenKey, String> map = new HashMap<>();
BrokenKey k1 = new BrokenKey("hello");
map.put(k1, "world");
BrokenKey k2 = new BrokenKey("hello");
map.get(k2); // null! Different hashCode = different bucket despite equals returning true
```

Always override both `equals` and `hashCode` together.

---

### 83. What is `String.intern()` and when is it dangerous?

**Answer:**
`intern()` returns the canonical representation from the String pool — useful for memory deduplication of repeated strings:

```java
String a = new String("hello").intern(); // moves to pool
String b = "hello";                      // from pool
a == b; // true after intern
```

**Danger:** The pool (Metaspace in Java 8+) has limited memory — interning millions of unique strings causes `OutOfMemoryError`. Only intern a bounded set of strings (e.g., enum-like values).

---

### 84. What is `StackOverflowError` and what causes it?

**Answer:**
`StackOverflowError` occurs when the call stack exceeds its limit due to infinite (or too deep) recursion:

```java
int factorial(int n) {
    return n * factorial(n - 1); // missing base case!
}

void infiniteRecursion() {
    infiniteRecursion(); // stack fills with activation records
}
```

**Fix:** Add base case. For deep valid recursion, increase stack size (`-Xss4m`) or convert to iterative with explicit stack.

---

### 85. What is `ClassCastException` in generic collections?

**Answer:**
Generic types are erased — unsafe casts can cause CCE at point of use, not point of cast:

```java
@SuppressWarnings("unchecked")
List<String> strings = (List<String>) (Object) List.of(1, 2, 3); // no exception yet

String s = strings.get(0); // ClassCastException HERE — Integer cast to String
```

This is called "heap pollution" — detected through `@SuppressWarnings("unchecked")` presence.

---

## Advanced Stream Operations

### 86. What is `flatMap` vs `map` in streams?

**Answer:**

```java
// map — each element becomes one element
List<String> words = Stream.of("hello world", "foo bar")
    .map(s -> s.split(" "))  // gives Stream<String[]> — nested!
    .collect(...);

// flatMap — each element becomes a stream, all combined into one flat stream
List<String> words = Stream.of("hello world", "foo bar")
    .flatMap(s -> Arrays.stream(s.split(" "))) // gives Stream<String> — flat!
    .collect(Collectors.toList());
// [hello, world, foo, bar]
```

---

### 87. What is `Collectors.groupingBy()` with downstream collectors?

**Answer:**

```java
// Simple grouping
Map<String, List<Order>> byStatus = orders.stream()
    .collect(Collectors.groupingBy(Order::getStatus));

// Counting per group
Map<String, Long> countByStatus = orders.stream()
    .collect(Collectors.groupingBy(Order::getStatus, Collectors.counting()));

// Sum per group
Map<String, BigDecimal> totalByStatus = orders.stream()
    .collect(Collectors.groupingBy(Order::getStatus,
        Collectors.reducing(BigDecimal.ZERO, Order::getAmount, BigDecimal::add)));

// Nested grouping
Map<String, Map<String, List<Order>>> nested = orders.stream()
    .collect(Collectors.groupingBy(Order::getStatus,
        Collectors.groupingBy(Order::getRegion)));
```

---

### 88. What is `peek()` in streams and when is it misused?

**Answer:**
`peek()` is meant for **debugging** (inspecting elements without consuming them):

```java
// Correct use: debugging
list.stream()
    .peek(e -> log.debug("processing: {}", e))
    .filter(e -> e > 0)
    .peek(e -> log.debug("after filter: {}", e))
    .collect(Collectors.toList());

// WRONG: don't rely on peek for side effects
list.stream()
    .peek(e -> database.save(e))  // may not execute! stream is lazy
    .collect(Collectors.toList());
```

`peek()` is an intermediate operation — it only processes elements that are consumed by the terminal operation.

---

### 89. What is the difference between `anyMatch`, `allMatch`, and `noneMatch`?

**Answer:**

```java
List<Integer> nums = List.of(1, -2, 3, -4, 5);

// anyMatch: true if ANY element matches (short-circuits on first match)
nums.stream().anyMatch(n -> n < 0);  // true

// allMatch: true if ALL elements match (short-circuits on first non-match)
nums.stream().allMatch(n -> n > 0);  // false

// noneMatch: true if NO elements match (short-circuits on first match)
nums.stream().noneMatch(n -> n > 10); // true

// All are lazy — stop processing as soon as result is determined
```

---

### 90. What is `Comparable.compareTo()` vs `Comparator.compare()` contract?

**Answer:**

```java
// Comparable — natural ordering, built into the class
class Product implements Comparable<Product> {
    BigDecimal price;
    @Override
    public int compareTo(Product other) {
        return this.price.compareTo(other.price); // negative, 0, positive
    }
}

// Comparator — external, flexible ordering
Comparator<Product> byName = Comparator.comparing(Product::getName);
Comparator<Product> byPriceThenName = Comparator
    .comparingDouble(Product::getPrice)
    .thenComparing(Product::getName)
    .reversed();

// Sort
products.sort(byPriceThenName);
TreeMap<Product, String> map = new TreeMap<>(byPriceThenName);
```

**Contract:** `compareTo` must be consistent with `equals` for `TreeMap`/`TreeSet` to work correctly.

---

## Design Principles

### 91. What are the SOLID principles?

**Answer:**

| Principle | Description | Java Example |
|-----------|-------------|-------------|
| **S**ingle Responsibility | A class does one thing | `UserService` handles users, not emails |
| **O**pen/Closed | Open for extension, closed for modification | Add new payment via new class, not `if-else` |
| **L**iskov Substitution | Subtypes substitutable for base types | `Rectangle` and `Square` example |
| **I**nterface Segregation | Many specific interfaces > one fat interface | `Readable` + `Writable` vs `FileHandler` |
| **D**ependency Inversion | Depend on abstractions, not concretions | Inject `UserRepository` interface, not `PostgresUserRepository` |

---

### 92. What is DRY, KISS, YAGNI?

**Answer:**

- **DRY (Don't Repeat Yourself)** — extract duplicated logic into shared methods/classes
- **KISS (Keep It Simple, Stupid)** — favor simplest solution that works; avoid over-engineering
- **YAGNI (You Aren't Gonna Need It)** — don't add functionality until it's actually needed

---

### 93. What is the Law of Demeter?

**Answer:**
The Law of Demeter (Principle of Least Knowledge) says a method should only call methods on:
1. Itself
2. Objects passed as arguments
3. Objects it creates
4. Direct component objects

```java
// Violation — "train wreck"
customer.getAddress().getCity().getPostalCode().getValue()

// Better — ask the object directly
customer.getPostalCode()
```

Reduces coupling — a change in the chain doesn't break callers.

---

### 94. What is defensive copying and when is it necessary?

**Answer:**
Defensive copying prevents callers from mutating shared mutable objects:

```java
public class Period {
    private final Date start;
    private final Date end;

    // BAD — stores reference; caller can mutate via their Date object
    public Period(Date start, Date end) {
        this.start = start;
        this.end = end;
    }

    // GOOD — defensive copy in constructor
    public Period(Date start, Date end) {
        this.start = new Date(start.getTime()); // copy
        this.end   = new Date(end.getTime());   // copy
    }

    // GOOD — defensive copy in getter too
    public Date getStart() { return new Date(start.getTime()); }
}
```

With `record` and `List.copyOf` for collections — immutability is easier in modern Java.

---

### 95. What is method overloading resolution in Java?

**Answer:**
Java resolves overloaded methods at compile time using: most specific matching method.

```java
void print(Object o)  { System.out.println("Object"); }
void print(String s)  { System.out.println("String"); }
void print(Integer i) { System.out.println("Integer"); }

Object  o = "hello"; print(o); // "Object" — compile-time type is Object!
String  s = "hello"; print(s); // "String"
Integer i = 42;      print(i); // "Integer"
```

**Trap:** Overloading does NOT use the runtime type (that's overriding). Overloading is resolved at compile time.

---
