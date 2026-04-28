# Java Interview Questions — Beginner

---

## Basics

### 1. What is Java and what are its key features?

**Answer:**
Java is a **statically typed, object-oriented, compiled-then-interpreted language** that runs on the JVM (Java Virtual Machine). Key features:

- **Platform independence** — "Write Once, Run Anywhere" via bytecode and the JVM
- **Object-oriented** — everything is organized around classes and objects
- **Automatic memory management** — garbage collection
- **Strong type system** — type errors caught at compile time
- **Rich standard library** — `java.util`, `java.io`, `java.util.concurrent`
- **Multithreading support** — built-in via `java.lang.Thread` and `java.util.concurrent`

---

### 2. What is the difference between JDK, JRE, and JVM?

**Answer:**

| Component | Full Form | Purpose |
|-----------|-----------|---------|
| **JVM** | Java Virtual Machine | Executes Java bytecode; platform-specific |
| **JRE** | Java Runtime Environment | JVM + standard libraries; needed to *run* Java apps |
| **JDK** | Java Development Kit | JRE + compiler (`javac`) + tools; needed to *develop* Java apps |

```
JDK ⊃ JRE ⊃ JVM
```

---

### 3. What is the difference between `==` and `.equals()`?

**Answer:**

- `==` compares **references** (memory addresses) for objects, or **values** for primitives
- `.equals()` compares **content/value** of objects (if properly overridden)

```java
String a = new String("hello");
String b = new String("hello");

System.out.println(a == b);       // false (different objects)
System.out.println(a.equals(b));  // true  (same content)
```

Always use `.equals()` to compare `String` and other objects.

---

### 4. What are the primitive data types in Java?

**Answer:**

| Type | Size | Default | Range |
|------|------|---------|-------|
| `byte` | 1 byte | 0 | -128 to 127 |
| `short` | 2 bytes | 0 | -32,768 to 32,767 |
| `int` | 4 bytes | 0 | -2^31 to 2^31-1 |
| `long` | 8 bytes | 0L | -2^63 to 2^63-1 |
| `float` | 4 bytes | 0.0f | ~7 decimal digits |
| `double` | 8 bytes | 0.0d | ~15 decimal digits |
| `char` | 2 bytes | '\u0000' | 0 to 65,535 (Unicode) |
| `boolean` | 1 bit | false | true / false |

---

### 5. What is autoboxing and unboxing?

**Answer:**
**Autoboxing** is the automatic conversion of a primitive to its wrapper class object. **Unboxing** is the reverse.

```java
// Autoboxing
int x = 42;
Integer boxed = x;        // auto-boxed to Integer

// Unboxing
Integer obj = Integer.valueOf(10);
int y = obj;              // auto-unboxed to int
```

Be careful: unboxing a `null` wrapper causes a `NullPointerException`.

---

## Object-Oriented Programming

### 6. What are the four pillars of OOP?

**Answer:**

| Pillar | Description |
|--------|-------------|
| **Encapsulation** | Bundling data (fields) and behavior (methods) together; hiding internal state with access modifiers |
| **Inheritance** | A class acquires properties and behavior of another class via `extends` |
| **Polymorphism** | One interface, multiple implementations — method overriding and overloading |
| **Abstraction** | Hiding implementation details; exposing only what is necessary via interfaces and abstract classes |

---

### 7. What is the difference between an abstract class and an interface?

**Answer:**

| Feature | Abstract Class | Interface |
|---------|---------------|-----------|
| Instantiation | Cannot instantiate | Cannot instantiate |
| Methods | Can have abstract and concrete methods | Abstract by default; `default`/`static` methods allowed (Java 8+) |
| Fields | Can have instance fields | Only `public static final` constants |
| Inheritance | `extends` (single) | `implements` (multiple) |
| Constructor | Yes | No |
| Use case | Shared base with some implementation | Define a contract/capability |

---

### 8. What is method overloading vs method overriding?

**Answer:**

**Overloading** — same method name, different parameter signatures, in the same class:

```java
void print(int x) {}
void print(String s) {}
void print(int x, int y) {}
```

**Overriding** — subclass provides its own implementation of a parent class method:

```java
class Animal { void speak() { System.out.println("..."); } }
class Dog extends Animal {
    @Override void speak() { System.out.println("Woof"); }
}
```

Key difference: overloading is resolved at **compile time** (static polymorphism); overriding is resolved at **runtime** (dynamic polymorphism).

---

### 9. What is the `final` keyword?

**Answer:**

- `final` **variable** — value cannot be changed after assignment (effectively a constant)
- `final` **method** — cannot be overridden in subclasses
- `final` **class** — cannot be subclassed (e.g., `String`, `Integer`)

```java
final int MAX = 100;
final class ImmutableClass {}
```

---

### 10. What is the `static` keyword?

**Answer:**
`static` members belong to the **class**, not to any instance.

- `static` **field** — shared across all instances
- `static` **method** — callable without creating an object
- `static` **block** — runs once when the class is loaded
- `static` **nested class** — does not hold a reference to the outer class instance

```java
class Counter {
    static int count = 0;
    Counter() { count++; }
    static int getCount() { return count; }
}
```

---

### 11. What is the difference between `this` and `super`?

**Answer:**

- `this` refers to the **current instance** of the class
- `super` refers to the **parent class** — used to call parent constructors or methods

```java
class Animal {
    String name;
    Animal(String name) { this.name = name; }
    void speak() { System.out.println("..."); }
}

class Dog extends Animal {
    Dog(String name) {
        super(name);           // parent constructor
    }
    @Override void speak() {
        super.speak();         // parent method
        System.out.println("Woof");
    }
}
```

---

### 12. What is a constructor? Can a constructor be private?

**Answer:**
A constructor is a special method called when an object is created. It has the same name as the class and no return type.

Yes, a constructor can be `private` — this is used in the **Singleton** pattern to prevent external instantiation.

```java
class Singleton {
    private static Singleton instance;
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) instance = new Singleton();
        return instance;
    }
}
```

---

### 13. What is the difference between `String`, `StringBuilder`, and `StringBuffer`?

**Answer:**

