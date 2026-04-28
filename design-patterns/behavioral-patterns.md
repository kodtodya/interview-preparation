# Design Patterns — Behavioral Patterns

Behavioral patterns deal with **algorithms and assignment of responsibilities** between objects. They define how objects interact and communicate.

---

## Strategy

### 1. What is the Strategy pattern?

**Answer:**
Strategy defines a **family of algorithms**, encapsulates each one, and makes them interchangeable. The strategy lets the algorithm vary independently from clients that use it.

**Use when:**
- You need different variants of an algorithm
- You want to eliminate conditional statements selecting algorithm variants
- Related classes differ only in their behavior

---

### 2. How do you implement Strategy in Java?

**Answer:**

```java
// Strategy interface
@FunctionalInterface
interface SortStrategy {
    void sort(int[] data);
}

// Concrete strategies
class QuickSort implements SortStrategy {
    public void sort(int[] data) { /* quicksort implementation */ Arrays.sort(data); }
}
class BubbleSort implements SortStrategy {
    public void sort(int[] data) {
        for (int i = 0; i < data.length - 1; i++)
            for (int j = 0; j < data.length - 1 - i; j++)
                if (data[j] > data[j + 1]) { int t = data[j]; data[j] = data[j+1]; data[j+1] = t; }
    }
}

// Context
class Sorter {
    private SortStrategy strategy;
    Sorter(SortStrategy strategy)       { this.strategy = strategy; }
    void setStrategy(SortStrategy s)    { this.strategy = s; }
    void sort(int[] data)               { strategy.sort(data); }
}

// Usage — swap strategies at runtime
Sorter sorter = new Sorter(new QuickSort());
sorter.sort(new int[]{3, 1, 2});

sorter.setStrategy(data -> Arrays.sort(data)); // lambda as strategy
sorter.sort(new int[]{5, 4, 3});
```

---

### 3. How do you implement Strategy in Go?

**Answer:**

```go
// Strategy is just a function type in Go
type PricingStrategy func(basePrice float64) float64

func RegularPrice(base float64) float64  { return base }
func DiscountPrice(base float64) float64 { return base * 0.8 }  // 20% off
func PremiumPrice(base float64) float64  { return base * 1.2 }  // 20% premium

type Order struct {
    Product  string
    BasePrice float64
    Strategy PricingStrategy
}

func (o Order) FinalPrice() float64 {
    return o.Strategy(o.BasePrice)
}

// Usage
order := Order{Product: "Laptop", BasePrice: 1000, Strategy: DiscountPrice}
fmt.Printf("%.2f\n", order.FinalPrice()) // 800.00
```

---

## Observer

### 4. What is the Observer pattern?

**Answer:**
Observer defines a **one-to-many dependency** between objects. When the subject (publisher) changes state, all its dependents (observers/subscribers) are notified automatically.

**Also known as:** Event Listener, Pub/Sub (at the single-process level).

---

### 5. How do you implement Observer in Java?

**Answer:**

```java
// Observer interface
interface EventListener<T> {
    void onEvent(T event);
}

// Subject (publisher)
class EventBus<T> {
    private final List<EventListener<T>> listeners = new CopyOnWriteArrayList<>();

    public void subscribe(EventListener<T> listener) { listeners.add(listener); }
    public void unsubscribe(EventListener<T> listener) { listeners.remove(listener); }
    public void publish(T event) { listeners.forEach(l -> l.onEvent(event)); }
}

// Usage
EventBus<OrderEvent> bus = new EventBus<>();

bus.subscribe(e -> sendEmail(e));
bus.subscribe(e -> updateInventory(e));
bus.subscribe(e -> notifyWarehouse(e));

bus.publish(new OrderEvent("ORDER-123", "PLACED"));
// All three listeners notified automatically
```

Spring's `ApplicationEvent` and `ApplicationEventPublisher` implement this pattern at the framework level.

---

### 6. How do you implement Observer in Go?

**Answer:**

```go
type EventHandler func(data interface{})

type EventEmitter struct {
    mu       sync.RWMutex
    handlers map[string][]EventHandler
}

func (e *EventEmitter) On(event string, handler EventHandler) {
    e.mu.Lock(); defer e.mu.Unlock()
    e.handlers[event] = append(e.handlers[event], handler)
}

func (e *EventEmitter) Emit(event string, data interface{}) {
    e.mu.RLock(); defer e.mu.RUnlock()
    for _, h := range e.handlers[event] {
        go h(data) // async notification
    }
}

// Usage
emitter := &EventEmitter{handlers: make(map[string][]EventHandler)}
emitter.On("order.placed", func(d interface{}) { sendEmail(d.(Order)) })
emitter.On("order.placed", func(d interface{}) { recordMetric("order.placed") })
emitter.Emit("order.placed", order)
```

---

## Command