| | `String` | `StringBuilder` | `StringBuffer` |
|--|---------|----------------|---------------|
| Mutability | Immutable | Mutable | Mutable |
| Thread-safe | Yes (immutable) | No | Yes (synchronized) |
| Performance | Slowest for concat | Fastest | Slightly slower than `StringBuilder` |
| Use case | Fixed text, map keys | Single-threaded string building | Multi-threaded string building |

```java
StringBuilder sb = new StringBuilder();
sb.append("Hello").append(", ").append("World");
String result = sb.toString();
```

---

### 14. Why is `String` immutable in Java?

**Answer:**
`String` is immutable because:

1. **String pool** — identical literals share the same object; mutability would break this
2. **Thread safety** — immutable objects are inherently thread-safe
3. **Hashcode caching** — `String` caches its hash code; mutation would invalidate it
4. **Security** — class names, file paths, and network URLs used as strings cannot be tampered with

---

### 15. What is the String pool?

**Answer:**
The String pool (intern pool) is a special area in the JVM heap where string literals are cached. When you create a string literal, Java checks the pool first:

```java
String a = "hello";  // stored in pool
String b = "hello";  // returns same pooled object
System.out.println(a == b); // true — same reference

String c = new String("hello"); // forces new heap object, bypasses pool
System.out.println(a == c);     // false
```

---

## Collections

### 16. What is the Java Collections Framework?

**Answer:**
A unified architecture for storing and manipulating groups of objects. Key interfaces:

```
Iterable
  └── Collection
        ├── List     → ArrayList, LinkedList, Vector
        ├── Set      → HashSet, LinkedHashSet, TreeSet
        └── Queue    → PriorityQueue, ArrayDeque
Map         → HashMap, LinkedHashMap, TreeMap, Hashtable
```

---

### 17. What is the difference between `ArrayList` and `LinkedList`?

**Answer:**

| | `ArrayList` | `LinkedList` |
|--|------------|-------------|
| Structure | Dynamic array | Doubly linked list |
| Random access `get(i)` | O(1) | O(n) |
| Insert/delete at middle | O(n) | O(1) (with iterator) |
| Memory | Less (no node overhead) | More (each node has two pointers) |
| Best for | Read-heavy workloads | Frequent insert/delete at ends |

---

### 18. What is the difference between `HashMap` and `Hashtable`?

**Answer:**

| | `HashMap` | `Hashtable` |
|--|----------|------------|
| Thread-safe | No | Yes (synchronized) |
| Null keys/values | Allows one null key, multiple null values | Does not allow null |
| Performance | Faster | Slower |
| Iteration | `Iterator` (fail-fast) | `Enumeration` |

Prefer `ConcurrentHashMap` over `Hashtable` for thread-safe operations in modern code.

---

### 19. What is the difference between `HashSet`, `LinkedHashSet`, and `TreeSet`?

**Answer:**

| | `HashSet` | `LinkedHashSet` | `TreeSet` |
|--|----------|----------------|----------|
| Order | No order | Insertion order | Sorted (natural or `Comparator`) |
| Performance | O(1) avg | O(1) avg | O(log n) |
| Null allowed | Yes (one) | Yes (one) | No (throws NPE) |

---

### 20. What is the difference between `Iterator` and `ListIterator`?

**Answer:**

- `Iterator` — traverses any `Collection` in **forward** direction only; supports `remove()`
- `ListIterator` — only for `List`; traverses **forward and backward**; supports `add()`, `set()`, `remove()`

```java
ListIterator<String> it = list.listIterator(list.size()); // start from end
while (it.hasPrevious()) {
    System.out.println(it.previous());
}
```

---

### 21. What is the difference between `Comparable` and `Comparator`?

**Answer:**

- `Comparable` — natural ordering; implemented inside the class itself (`compareTo`)
- `Comparator` — external ordering; implemented separately; can define multiple sort orders

```java
// Comparable (inside class)
class Employee implements Comparable<Employee> {
    @Override public int compareTo(Employee o) { return this.name.compareTo(o.name); }
}

// Comparator (external)
Comparator<Employee> bySalary = (a, b) -> Double.compare(a.salary, b.salary);
employees.sort(bySalary);
```

---

## Exception Handling

### 22. What is the exception hierarchy in Java?

**Answer:**

```
Throwable
├── Error              (JVM errors — OutOfMemoryError, StackOverflowError)
└── Exception
      ├── RuntimeException    (Unchecked — NullPointerException, ArrayIndexOutOfBoundsException)
      └── IOException, etc.   (Checked — must be declared or caught)
```

---

### 23. What is the difference between checked and unchecked exceptions?

**Answer:**

| | Checked | Unchecked |
|--|---------|----------|
| Extends | `Exception` (not `RuntimeException`) | `RuntimeException` |
| Compiler enforces | Yes — must catch or declare `throws` | No |
| Examples | `IOException`, `SQLException` | `NullPointerException`, `IllegalArgumentException` |
| Represents | Recoverable external failures | Programming bugs |

---

### 24. What is the purpose of `finally`?

**Answer:**
The `finally` block always executes, regardless of whether an exception was thrown or caught. Used for guaranteed cleanup.

```java
Connection conn = null;
try {
    conn = getConnection();
    // use connection
} catch (SQLException e) {
    log.error("DB error", e);
} finally {
    if (conn != null) conn.close(); // always runs
}
```

`finally` does NOT execute only if `System.exit()` is called or the JVM crashes.

---

### 25. What is try-with-resources?

**Answer:**
A cleaner way to manage resources that implement `AutoCloseable`. The resource is automatically closed at the end of the `try` block.

```java
try (BufferedReader br = new BufferedReader(new FileReader("file.txt"))) {
    String line = br.readLine();
} // br.close() is called automatically
```

Preferred over manual `finally` blocks for resource management.

---

### 26. What is the difference between `throw` and `throws`?

**Answer:**

- `throw` — used inside a method to explicitly throw an exception instance
- `throws` — used in a method signature to declare that the method may throw a checked exception

```java
void validate(int age) throws IllegalArgumentException {
    if (age < 0) throw new IllegalArgumentException("Age cannot be negative");
}
```

---

## Java 8+ Features

### 27. What is a lambda expression?

**Answer:**
A lambda is a concise syntax for implementing a **functional interface** (an interface with exactly one abstract method).

```java
// Before Java 8
Runnable r = new Runnable() {
    @Override public void run() { System.out.println("Running"); }
};

// Lambda
Runnable r = () -> System.out.println("Running");

// With parameters
Comparator<String> c = (a, b) -> a.compareTo(b);
```

---

### 28. What is a functional interface?

**Answer:**
An interface with exactly one abstract method. Annotate with `@FunctionalInterface` to enforce this at compile time.

Common built-in functional interfaces in `java.util.function`:

| Interface | Method | Use |
|-----------|--------|-----|
| `Predicate<T>` | `test(T t)` | Returns boolean |
| `Function<T,R>` | `apply(T t)` | Transforms T → R |
| `Consumer<T>` | `accept(T t)` | Consumes, no return |
| `Supplier<T>` | `get()` | Produces T, no input |
| `BiFunction<T,U,R>` | `apply(T,U)` | Two inputs, one output |

---

### 29. What is the Stream API?

**Answer:**
Streams provide a declarative way to process collections using a pipeline of operations.

```java
List<String> names = List.of("Alice", "Bob", "Charlie", "Anna");

List<String> result = names.stream()
    .filter(n -> n.startsWith("A"))    // intermediate
    .map(String::toUpperCase)          // intermediate
    .sorted()                          // intermediate
    .collect(Collectors.toList());     // terminal
```

Streams are lazy — intermediate operations run only when a terminal operation is called.

---

### 30. What is `Optional` and why is it used?

**Answer:**
`Optional<T>` is a container object that may or may not hold a value. It forces callers to handle the absent case and eliminates `NullPointerException`.

```java
Optional<User> user = userRepo.findById(id);

// Safe access
user.ifPresent(u -> sendEmail(u.getEmail()));

// With default
String name = user.map(User::getName).orElse("Anonymous");

// Throw if absent
User u = user.orElseThrow(() -> new UserNotFoundException(id));
```

---

### 31. What is a `default` method in an interface?

**Answer:**
Java 8 introduced `default` methods — interface methods with a concrete implementation. They allow adding new methods to interfaces without breaking existing implementing classes.

```java
interface Greeter {
    void greet(String name);

    default void greetAll(List<String> names) {
        names.forEach(this::greet);
    }
}
```

---

### 32. What is the difference between `map()` and `flatMap()` in streams?

**Answer:**

- `map()` — transforms each element into **one** result (1:1)
- `flatMap()` — transforms each element into **zero or more** results and flattens the result (1:N)

```java
// map: List<String> → List<Integer>
List<Integer> lengths = names.stream().map(String::length).collect(toList());

// flatMap: List<List<String>> → List<String>
List<List<String>> nested = List.of(List.of("a","b"), List.of("c","d"));
List<String> flat = nested.stream().flatMap(Collection::stream).collect(toList());
```

---

## Multithreading Basics

### 33. What are the ways to create a thread in Java?

**Answer:**

**1. Extend `Thread`:**
```java
class MyThread extends Thread {
    @Override public void run() { System.out.println("Running"); }
}
new MyThread().start();
```

**2. Implement `Runnable`:**
```java
Thread t = new Thread(() -> System.out.println("Running"));
t.start();
```

**3. Use `ExecutorService` (preferred for production):**
```java
ExecutorService executor = Executors.newFixedThreadPool(4);
executor.submit(() -> System.out.println("Running"));
executor.shutdown();
```

---

### 34. What is the difference between `start()` and `run()`?

**Answer:**

- `start()` — creates a **new thread** and calls `run()` in that thread
- `run()` — executes in the **calling thread** (no new thread is created)

Calling `run()` directly is a common beginner mistake — it defeats the purpose of multithreading.

---

### 35. What is the `synchronized` keyword?

**Answer:**
`synchronized` ensures that only one thread executes a block or method at a time, preventing race conditions on shared state.

```java
class Counter {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }
}
```

Can also be used as a block on a specific object monitor:

```java
synchronized (this) {
    count++;
}
```

---

### 36. What is `volatile`?

**Answer:**
`volatile` ensures that reads and writes to a variable are always done from/to **main memory**, not a thread-local CPU cache. It guarantees **visibility** but not **atomicity**.

```java
volatile boolean running = true;

// Another thread can stop the loop
public void stop() { running = false; }
```

Use `volatile` for simple flags. For compound operations (e.g., `count++`), use `AtomicInteger` or `synchronized`.

---

## JVM Internals

### 37. What is the JVM memory structure?

**Answer:**

| Area | Content |
|------|---------|
| **Heap** | Objects and class instances; managed by GC |
| **Stack** | Method frames, local variables, operand stack (one per thread) |
| **Method Area / Metaspace** | Class metadata, static fields, constants |
| **PC Register** | Current instruction pointer (one per thread) |
| **Native Method Stack** | State for native (C/C++) method calls |

---

### 38. What is garbage collection in Java?

**Answer:**
Garbage collection automatically reclaims heap memory occupied by objects that are no longer reachable. Java uses a **generational GC**:

- **Young Generation** (Eden + Survivor) — new objects; collected frequently (Minor GC)
- **Old Generation (Tenured)** — long-lived objects; collected less often (Major/Full GC)
- **Metaspace** — class metadata (not GC'd unless classloaders are unloaded)

Common GC algorithms: Serial, Parallel, G1 (default since Java 9), ZGC, Shenandoah.

---

### 39. What is the difference between stack and heap memory?

**Answer:**

| | Stack | Heap |
|--|-------|------|
| Stores | Primitives, method frames, object references | Objects, arrays |
| Size | Smaller, fixed per thread | Larger, shared |
| Management | Automatic (LIFO) | GC managed |
| Access | Faster | Slower |
| Error on overflow | `StackOverflowError` | `OutOfMemoryError` |

---

### 40. What is class loading in Java?

**Answer:**
Class loading is the process of reading a `.class` file and loading its definition into the JVM. It happens in three phases:

1. **Loading** — find and read the `.class` file
2. **Linking** — verify bytecode, prepare memory, resolve symbolic references
3. **Initialization** — run static initializers and assign static field values

Class loaders: **Bootstrap** (JDK core) → **Extension/Platform** → **Application** → Custom loaders.

---

## Access Modifiers & Keywords

### 41. What are the access modifiers in Java?

**Answer:**

| Modifier | Same Class | Same Package | Subclass | Everywhere |
|----------|-----------|-------------|---------|-----------|
| `private` | ✅ | ❌ | ❌ | ❌ |
| (default) | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

---

### 42. What is the difference between `instanceof` and casting?

**Answer:**

`instanceof` checks if an object is of a given type before casting, preventing `ClassCastException`:

```java
Object obj = "hello";

if (obj instanceof String s) {   // pattern matching (Java 16+)
    System.out.println(s.length());
}
```

Always check with `instanceof` before downcasting.

---

### 43. What is an enum in Java?

**Answer:**
An `enum` is a special class representing a fixed set of constants.

```java
public enum Status {
    PENDING, ACTIVE, INACTIVE;

    public boolean isActive() { return this == ACTIVE; }
}

Status s = Status.ACTIVE;
if (s.isActive()) { /* ... */ }
```

Enums can have fields, methods, and constructors. They are implicitly `final` and `static`.

---

## Miscellaneous

### 44. What is the difference between `==` for primitives vs objects?

**Answer:**
For primitives, `==` compares values. For objects, `==` compares references (memory addresses).

Integer caching trap:
```java
Integer a = 127;
Integer b = 127;
System.out.println(a == b); // true (cached)

Integer c = 128;
Integer d = 128;
System.out.println(c == d); // false (not cached — new objects)
```

Java caches `Integer` values from -128 to 127. Always use `.equals()` for object comparison.

---

### 45. What is the `hashCode()` contract?

**Answer:**
Two rules:

1. If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` **must** be true
2. The reverse is not required — two unequal objects may share a hash code (collision)

Always override both `equals()` and `hashCode()` together. Use `Objects.hash(field1, field2, ...)`.

```java
@Override public boolean equals(Object o) { /* ... */ }
@Override public int hashCode() { return Objects.hash(id, name); }
```

---

### 46. What is serialization?

**Answer:**
Serialization converts a Java object into a byte stream (for storage or transmission). Deserialization is the reverse.

```java
class User implements Serializable {
    private static final long serialVersionUID = 1L;
    String name;
    transient String password; // excluded from serialization
}
```

`transient` fields are skipped during serialization. `serialVersionUID` identifies the class version.

---

### 47. What is the difference between deep copy and shallow copy?

**Answer:**

- **Shallow copy** — copies the object; fields that are references still point to the same objects
- **Deep copy** — copies the object and recursively copies all referenced objects

```java
// Shallow — using clone()
User copy = (User) original.clone();

// Deep — manually copy nested objects
User copy = new User(original.getName(), new Address(original.getAddress()));
```

---

### 48. What is `varargs` in Java?

**Answer:**
`varargs` allows a method to accept a variable number of arguments of the same type.

```java
void log(String format, Object... args) {
    System.out.printf(format, args);
}

log("Hello %s, you are %d years old", "Alice", 30);
```

A `varargs` parameter must be the last parameter and there can only be one.

---

### 49. What is the difference between `Array` and `ArrayList`?

**Answer:**

| | `Array` | `ArrayList` |
|--|---------|------------|
| Size | Fixed at creation | Dynamic |
| Type | Primitives and objects | Objects only (use wrappers for primitives) |
| Performance | Faster (no overhead) | Slightly slower |
| Methods | None (only `.length`) | Rich API (`add`, `remove`, `sort`, etc.) |

---

### 50. What is the purpose of the `transient` keyword?

**Answer:**
`transient` marks a field to be skipped during serialization. Use it for sensitive data (passwords), derived values, or non-serializable objects.

```java
class Session implements Serializable {
    String userId;
    transient String authToken; // not serialized
}
```

---

### 51. What is a marker interface?

**Answer:**
A marker interface is an empty interface with no methods. It acts as a tag or signal to the JVM or framework.

Examples:
- `Serializable` — marks class as serializable
- `Cloneable` — marks class as supporting `clone()`
- `Remote` — marks class as a remote object (RMI)

Since Java 5, **annotations** (`@Override`, `@Deprecated`) are the preferred alternative to marker interfaces.

---

### 52. What is the difference between `break` and `continue`?

**Answer:**

- `break` — exits the loop entirely
- `continue` — skips the current iteration and moves to the next

```java
for (int i = 0; i < 10; i++) {
    if (i == 5) break;    // stops at 5
    if (i % 2 == 0) continue; // skips even numbers
    System.out.println(i);
}
// prints: 1, 3
```

---

### 53. What is a nested class vs an inner class?

**Answer:**

- **Static nested class** — declared `static` inside a class; no reference to the outer class instance; can be instantiated independently
- **Inner class** — non-static; holds an implicit reference to the outer class instance; can access outer class members

```java
class Outer {
    static class StaticNested { }  // no outer reference
    class Inner { }                // holds reference to Outer.this
}

Outer.StaticNested sn = new Outer.StaticNested(); // no outer needed
Outer.Inner inner = new Outer().new Inner();       // outer needed
```

---

---

## Java Version History

### 54. What are the key features introduced in each Java LTS version?

**Answer:**

| Feature | Java 8 (2014) | Java 11 (2018) | Java 17 (2021) | Java 21 (2023) |
|---------|:---:|:---:|:---:|:---:|
| **Lambda & Streams** | ✅ | ✅ | ✅ | ✅ |
| **Optional** | ✅ | `or()`, `ifPresentOrElse()` | ✅ | ✅ |
| **Default interface methods** | ✅ | ✅ | ✅ | ✅ |
| **var (local type inference)** | ❌ | ✅ (local vars only) | ✅ | ✅ |
| **var in lambda params** | ❌ | ✅ | ✅ | ✅ |
| **HTTP Client (standard)** | ❌ | ✅ (HTTP/2, async) | ✅ | ✅ |
| **String methods** (`strip`, `isBlank`, `lines`, `repeat`) | ❌ | ✅ | ✅ | ✅ |
| **Text Blocks** | ❌ | ❌ (preview 12/13) | ✅ (stable) | ✅ |
| **Records** | ❌ | ❌ (preview 14/15) | ✅ (stable) | ✅ |
| **Sealed Classes** | ❌ | ❌ | ✅ (stable) | ✅ |
| **Pattern matching `instanceof`** | ❌ | ❌ (preview 14/15) | ✅ (stable) | ✅ |
| **Switch expressions** | ❌ | ❌ (preview 12-13) | ✅ | ✅ |
| **Virtual Threads (Project Loom)** | ❌ | ❌ | ❌ | ✅ (stable) |
| **Sequenced Collections** | ❌ | ❌ | ❌ | ✅ |
| **Pattern matching for switch** | ❌ | ❌ | ❌ | ✅ (stable) |
| **Unnamed classes** | ❌ | ❌ | ❌ | Preview |
| **G1GC default** | ❌ | ✅ | ✅ | ✅ |
| **ZGC** | ❌ | ❌ (experimental) | ✅ (production) | ✅ (generational) |

---

### 55. What are Virtual Threads (Java 21)?

**Answer:**
Virtual threads are lightweight threads managed by the JVM instead of the OS. Millions can run simultaneously without the overhead of OS threads.

```java
// Traditional OS thread (expensive — blocks OS thread on I/O)
Thread t = new Thread(() -> { callDatabase(); });

// Virtual thread (cheap — JVM suspends and reuses carrier thread on I/O)
Thread vt = Thread.ofVirtual().start(() -> { callDatabase(); });

// With ExecutorService
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) { // millions of virtual threads!
        executor.submit(() -> handleRequest());
    }
}
```

**Key benefits:**
- Write simple blocking code (no callback hell)
- JVM transparently unmounts virtual thread from carrier OS thread when it blocks on I/O
- Replaces reactive programming for most I/O-bound workloads

---

### 56. What are Sequenced Collections (Java 21)?

**Answer:**
Java 21 introduced three new interfaces with `getFirst()`, `getLast()`, `addFirst()`, `addLast()`, `reversed()`:

```java
interface SequencedCollection<E> extends Collection<E> {
    E getFirst(); E getLast();
    void addFirst(E e); void addLast(E e);
    SequencedCollection<E> reversed();
}