### 7. What is the Command pattern?

**Answer:**
Command **encapsulates a request as an object**, thereby parameterizing clients with different requests, queueing requests, logging, or supporting undoable operations.

**Components:**
- `Command` interface — `execute()` and optionally `undo()`
- `ConcreteCommand` — binds action + receiver
- `Invoker` — triggers commands (doesn't know what they do)
- `Receiver` — does the actual work

---

### 8. How do you implement Command in Java with Undo?

**Answer:**

```java
interface Command {
    void execute();
    void undo();
}

// Receiver
class TextEditor {
    private StringBuilder text = new StringBuilder();
    public void insert(String chars, int pos) { text.insert(pos, chars); }
    public void delete(int pos, int len)       { text.delete(pos, pos + len); }
    public String getText()                    { return text.toString(); }
}

// Concrete command
class InsertCommand implements Command {
    private final TextEditor editor;
    private final String chars;
    private final int position;

    InsertCommand(TextEditor e, String chars, int pos) {
        this.editor = e; this.chars = chars; this.position = pos;
    }
    public void execute() { editor.insert(chars, position); }
    public void undo()    { editor.delete(position, chars.length()); }
}

// Invoker with undo history
class CommandHistory {
    private Deque<Command> history = new ArrayDeque<>();

    public void execute(Command cmd) { cmd.execute(); history.push(cmd); }
    public void undo() { if (!history.isEmpty()) history.pop().undo(); }
}

// Usage
TextEditor editor = new TextEditor();
CommandHistory history = new CommandHistory();

history.execute(new InsertCommand(editor, "Hello", 0));
history.execute(new InsertCommand(editor, " World", 5));
System.out.println(editor.getText()); // Hello World
history.undo();
System.out.println(editor.getText()); // Hello
```

---

### 9. Where is Command used in real systems?

**Answer:**

| System | Command Usage |
|--------|--------------|
| Java `Runnable` / `Callable` | Each task is a command executed by a thread pool |
| Spring `@Async` | Method invocations queued as commands |
| GUI frameworks | Button clicks → Action commands |
| Database (CQRS) | Write operations encapsulated as commands |
| Message queue consumers | Messages as command objects processed by handlers |
| Transaction log | Each DB write stored as a command for replay |

---

## Chain of Responsibility

### 10. What is the Chain of Responsibility pattern?

**Answer:**
Chain of Responsibility passes a request along a **chain of handlers**. Each handler decides either to process the request or pass it to the next handler.

**Use when:**
- More than one object may handle a request
- The handler isn't known a priori
- You want to issue a request to several objects without specifying the receiver explicitly

---

### 11. How do you implement Chain of Responsibility in Java?

**Answer:**

```java
// Abstract handler
abstract class RequestHandler {
    protected RequestHandler next;
    public RequestHandler setNext(RequestHandler next) { this.next = next; return next; }
    public abstract boolean handle(HttpRequest request);
}

// Concrete handlers
class AuthHandler extends RequestHandler {
    public boolean handle(HttpRequest req) {
        if (req.getToken() == null) { req.reject(401, "Unauthorized"); return false; }
        return next == null || next.handle(req);
    }
}
class RateLimitHandler extends RequestHandler {
    public boolean handle(HttpRequest req) {
        if (rateLimitExceeded(req.getIp())) { req.reject(429, "Too Many Requests"); return false; }
        return next == null || next.handle(req);
    }
}
class ValidationHandler extends RequestHandler {
    public boolean handle(HttpRequest req) {
        if (!req.isValid()) { req.reject(400, "Bad Request"); return false; }
        return next == null || next.handle(req);
    }
}

// Build the chain
RequestHandler chain = new AuthHandler();
chain.setNext(new RateLimitHandler()).setNext(new ValidationHandler());

chain.handle(request); // passes through auth → rate limit → validation
```

This is exactly how servlet filter chains and Spring Security work.

---

### 12. How do you implement Chain of Responsibility in Go?

**Answer:**
In Go, middleware chains naturally implement this pattern:

```go
type Middleware func(http.Handler) http.Handler

func Chain(h http.Handler, middlewares ...Middleware) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        h = middlewares[i](h)
    }
    return h
}

// Usage
handler := Chain(
    finalHandler,
    AuthMiddleware,
    RateLimitMiddleware,
    LoggingMiddleware,
)
http.Handle("/api/", handler)
```

---

## Template Method

### 13. What is the Template Method pattern?

**Answer:**
Template Method defines the **skeleton of an algorithm** in a base class, deferring some steps to subclasses. It lets subclasses redefine certain steps without changing the algorithm's structure.

---

### 14. How do you implement Template Method in Java?

**Answer:**

```java
// Abstract class with template method
abstract class DataImporter {
    // Template method — fixed sequence
    public final void importData(String source) {
        String raw     = readData(source);     // step 1
        String parsed  = parseData(raw);       // step 2
        validate(parsed);                      // step 3
        saveData(parsed);                      // step 4
        logSuccess(source);                    // hook
    }

    protected abstract String readData(String source);
    protected abstract String parseData(String raw);

    // Default implementation — subclasses may override
    protected void validate(String data) { /* default: no-op */ }

    private void saveData(String data)   { db.save(data); }
    private void logSuccess(String src)  { log.info("Imported from " + src); }
}

// Specific importers override only what's different
class CSVImporter extends DataImporter {
    protected String readData(String src) { return Files.readString(Path.of(src)); }
    protected String parseData(String raw) { return parseCsv(raw); }
}
class JSONImporter extends DataImporter {
    protected String readData(String src) { return httpGet(src); }
    protected String parseData(String raw) { return parseJson(raw); }
}
```

---

## State

### 15. What is the State pattern?

**Answer:**
State allows an object to **alter its behavior when its internal state changes**. The object will appear to change its class.

**Use when:** An object's behavior depends on its state and must change at runtime. Common in workflow engines, game entities, connection protocols.

---

### 16. How do you implement State in Java?

**Answer:**

```java
interface OrderState {
    void pay(Order order);
    void ship(Order order);
    void cancel(Order order);
}

class PendingState implements OrderState {
    public void pay(Order o)    { System.out.println("Payment received"); o.setState(new PaidState()); }
    public void ship(Order o)   { throw new IllegalStateException("Must pay first"); }
    public void cancel(Order o) { System.out.println("Cancelled"); o.setState(new CancelledState()); }
}
class PaidState implements OrderState {
    public void pay(Order o)    { throw new IllegalStateException("Already paid"); }
    public void ship(Order o)   { System.out.println("Shipped"); o.setState(new ShippedState()); }
    public void cancel(Order o) { System.out.println("Refunded"); o.setState(new CancelledState()); }
}
class ShippedState implements OrderState {
    public void pay(Order o)    { throw new IllegalStateException("Already paid"); }
    public void ship(Order o)   { throw new IllegalStateException("Already shipped"); }
    public void cancel(Order o) { throw new IllegalStateException("Cannot cancel shipped order"); }
}

class Order {
    private OrderState state = new PendingState();
    public void setState(OrderState s) { this.state = s; }
    public void pay()    { state.pay(this); }
    public void ship()   { state.ship(this); }
    public void cancel() { state.cancel(this); }
}

Order order = new Order();
order.pay();    // Payment received
order.ship();   // Shipped
order.cancel(); // throws IllegalStateException
```

---

## Mediator

### 17. What is the Mediator pattern?

**Answer:**
Mediator defines an object that **encapsulates how a set of objects interact**. It promotes loose coupling by preventing objects from referring to each other explicitly.

**Use when:** Many objects communicate in complex ways. Chat rooms, air traffic control, event bus, UI form components.

---

### 18. How do you implement Mediator in Java?

**Answer:**

```java
interface ChatMediator {
    void sendMessage(String msg, User sender);
    void addUser(User user);
}

class ChatRoom implements ChatMediator {
    private List<User> users = new ArrayList<>();
    public void addUser(User u) { users.add(u); }
    public void sendMessage(String msg, User sender) {
        users.stream()
            .filter(u -> u != sender)
            .forEach(u -> u.receive(msg, sender.getName()));
    }
}

class User {
    private String name;
    private ChatMediator mediator;
    User(String name, ChatMediator mediator) { this.name = name; this.mediator = mediator; }
    public String getName() { return name; }
    public void send(String msg)                  { mediator.sendMessage(msg, this); }
    public void receive(String msg, String from)  { System.out.println(name + " received from " + from + ": " + msg); }
}
```

---

## Iterator

### 19. What is the Iterator pattern?

**Answer:**
Iterator provides a way to **sequentially access elements of a collection** without exposing its underlying representation.

Java has `Iterable<T>` and `Iterator<T>` built-in. Go uses range loops and channel-based iterators (Go 1.23+).

---

### 20. How do you implement a custom Iterator in Java?

**Answer:**

```java
class NumberRange implements Iterable<Integer> {
    private final int start;
    private final int end;
    private final int step;

    NumberRange(int start, int end, int step) { this.start = start; this.end = end; this.step = step; }

    @Override
    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            private int current = start;
            public boolean hasNext() { return current <= end; }
            public Integer next() {
                int val = current;
                current += step;
                return val;
            }
        };
    }
}

// Usage — works with enhanced for loop
for (int n : new NumberRange(0, 10, 2)) {
    System.out.println(n); // 0, 2, 4, 6, 8, 10
}
```

---

## Memento

### 21. What is the Memento pattern?

**Answer:**
Memento captures and externalizes an object's **internal state** without violating encapsulation, so the object can be restored to this state later.

**Use when:** Undo/redo functionality, snapshots, transaction rollback.

---

### 22. How do you implement Memento in Java?

**Answer:**

```java
// Originator — the object whose state we save
class TextEditor {
    private StringBuilder text = new StringBuilder();

    public void type(String words) { text.append(words); }
    public String getText()        { return text.toString(); }

    // Save state
    public Memento save() { return new Memento(text.toString()); }

    // Restore state
    public void restore(Memento m) { text = new StringBuilder(m.getState()); }

    // Memento — immutable snapshot
    public static class Memento {
        private final String state;
        private Memento(String state) { this.state = state; }
        private String getState()     { return state; }
    }
}

// Caretaker — manages history
class History {
    private Deque<TextEditor.Memento> snapshots = new ArrayDeque<>();
    public void save(TextEditor.Memento m) { snapshots.push(m); }
    public TextEditor.Memento undo()       { return snapshots.isEmpty() ? null : snapshots.pop(); }
}

// Usage
TextEditor editor = new TextEditor();
History history = new History();

editor.type("Hello ");
history.save(editor.save()); // snapshot
editor.type("World");
System.out.println(editor.getText()); // Hello World
editor.restore(history.undo());
System.out.println(editor.getText()); // Hello
```

---

## Visitor

### 23. What is the Visitor pattern?

**Answer:**
Visitor lets you define a **new operation without changing the classes** on which it operates. It separates an algorithm from the object structure it operates on.

**Use when:** You need to perform many distinct, unrelated operations on an object structure and want to avoid polluting the classes with these operations.

---

### 24. How do you implement Visitor in Java?

**Answer:**

```java
// Elements
interface Shape { void accept(ShapeVisitor visitor); }
class Circle  implements Shape { double radius; Circle(double r) { radius = r; } public void accept(ShapeVisitor v) { v.visit(this); } }
class Square  implements Shape { double side;   Square(double s) { side = s; }   public void accept(ShapeVisitor v) { v.visit(this); } }

// Visitor interface
interface ShapeVisitor {
    void visit(Circle c);
    void visit(Square s);
}

// Concrete visitor — new operation without touching shapes
class AreaCalculator implements ShapeVisitor {
    private double total;
    public void visit(Circle c) { total += Math.PI * c.radius * c.radius; }
    public void visit(Square s) { total += s.side * s.side; }
    public double getTotal()    { return total; }
}

class XMLExporter implements ShapeVisitor {
    public void visit(Circle c) { System.out.println("<circle radius=\"" + c.radius + "\"/>"); }
    public void visit(Square s) { System.out.println("<square side=\"" + s.side + "\"/>"); }
}

// Usage
List<Shape> shapes = List.of(new Circle(5), new Square(3), new Circle(2));
AreaCalculator calc = new AreaCalculator();
shapes.forEach(s -> s.accept(calc));
System.out.println("Total area: " + calc.getTotal());
```

---

### 25. Behavioral Patterns — Quick Reference

| Pattern | Intent | Key Benefit |
|---------|--------|------------|
| **Strategy** | Family of interchangeable algorithms | Eliminate conditionals, swap behavior at runtime |
| **Observer** | One-to-many dependency | Loosely coupled event notification |
| **Command** | Encapsulate request as object | Undo/redo, queueing, logging |
| **Chain of Responsibility** | Pass request along handler chain | Decouple sender from receiver |
| **Template Method** | Skeleton algorithm in base class | Code reuse, enforce structure |
| **State** | Alter behavior when state changes | Clean state machine, avoid conditionals |
| **Mediator** | Centralize complex communication | Reduce direct coupling between objects |
| **Iterator** | Sequential access to collection | Abstracted traversal |
| **Memento** | Capture and restore state | Undo/redo, snapshots |
| **Visitor** | New operation without changing classes | Separate algorithm from data structure |

---

### 26. How do you choose between Strategy, Command, and Template Method?

**Answer:**

| Question | Pattern |
|----------|---------|
| Need to swap an **entire algorithm** at runtime? | **Strategy** |
| Need to **encapsulate requests** for history, queueing, or undo? | **Command** |
| Have a **fixed sequence of steps** with some steps varying between subclasses? | **Template Method** |

---

### 27. What are anti-patterns to watch in design pattern usage?

**Answer:**

| Anti-pattern | Description |
|-------------|-------------|
| **Pattern overuse** | Applying Factory where `new Class()` is perfectly fine |
| **Singleton for everything** | Using Singleton as a glorified global variable |
| **God class Facade** | Facade that accumulates too much logic |
| **Premature abstraction** | Creating Strategy before you have 2+ implementations |
| **Decorator leaking internals** | Decorator that needs to know about concrete types |

Good rule: **design patterns solve problems — don't create problems to use patterns**.

---