// Now consistent across all ordered collections
LinkedList<String> list = new LinkedList<>(List.of("a","b","c"));
list.getFirst(); // "a" — was: list.get(0) or list.peek()
list.getLast();  // "c" — was: list.get(list.size()-1) or list.peekLast()

LinkedHashSet<String> set = new LinkedHashSet<>();
set.addFirst("x"); // new!
```

---

### 57. What are the new String methods in Java 11+?

**Answer:**

```java
// Java 11
"  hello  ".strip()           // "hello" (Unicode-aware, vs trim())
"  hello  ".stripLeading()    // "hello  "
"  hello  ".stripTrailing()   // "  hello"
"".isBlank()                  // true (whitespace-only)
"a\nb\nc".lines()             // Stream.of("a","b","c")
"ha".repeat(3)                // "hahaha"

// Java 12
"hello".indent(4)             // "    hello\n" (adds indentation)

// Java 15
String s = """
    hello
    world
    """;                      // Text block (stable in Java 15)

// Java 17
"hello".formatted("world")   // Like String.format but as instance method
```

---

### 58. What is the new switch expression syntax (Java 14+)?

**Answer:**

```java
// Old switch statement (fall-through, verbose)
String result;
switch (day) {
    case MONDAY: case TUESDAY: case WEDNESDAY: case THURSDAY: case FRIDAY:
        result = "Weekday"; break;
    case SATURDAY: case SUNDAY:
        result = "Weekend"; break;
    default: throw new IllegalArgumentException();
}

// New switch expression (Java 14)
String result = switch (day) {
    case MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY -> "Weekday";
    case SATURDAY, SUNDAY -> "Weekend";
};

// With yield for multi-statement arms
int numLetters = switch (day) {
    case MONDAY, FRIDAY, SUNDAY -> 6;
    case TUESDAY -> 7;
    default -> {
        String name = day.toString();
        yield name.length();   // yield returns from switch expression
    }
};
```

---

### 59. What is pattern matching for `instanceof` (Java 16)?

**Answer:**
Eliminates the explicit cast after `instanceof` check:

```java
// Old (verbose and error-prone)
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// New (Java 16+)
if (obj instanceof String s) {   // s is bound only in true branch
    System.out.println(s.length());
}

// In switch (Java 21)
String result = switch (obj) {
    case Integer i -> "int: " + i;
    case String s when s.isBlank() -> "blank string";
    case String s -> "string: " + s;
    case null -> "null";
    default -> "other";
};
```

---

## String Deep Dive

### 60. What is `String.format()` vs `StringBuilder` performance?

**Answer:**

```java
// String.format (readable but slower — uses reflection internally)
String msg = String.format("Hello %s, you are %d years old", name, age);

// StringBuilder (fastest for loops)
StringBuilder sb = new StringBuilder();
for (String s : list) { sb.append(s).append(","); }
String result = sb.toString();

// String concatenation with + (Java compiler optimizes single-line to StringBuilder)
String a = "hello" + " " + "world"; // compiled to StringBuilder

// BUT in a loop, + creates new String each iteration — DON'T do:
String result = "";
for (String s : list) result += s; // O(n²) — use StringBuilder!
```

---

### 61. What is `String.chars()` and `String.codePoints()`?

**Answer:**

```java
"hello".chars()        // IntStream of char values
       .filter(c -> c == 'l')
       .count();       // 2

"hello".codePoints()   // IntStream of Unicode code points
       .mapToObj(cp -> String.valueOf((char) cp))
       .collect(Collectors.joining());  // "hello"
```

---

### 62. What is `StringJoiner`?

**Answer:**

```java
StringJoiner sj = new StringJoiner(", ", "[", "]");
sj.add("a"); sj.add("b"); sj.add("c");
sj.toString(); // "[a, b, c]"

// Equivalent with streams
String joined = Stream.of("a","b","c")
    .collect(Collectors.joining(", ", "[", "]")); // "[a, b, c]"
```

---

## Collections Deep Dive

### 63. What is the difference between `Collections.unmodifiableList()` and `List.of()`?

**Answer:**

```java
List<String> mutable = new ArrayList<>(List.of("a","b","c"));

// unmodifiableList — view of underlying list; underlying can still change
List<String> view = Collections.unmodifiableList(mutable);
mutable.add("d");     // works
view.add("d");        // UnsupportedOperationException
view.get(3);          // "d" — reflects underlying change!

// List.of() — truly immutable, doesn't reflect changes, no nulls
List<String> immutable = List.of("a","b","c");
immutable.add("d");   // UnsupportedOperationException
```

---

### 64. What is `Map.entry()`, `Map.of()`, and `Map.copyOf()`?

**Answer:**

```java
// Immutable map (Java 9+, up to 10 entries)
Map<String, Integer> map = Map.of("a", 1, "b", 2, "c", 3);

// More than 10 entries: Map.ofEntries
Map<String, Integer> big = Map.ofEntries(
    Map.entry("key1", 1),
    Map.entry("key2", 2)
    // ...
);

// Defensive copy of existing map
Map<String, Integer> copy = Map.copyOf(existingMap); // immutable copy
```

---

### 65. What is `ArrayDeque` and when do you use it?

**Answer:**
`ArrayDeque` is a resizable array implementation of `Deque` (double-ended queue). It is faster than `Stack` and `LinkedList` for both stack and queue operations.

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1); stack.push(2);   // push to front
stack.pop();                    // 2 — LIFO

Deque<Integer> queue = new ArrayDeque<>();
queue.offer(1); queue.offer(2); // add to back
queue.poll();                   // 1 — FIFO
```

Use `ArrayDeque` over `Stack` (legacy, synchronized) and `LinkedList` (extra node overhead).

---

### 66. What is `PriorityQueue`?

**Answer:**
`PriorityQueue` is a min-heap by default. Elements are dequeued in natural order (or by Comparator).

```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.add(5); minHeap.add(1); minHeap.add(3);
minHeap.poll(); // 1 (smallest)
minHeap.poll(); // 3
minHeap.poll(); // 5

// Max-heap
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());

// Custom comparator
PriorityQueue<Task> taskQueue = new PriorityQueue<>(
    Comparator.comparingInt(Task::getPriority)
);
```

---

### 67. What is `CopyOnWriteArrayList`?

**Answer:**
`CopyOnWriteArrayList` creates a fresh copy of the underlying array on every write operation. All reads see a consistent snapshot.

```java
List<String> list = new CopyOnWriteArrayList<>();
list.add("a"); list.add("b");

// Safe to iterate even while another thread modifies
for (String s : list) {
    list.add("c"); // DOES NOT throw ConcurrentModificationException
}
```

**Best for:** Read-heavy, rarely-written lists (event listeners, observables). Not suitable for write-heavy loads — copying array on every write is expensive.

---

## Exception Handling Deep Dive

### 68. What is a multi-catch block?

**Answer:**
Java 7+ allows catching multiple exception types in one catch block:

```java
try {
    process();
} catch (IOException | SQLException | ParseException e) {
    log.error("processing failed", e);
    throw new ServiceException("processing error", e);
}
```

The variable `e` is implicitly `final` in a multi-catch block.

---

### 69. What is a chained exception?

**Answer:**
Chained exceptions preserve the original cause through the exception chain:

```java
try {
    db.query(sql);
} catch (SQLException e) {
    throw new ServiceException("DB query failed", e); // e is the "cause"
}

// Later: access chain
try {
    service.process();
} catch (ServiceException e) {
    System.out.println("Root cause: " + e.getCause()); // original SQLException
    e.printStackTrace(); // shows full chain
}
```

---

### 70. What is the difference between `Error` and `Exception`?

**Answer:**

| | `Error` | `Exception` |
|--|---------|------------|
| Extends | `Throwable` | `Throwable` |
| Meaning | JVM/system-level problem | Application-level problem |
| Recoverable | Generally not | Yes (with proper handling) |
| Examples | `OutOfMemoryError`, `StackOverflowError` | `IOException`, `NullPointerException` |
| Should you catch | Rarely (only at top-level for logging) | Yes |

---

## OOP Advanced

### 71. What is covariant return type?

**Answer:**
A subclass can override a method and return a more specific type (a subtype of the parent's return type):

```java
class Animal {
    Animal create() { return new Animal(); }
}
class Dog extends Animal {
    @Override
    Dog create() { return new Dog(); } // covariant — Dog is subtype of Animal
}
```

---

### 72. What is a static factory method and why prefer it over constructors?

**Answer:**
Static factory methods have names (unlike constructors) and can return cached instances:

```java
// Constructor — always creates new object, no descriptive name
new BigInteger("123456789")

// Static factory — descriptive name, can return cached/shared instance
Optional.of(value)          // descriptive
Optional.empty()            // can cache singleton empty instance
Collections.emptyList()     // always returns same cached empty list
LocalDate.now()             // clear intent
LocalDate.of(2024, 1, 15)  // clear intent
```

Advantages:
1. Descriptive names
2. Can return saved/cached instances (flyweight)
3. Can return any subtype
4. Reduces verbosity with type inference

---

### 73. What is method hiding vs method overriding?

**Answer:**

- **Overriding** — instance methods: resolved at runtime by actual object type (polymorphism)
- **Hiding** — static methods: resolved at compile time by reference type (no polymorphism)

```java
class Parent {
    static void staticMethod() { System.out.println("Parent static"); }
    void instanceMethod()      { System.out.println("Parent instance"); }
}
class Child extends Parent {
    static void staticMethod() { System.out.println("Child static"); }   // hiding
    @Override
    void instanceMethod()      { System.out.println("Child instance"); } // overriding
}

Parent p = new Child();
p.staticMethod();   // "Parent static" — resolved by reference type (hiding)
p.instanceMethod(); // "Child instance" — resolved by object type (overriding)
```

---

### 74. What is the diamond problem and how does Java solve it?

**Answer:**
The diamond problem occurs when a class inherits from two classes that share a common ancestor with conflicting implementations.

Java solves it via:
1. **No multiple class inheritance** — a class can only `extends` one class
2. **Multiple interface inheritance** — allowed, but conflicts in `default` methods must be resolved explicitly:

```java
interface A { default void hello() { System.out.println("A"); } }
interface B { default void hello() { System.out.println("B"); } }

class C implements A, B {
    @Override
    public void hello() { A.super.hello(); } // must resolve explicitly
}
```

---

### 75. What is `Object.clone()` and why is it problematic?

**Answer:**
`clone()` creates a shallow copy. Problems:
1. Must implement `Cloneable` marker interface (otherwise `CloneNotSupportedException`)
2. `clone()` is declared `protected` in Object — must override to make public
3. Shallow copy — nested objects are shared
4. Constructors are bypassed — invariants not enforced

**Prefer:** Copy constructors or factory methods:

```java
// Instead of clone()
class Point {
    int x, y;
    Point(Point other) { this.x = other.x; this.y = other.y; } // copy constructor
}
Point p2 = new Point(p1);
```

---

## Functional Programming Deep Dive

### 76. What is `Function.compose()` vs `Function.andThen()`?

**Answer:**

```java
Function<Integer, Integer> times2 = x -> x * 2;
Function<Integer, Integer> plus3  = x -> x + 3;

// andThen: apply this, then that
Function<Integer, Integer> times2ThenPlus3 = times2.andThen(plus3);
times2ThenPlus3.apply(5); // (5*2)+3 = 13

// compose: apply that, then this
Function<Integer, Integer> plus3ThenTimes2 = times2.compose(plus3);
plus3ThenTimes2.apply(5); // (5+3)*2 = 16
```

---

### 77. What is `Collectors.toUnmodifiableList()` vs `Collectors.toList()`?

**Answer:**

```java
// toList() (Java 8) — returns mutable ArrayList (implementation not guaranteed)
List<String> mutable = stream.collect(Collectors.toList());

// toUnmodifiableList() (Java 10) — returns immutable list
List<String> immutable = stream.collect(Collectors.toUnmodifiableList());

// toList() shorthand (Java 16) — returns unmodifiable list
List<String> unmod = stream.toList();  // preferred in Java 16+
```

---

### 78. What is `Stream.iterate()` and `Stream.generate()`?

**Answer:**

```java
// iterate: sequential with seed
Stream.iterate(0, n -> n + 2)
    .limit(5)
    .forEach(System.out::println); // 0, 2, 4, 6, 8

// iterate with predicate (Java 9)
Stream.iterate(0, n -> n < 10, n -> n + 2)
    .forEach(System.out::println); // 0, 2, 4, 6, 8

// generate: infinite supplier
Stream.generate(Math::random)
    .limit(3)
    .forEach(System.out::println); // 3 random doubles
```

---

### 79. What is `Stream.takeWhile()` and `Stream.dropWhile()` (Java 9)?

**Answer:**

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5, 1, 2);

// takeWhile: take elements while condition holds (stops at first failure)
nums.stream()
    .takeWhile(n -> n < 4)
    .collect(Collectors.toList()); // [1, 2, 3]

// dropWhile: skip elements while condition holds
nums.stream()
    .dropWhile(n -> n < 4)
    .collect(Collectors.toList()); // [4, 5, 1, 2]
```

Different from `filter` — operates on ordered stream and stops at first non-matching element.

---

### 80. What is a method reference for a constructor?

**Answer:**

```java
// Constructor reference
Supplier<ArrayList<String>> listMaker = ArrayList::new;
ArrayList<String> list = listMaker.get();

Function<Integer, ArrayList<String>> listWithCap = ArrayList::new;
ArrayList<String> sized = listWithCap.apply(100);

// Used with streams
Stream<String> stream = Stream.of("a", "b");
List<String> result = stream.collect(Collectors.toCollection(ArrayList::new));
```

---

## Multithreading Deep Dive

### 81. What is `Thread.sleep()` vs `Object.wait()`?

**Answer:**

| | `Thread.sleep(ms)` | `Object.wait()` |
|--|--------------------|--------------------|
| Releases lock | ❌ No | ✅ Yes |
| Interrupted | `InterruptedException` | `InterruptedException` |
| Must be in `synchronized` | No | Yes |
| Woken by | Time elapsed | `notify()`, `notifyAll()`, or time |
| Purpose | Pause execution | Wait for condition |

---

### 82. What is thread starvation and how do you prevent it?

**Answer:**
Thread starvation occurs when a thread is perpetually denied CPU time because higher-priority threads monopolize resources.

**Prevention:**
- Use `fair` locks: `new ReentrantLock(true)` (fair = FIFO ordering)
- Avoid holding locks for long periods
- Use thread pools with reasonable queue limits
- Avoid priority inversion by keeping priority differences small

---

### 83. What is the difference between `submit()` and `execute()` in ExecutorService?

**Answer:**

```java
ExecutorService executor = Executors.newFixedThreadPool(4);

// execute() — fire and forget; exceptions swallowed silently
executor.execute(() -> riskyOperation());

// submit() — returns Future; exceptions captured in Future.get()
Future<String> future = executor.submit(() -> riskyOperation());
try {
    String result = future.get(5, TimeUnit.SECONDS);
} catch (ExecutionException e) {
    Throwable cause = e.getCause(); // original exception
}
```

Prefer `submit()` so exceptions are not silently lost.

---

### 84. What is `ScheduledExecutorService`?

**Answer:**

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

// Execute once after delay
scheduler.schedule(() -> sendReminder(), 1, TimeUnit.HOURS);

// Execute repeatedly with fixed rate (start times don't drift)
scheduler.scheduleAtFixedRate(() -> pollMetrics(), 0, 30, TimeUnit.SECONDS);

// Execute repeatedly with fixed delay (gap between end and next start)
scheduler.scheduleWithFixedDelay(() -> flushBuffer(), 0, 5, TimeUnit.SECONDS);
```

---

## Java Internals

### 85. What is JIT compilation?

**Answer:**
JIT (Just-In-Time) compilation converts bytecode to native machine code at runtime. The JVM initially interprets bytecode, identifies hot methods (frequently called), and JIT-compiles them for maximum speed.

Stages:
1. **Interpreted** — bytecode executed directly
2. **C1 (client) compiler** — fast compilation, basic optimizations
3. **C2 (server) compiler** — aggressive optimizations (inlining, escape analysis, loop unrolling)

**Profile-guided optimization (PGO):** C2 uses runtime profiling data to make better optimization decisions.

---

### 86. What is `invokedynamic` and why does it matter?

**Answer:**
`invokedynamic` (Java 7) allows the JVM to defer method dispatch resolution to runtime instead of compile time. Used by:
- **Lambda expressions** — compiled as `invokedynamic` + `LambdaMetafactory`
- **String concatenation** — replaced `StringBuilder` chains
- **Dynamic language support** — Groovy, Kotlin, Scala use it

---

### 87. What is class data sharing (CDS)?

**Answer:**
CDS and AppCDS (Application Class Data Sharing) precompute a shared archive of class metadata, reducing startup time and memory usage across JVM instances.

```bash
# Create archive
java -Xshare:dump -XX:SharedArchiveFile=app.jsa -jar app.jar

# Use archive (faster startup)
java -Xshare:on -XX:SharedArchiveFile=app.jsa -jar app.jar
```

---

### 88. What is GraalVM and native image?

**Answer:**
GraalVM can compile Java applications to **native executables** (ahead-of-time compilation) — no JVM needed at runtime.

| | Traditional JVM | GraalVM Native Image |
|--|-----------------|----------------------|
| Startup | 0.5–5 seconds | ~10ms |
| Memory | Higher (JVM overhead) | Much lower (no JVM) |
| Peak throughput | Higher (JIT optimized) | Lower (no JIT) |
| Build time | Fast | Slow (minutes) |
| Use case | Long-running services | Serverless, CLI tools, containers |

Spring Boot and Quarkus provide native image support.

---

## I/O & NIO

### 89. What is the difference between `java.io` and `java.nio`?

**Answer:**

| | `java.io` | `java.nio` |
|--|-----------|-----------|
| I/O model | Blocking, stream-oriented | Non-blocking possible, buffer-oriented |
| Direction | One-way (InputStream/OutputStream) | Both directions (Channel) |
| Memory | Byte-by-byte | Buffer chunks |
| Scalability | One thread per connection | Many connections on one thread (Selector) |
| API style | Simple | More complex |
| Files | `File` class | `Path`, `Files` (more powerful) |

---

### 90. What is `Files.readAllBytes()` vs `Files.lines()`?

**Answer:**

```java
// readAllBytes — loads entire file into memory (avoid for large files)
byte[] data = Files.readAllBytes(Path.of("data.json"));

// readAllLines — loads all lines into List (avoid for large files)
List<String> lines = Files.readAllLines(Path.of("data.csv"), StandardCharsets.UTF_8);

// lines() — lazy streaming (preferred for large files)
try (Stream<String> stream = Files.lines(Path.of("large.log"))) {
    stream.filter(l -> l.contains("ERROR"))
          .forEach(System.out::println);
} // Stream closed automatically
```

---

### 91. What are `Path` and `Paths` in Java NIO?

**Answer:**

```java
Path path = Path.of("/home/user/data", "file.txt");  // Java 11 (Path.of)
Path path = Paths.get("/home/user/data/file.txt");    // Java 7

path.getFileName()        // "file.txt"
path.getParent()          // /home/user/data
path.toAbsolutePath()     // absolute path
path.resolve("other.txt") // /home/user/data/other.txt

Files.exists(path)
Files.isReadable(path)
Files.size(path)
Files.createDirectories(path.getParent())
Files.copy(src, dst, StandardCopyOption.REPLACE_EXISTING)
Files.delete(path)
Files.move(src, dst)
```

---

### 92. What is `CompletionStage` vs `CompletableFuture`?

**Answer:**
`CompletionStage` is the interface; `CompletableFuture` is the implementation.

```java
// CompletionStage is what you return in APIs (interface, not concrete)
CompletionStage<User> getUserAsync(Long id);

// CompletableFuture has additional methods: complete(), completeExceptionally(), cancel()
CompletableFuture<User> future = new CompletableFuture<>();
future.complete(user);              // manually complete
future.completeExceptionally(ex);   // manually fail

// Return CompletionStage in API signatures for flexibility
public CompletionStage<Order> placeOrder(OrderRequest req) {
    return CompletableFuture.supplyAsync(() -> processOrder(req), executor);
}
```

---

### 93. What is the `instanceof` pattern guard (Java 21)?

**Answer:**

```java
// Guarded pattern (Java 21)
switch (shape) {
    case Circle c when c.radius() > 100 -> "large circle";
    case Circle c                        -> "small circle";
    case Rectangle r when r.width() == r.height() -> "square";
    case Rectangle r                     -> "rectangle";
    default                              -> "other shape";
}
```

---

### 94. What is `record` with compact constructor?

**Answer:**

```java
public record Range(int min, int max) {
    // Compact constructor — no parameter list, auto-assigns after
    Range {
        if (min > max) throw new IllegalArgumentException("min > max");
        // min and max assigned automatically after this
    }

    // Custom instance method
    int size() { return max - min; }

    // Static factory
    static Range of(int min, int max) { return new Range(min, max); }
}

Range r = new Range(1, 10);
r.min();  // 1 (auto-generated accessor)
r.max();  // 10
r.size(); // 9
```

---

### 95. What is `instanceof` null behavior?

**Answer:**
`instanceof` always returns `false` for `null` — no NPE:

```java
Object obj = null;
obj instanceof String   // false (not an exception!)
obj instanceof String s // false — s not bound

// Before Java 14, common safe-cast pattern:
if (obj instanceof String) {
    String s = (String) obj; // safe — checked above
}

// Java 16+ — same safety, less code
if (obj instanceof String s) {
    // use s
}
```

---
