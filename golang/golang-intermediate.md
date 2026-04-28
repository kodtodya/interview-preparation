# Go Interview Questions — Intermediate

---

## Structs & Interfaces

### 1. What is the difference between value receiver and pointer receiver?

**Answer:**

A **value receiver** works on a copy of the struct:

```go
func (u User) Display() string {
    return u.Name
}
```

A **pointer receiver** modifies the original struct:

```go
func (u *User) UpdateName(name string) {
    u.Name = name
}
```

Use pointer receivers when:

- The struct is large (avoids copying)
- The method needs to mutate the struct
- You want consistency across all methods on a type

---

### 2. What are interfaces in Go?

**Answer:**
An interface defines a set of method signatures that a type must implement. Go uses **implicit interface implementation** — no `implements` keyword is needed.

```go
type Shape interface {
    Area() float64
    Perimeter() float64
}

type Circle struct { Radius float64 }

func (c Circle) Area() float64      { return math.Pi * c.Radius * c.Radius }
func (c Circle) Perimeter() float64 { return 2 * math.Pi * c.Radius }

// Circle implicitly satisfies Shape
```

---

### 3. What is embedding in Go?

**Answer:**
Embedding is Go's way of achieving composition rather than inheritance. An embedded struct's fields and methods are promoted to the outer struct.

```go
type Engine struct {
    Horsepower int
}

func (e Engine) Start() { fmt.Println("Engine started") }

type Car struct {
    Engine       // embedded
    Brand string
}

c := Car{Engine: Engine{200}, Brand: "Tesla"}
c.Start() // promoted method from Engine
```

---

### 4. How does error handling work in Go?

**Answer:**
Go uses explicit error returns instead of exceptions. Errors are values that implement the `error` interface.

```go
data, err := fetchData()
if err != nil {
    return fmt.Errorf("fetchData failed: %w", err)
}
```

Key concepts interviewers check:

- Custom error types
- Error wrapping with `%w`
- Sentinel errors (`var ErrNotFound = errors.New(...)`)
- `errors.Is()` and `errors.As()` for unwrapping

---

## Goroutines & Channels

### 5. What is a goroutine?

**Answer:**
A goroutine is a lightweight thread managed by the Go runtime, not the OS. It is cheaper than OS threads and millions can run concurrently.

```go
go sendEmail(user) // runs concurrently
```

Goroutines are multiplexed onto OS threads by the Go scheduler.

---

### 6. What is a channel?

**Answer:**
A channel is a typed conduit for communication between goroutines. It provides safe data exchange without explicit locks.

```go
ch := make(chan int)

go func() { ch <- 42 }()  // send
x := <-ch                  // receive
```

---

### 7. What is the difference between buffered and unbuffered channels?

**Answer:**

**Unbuffered channel** — sender blocks until receiver is ready:

```go
ch := make(chan int) // synchronous
```

**Buffered channel** — sender can send up to buffer capacity without blocking:

```go
ch := make(chan int, 5) // can hold 5 values
```

---

### 8. How do you avoid race conditions?

**Answer:**
Use one of:

- **Channels** — communicate ownership instead of sharing
- **Mutex** — protect shared state
- **Atomic operations** — for simple counters

```go
var mu sync.Mutex
mu.Lock()
counter++
mu.Unlock()
```

Detect races with: `go run -race main.go`

---

### 9. What causes a deadlock in Go?

**Answer:**
A deadlock occurs when goroutines are waiting for each other indefinitely and none can proceed.

Common cause — sending to a channel with no receiver:

```go
ch := make(chan int)
ch <- 1 // deadlock: no goroutine is reading
```

Go's runtime detects deadlocks and panics with: `all goroutines are asleep - deadlock!`

---

### 10. Explain the Go scheduler (GMP model)?

**Answer:**

- **G** = Goroutine (unit of work)
- **M** = OS Thread (machine)
- **P** = Processor (logical CPU, holds a run queue of goroutines)

The scheduler maps many goroutines (G) onto fewer OS threads (M) using logical processors (P). When a goroutine blocks (e.g., on I/O), its P is given to another thread, allowing other goroutines to run. This is called **work stealing**.

---

## Memory & Runtime

### 11. How does garbage collection work in Go?

**Answer:**
Go uses a **concurrent tri-color mark-and-sweep** garbage collector.

Key points:

- Runs concurrently with the program (low stop-the-world pauses)
- Automatically frees unreachable memory
- GC pause times are typically sub-millisecond
- Reducing allocations (e.g., using sync.Pool) lowers GC pressure

---

### 12. How do slices work internally?

**Answer:**
A slice is a struct with three fields:

```go
type SliceHeader struct {
    Data uintptr // pointer to underlying array
    Len  int
    Cap  int
}
```

When `append()` exceeds capacity:

1. A new, larger array is allocated (usually 2x capacity)
2. All elements are copied
3. The new slice header is returned

```go
s := make([]int, 3, 5) // len=3, cap=5
s = append(s, 4, 5, 6) // cap exceeded → new array
```

---

### 13. What is the `context` package used for?

**Answer:**
The `context` package is used to carry deadlines, cancellations, and request-scoped values across API boundaries and goroutines.

```go
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()

err := db.QueryContext(ctx, "SELECT ...", args...)
```

Most backend functions should accept `ctx context.Context` as the first parameter.

---

## Code Traps — Slices

### 14. What does this print?

```go
s := []int{1, 2, 3}
s2 := s
s2[0] = 100
fmt.Println(s)
```

**Answer:** `[100 2 3]`

Slices share the underlying array. Modifying `s2` also modifies `s`.

---

### 15. What happens here?

```go
s := []int{1, 2, 3}
s = append(s, 4)
```

**Answer:**
If the slice's capacity is not exceeded, the element is appended in place. If exceeded, a **new underlying array** is allocated, the old elements are copied, and the new element is appended.

---

### 16. What is a slice memory leak?

```go
big := make([]int, 1_000_000)
small := big[:10]
```

**Answer:**
`small` still holds a reference to the entire 1 million-element array, preventing it from being garbage collected. This is a common memory leak.

**Fix:** copy into a new independent slice:

```go
small := make([]int, 10)
copy(small, big[:10])
```

---

### 17. What is the `len` vs `cap` trap?

```go
s := make([]int, 5, 10)
```

**Answer:** `len(s) = 5`, `cap(s) = 10`

`len` is the number of accessible elements. `cap` is the total allocated space. Accessing `s[5]` would panic even though capacity allows it.

---

## Code Traps — Maps

### 18. What happens here?

```go
var m map[string]int
m["a"] = 1
```

**Answer:** **Panic** — `m` is `nil`. Maps must be initialized with `make()` before writing.

```go
m := make(map[string]int) // correct
m["a"] = 1
```

---

### 19. What is the iteration order of a map?

**Answer:**
**Random.** Map iteration order is not guaranteed in Go. Do not rely on it. Sort keys explicitly if order is needed.

---

### 20. Can a slice be used as a map key?

**Answer:**
No. Map keys must be **comparable**. Slices are not comparable and cannot be used as map keys.

---

### 21. Can a struct be used as a map key?

**Answer:**
Yes, but only if **all its fields are comparable** (no slices, maps, or functions as fields).

---

### 22. What happens with concurrent map writes?

**Answer:**
**Panic** at runtime. Maps are not thread-safe. Use `sync.RWMutex` or `sync.Map` for concurrent access.

---

## Code Traps — Pointers & Memory

### 23. What happens here?

```go
func update(x int) {
    x = 10
}
```

**Answer:**
Go is **pass-by-value**. The original variable is unchanged because `x` inside the function is a copy.

---

### 24. How do you fix the pass-by-value problem?

**Answer:**
Pass a pointer:

```go
func update(x *int) {
    *x = 10
}

n := 5
update(&n)
fmt.Println(n) // 10
```

---

### 25. Is returning a pointer to a local variable safe in Go?

**Answer:**
Yes. Go's **escape analysis** detects when a variable's address escapes the function scope and automatically allocates it on the heap instead of the stack.

```go
func newUser() *User {
    u := User{Name: "Alice"} // escapes to heap
    return &u                // safe
}
```

---

### 26. What is escape analysis?

**Answer:**
Escape analysis is a compile-time optimization where the Go compiler determines whether a variable can be safely allocated on the stack or must escape to the heap. Heap allocation incurs GC overhead; stack allocation is free.

Run `go build -gcflags="-m"` to see escape decisions.

---

## Code Traps — Loops

### 27. What does this print?

```go
for i := 0; i < 3; i++ {
    go func() {
        fmt.Println(i)
    }()
}
```

**Answer:**
Unpredictable — likely `3 3 3`. The closure captures the variable `i` by reference. By the time goroutines run, the loop has finished and `i` is 3.

---

### 28. How do you fix the goroutine loop closure trap?

**Answer:**
Pass `i` as a function argument to create a new copy per iteration:

```go
for i := 0; i < 3; i++ {
    go func(i int) {
        fmt.Println(i) // 0, 1, 2
    }(i)
}
```

---

### 29. What is the range loop pointer trap?

```go
arr := []int{1, 2, 3}
for _, v := range arr {
    fmt.Println(&v)
}
```

**Answer:**
All iterations print **the same address**. The range variable `v` is reused in each iteration. Do not take the address of a range variable directly; copy it first.

---

## Code Traps — Defer

### 30. What does this print?

```go
defer fmt.Println("A")
defer fmt.Println("B")
```

**Answer:** `B` then `A`. Deferred calls execute in **LIFO (last in, first out)** order.

---

### 31. What does this print?

```go
for i := 0; i < 3; i++ {
    defer fmt.Println(i)
}
```

**Answer:** `2  1  0` — LIFO order of deferred calls.

---

### 32. When are defer arguments evaluated?

```go
x := 5
defer fmt.Println(x)
x = 10
```

**Answer:** Prints `5`. Defer arguments are **evaluated immediately** when the `defer` statement is encountered, not when the deferred function executes.

---

## Code Traps — Interfaces

### 33. What does this print?

```go
var p *int = nil
var i interface{} = p
fmt.Println(i == nil)
```

**Answer:** `false`.

An interface value is `nil` only when both its **type** and **value** are nil. Here `i` has type `*int` (non-nil type) and a nil value, so the interface itself is not nil.

---

### 34. What is an empty interface?

**Answer:**
`interface{}` (or `any` in Go 1.18+) can hold a value of **any type**. It is used for generic containers and dynamic dispatch.

```go
var val interface{} = 42
val = "now a string"
```

---

### 35. What is a type assertion and when does it panic?

**Answer:**
A type assertion extracts the concrete value from an interface:

```go
v := i.(int) // panics if i does not hold an int
```

Safe form (no panic):

```go
v, ok := i.(int)
if ok {
    fmt.Println(v)
}
```

---

## Code Traps — Concurrency

### 36. Is this a deadlock?

```go
ch := make(chan int)
ch <- 1
```

**Answer:** Yes. Sending to an unbuffered channel blocks until a receiver is ready. With no goroutine receiving, this deadlocks immediately.

---

### 37. What is a goroutine leak?

**Answer:**
A goroutine leak occurs when a goroutine is started but never terminates — typically because it is blocked waiting on a channel or for a context that never completes. Always ensure goroutines have an exit path.

---

### 38. What does `select` with a `default` clause do?

```go
select {
case msg := <-ch:
    fmt.Println(msg)
default:
    fmt.Println("no message")
}
```

**Answer:**
`default` makes `select` **non-blocking**. If no channel is ready, the `default` branch executes immediately.

---

### 39. What happens if you close a channel twice?

**Answer:**
**Panic** — `close of closed channel`. A channel should only be closed once, by its sender.

---

### 40. What happens when you read from a closed channel?

**Answer:**
The zero value of the channel's element type is returned immediately, and the `ok` value is `false`.

```go
ch := make(chan int, 1)
ch <- 5
close(ch)
v, ok := <-ch // v=5, ok=true
v, ok  = <-ch // v=0, ok=false (channel drained and closed)
```

---

## Code Traps — Structs & Methods

### 41. What is the difference in calling a method on a value vs pointer?

**Answer:**
Go automatically takes the address or dereferences as needed when the variable is addressable:

```go
u := User{Name: "Alice"} // addressable variable
u.UpdateName("Bob")      // Go auto-converts to (&u).UpdateName("Bob")
```

Non-addressable values (e.g., function return values) cannot call pointer receiver methods directly.

---

### 42. Does an embedded struct method get overridden?

**Answer:**
Yes. If the outer struct defines a method with the same name as an embedded struct's method, the outer method takes precedence.

```go
type Animal struct{}
func (a Animal) Speak() { fmt.Println("...") }

type Dog struct{ Animal }
func (d Dog) Speak() { fmt.Println("Woof") }

d := Dog{}
d.Speak()        // "Woof" — Dog's method
d.Animal.Speak() // "..." — explicit call to embedded
```

---

### 43. Are unexported struct fields serialized by `encoding/json`?

**Answer:**
No. Only exported (capitalized) fields are serialized. Unexported fields are silently ignored.

```go
type User struct {
    Name string // exported → included in JSON
    age  int    // unexported → omitted from JSON
}
```

---

## Code Traps — Functions & Closures

### 44. Can a function return another function?

**Answer:**
Yes. Functions are first-class values in Go.

```go
func multiplier(factor int) func(int) int {
    return func(x int) int {
        return x * factor
    }
}

double := multiplier(2)
fmt.Println(double(5)) // 10
```

---

### 45. What is a closure and what does this return?

```go
func counter() func() int {
    i := 0
    return func() int {
        i++
        return i
    }
}

c := counter()
fmt.Println(c()) // ?
fmt.Println(c()) // ?
```

**Answer:** `1` then `2`. The returned function closes over `i` and retains its state across calls.

---

### 46. How do you pass a slice to a variadic function?

**Answer:**
Use the `...` spread operator:

```go
func sum(nums ...int) int { /* ... */ }

nums := []int{1, 2, 3}
result := sum(nums...) // spread slice into variadic
```

---

## Code Traps — Error Handling

### 47. How do you compare errors?

**Answer:**
Use `errors.Is()` to correctly handle wrapped errors:

```go
if errors.Is(err, ErrNotFound) {
    // handle not found
}
```

Direct `==` comparison will fail if the error has been wrapped.

---

### 48. How do you wrap an error?

**Answer:**
Use `fmt.Errorf` with the `%w` verb to wrap and preserve the original error:

```go
if err != nil {
    return fmt.Errorf("processOrder: %w", err)
}
```

Unwrap with `errors.Is()` or `errors.As()`.

---

### 49. What is the difference between `panic` and `error`?

**Answer:**

| | `error` | `panic` |
|---|---|---|
| Type | Value returned from function | Runtime exception |
| Handling | `if err != nil {}` | `recover()` in a deferred function |
| Use case | Expected failures | Unrecoverable bugs, programmer errors |
| Program continues | Yes | No (unless recovered) |

---

## Code Traps — Packages & Build

### 50. Are circular dependencies allowed in Go?

**Answer:**
No. Go strictly forbids circular package imports. If package A imports B and B imports A, the compiler refuses to build.

---

### 51. What is the `init()` function?

**Answer:**
`init()` is a special function that runs automatically before `main()`. It is used for package-level initialization (e.g., registering drivers, setting up defaults).

```go
func init() {
    db.Register("postgres", driver)
}
```

---

### 52. Can a package have multiple `init()` functions?

**Answer:**
Yes. A single file can have multiple `init()` functions and multiple files in a package can each have their own `init()`. They all run in the order they appear (within a file) and in the order files are presented to the compiler.

---

## Code Traps — Strings & Misc

### 53. Can you modify a string in Go?

**Answer:**
No. Strings in Go are **immutable**. To modify a string, convert it to `[]byte`, modify it, then convert back.

```go
s := "hello"
b := []byte(s)
b[0] = 'H'
s = string(b) // "Hello"
```

---

### 54. What is the cost of converting a string to `[]byte`?

**Answer:**
It creates a **copy** of the data. This is an allocation. For performance-critical paths, use `strings.Builder` or `bytes.Buffer` instead of repeated conversions.

---

### 55. What does a range loop over a string iterate over?

```go
for i, r := range s {
    fmt.Println(i, r)
}
```

**Answer:**
It iterates over **Unicode runes** (`rune` / `int32`), not bytes. `i` is the byte position of the rune, `r` is the rune value. This correctly handles multi-byte UTF-8 characters.

---

### 56. What is the time complexity of map operations?

**Answer:**
Average case **O(1)** for get, set, and delete. Worst case **O(n)** when many hash collisions occur.

---

### 57. What is the difference between a nil slice and an empty slice?

**Answer:**

```go
var s []int     // nil slice:   s == nil → true,  len=0, cap=0
s := []int{}    // empty slice: s == nil → false, len=0, cap=0
```

Both have length 0 and can be ranged over. The difference matters in JSON serialization: a nil slice encodes as `null`, an empty slice encodes as `[]`.

---

### 58. What does printing a nil slice output?

**Answer:**
`[]` — `fmt.Println` displays a nil slice the same as an empty slice.

---

---

## Advanced Generics

### 59. How do you write a generic `Filter` function?

**Answer:**

```go
func Filter[T any](slice []T, fn func(T) bool) []T {
    result := make([]T, 0)
    for _, v := range slice {
        if fn(v) { result = append(result, v) }
    }
    return result
}

evens := Filter([]int{1,2,3,4,5}, func(n int) bool { return n%2 == 0 })
// [2, 4]
```

---

### 60. How do you write a generic `Map` function?

**Answer:**

```go
func Map[T, R any](slice []T, fn func(T) R) []R {
    result := make([]R, len(slice))
    for i, v := range slice { result[i] = fn(v) }
    return result
}

lengths := Map([]string{"hello","world"}, func(s string) int { return len(s) })
// [5, 5]
```

---

### 61. How do you write a generic `Reduce` function?

**Answer:**

```go
func Reduce[T, R any](slice []T, initial R, fn func(R, T) R) R {
    acc := initial
    for _, v := range slice { acc = fn(acc, v) }
    return acc
}

sum := Reduce([]int{1,2,3,4,5}, 0, func(acc, n int) int { return acc + n })
// 15
```

---

### 62. What are generic type constraints with multiple types?

**Answer:**

```go
type Integer interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
    ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64
}

func Abs[T Integer](x T) T {
    if x < 0 { return -x }
    return x
}
```

---

### 63. What is a type parameter in a method and why can't you add new ones?

**Answer:**
Methods cannot introduce new type parameters beyond those on the struct/interface:

```go
type Pair[T any] struct{ First, Second T }

// OK: method uses type parameter from struct
func (p Pair[T]) Swap() Pair[T] { return Pair[T]{p.Second, p.First} }

// COMPILE ERROR: cannot add new type parameter U in method
// func (p Pair[T]) Convert[U any]() Pair[U] { ... }
// Solution: use a top-level function
func PairConvert[T, U any](p Pair[T], fn func(T) U) Pair[U] {
    return Pair[U]{fn(p.First), fn(p.Second)}
}
```

---

## Advanced Channels & Concurrency Patterns

### 64. What is the pipeline pattern in Go?

**Answer:**
A pipeline is a series of stages where each stage takes input from a channel, processes it, and outputs to another channel:

```go
func generate(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums { out <- n }
        close(out)
    }()
    return out
}

func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in { out <- n * n }
        close(out)
    }()
    return out
}

// Wire the pipeline
nums := generate(2, 3, 4)
squares := square(nums)
for s := range squares { fmt.Println(s) } // 4, 9, 16
```

---

### 65. What is the `errgroup` package and when do you use it?

**Answer:**
`errgroup` from `golang.org/x/sync` coordinates a group of goroutines with error propagation:

```go
g, ctx := errgroup.WithContext(context.Background())

g.Go(func() error { return fetchUser(ctx, id) })
g.Go(func() error { return fetchOrders(ctx, id) })
g.Go(func() error { return fetchPayments(ctx, id) })

// Waits for all; if any fails, ctx is cancelled and error returned
if err := g.Wait(); err != nil {
    return fmt.Errorf("dashboard: %w", err)
}
```

---

### 66. What is `sync.Cond` and when do you use it?

**Answer:**
`sync.Cond` is a condition variable for goroutines to wait for a specific condition to become true:

```go
var (
    mu    sync.Mutex
    cond  = sync.NewCond(&mu)
    ready bool
)

// Waiter goroutine
go func() {
    mu.Lock()
    for !ready { cond.Wait() }  // atomically releases lock + waits; reacquires on wake
    process()
    mu.Unlock()
}()

// Signaler
mu.Lock()
ready = true
cond.Broadcast()  // or cond.Signal() for one goroutine
mu.Unlock()
```

Use `sync.Cond` for producer/consumer with a conditional pause. Consider channels first — simpler.

---

### 67. How do you implement timeout for a goroutine operation?

**Answer:**

```go
func fetchWithTimeout(ctx context.Context, url string) ([]byte, error) {
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel()

    type result struct {
        data []byte
        err  error
    }

    ch := make(chan result, 1)
    go func() {
        data, err := fetch(url)
        ch <- result{data, err}
    }()

    select {
    case r := <-ch:
        return r.data, r.err
    case <-ctx.Done():
        return nil, fmt.Errorf("fetch timed out: %w", ctx.Err())
    }
}
```

---

### 68. What is the semaphore pattern in Go?

**Answer:**
A buffered channel acts as a semaphore to limit concurrency:

```go
const maxConcurrent = 5
sem := make(chan struct{}, maxConcurrent)

for _, url := range urls {
    sem <- struct{}{}  // acquire
    go func(u string) {
        defer func() { <-sem }()  // release
        process(u)
    }(url)
}

// Wait for all to finish
for i := 0; i < maxConcurrent; i++ { sem <- struct{}{} }
```

---

## Reflection

### 69. What is the `reflect` package in Go?

**Answer:**
The `reflect` package allows inspection and manipulation of values and types at runtime:

```go
x := 42
v := reflect.ValueOf(x)
t := reflect.TypeOf(x)

fmt.Println(t.Name())        // "int"
fmt.Println(v.Kind())        // reflect.Int
fmt.Println(v.Int())         // 42

// Inspect struct fields
type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}
u := User{"Alice", 30}
ut := reflect.TypeOf(u)
for i := 0; i < ut.NumField(); i++ {
    f := ut.Field(i)
    fmt.Printf("%s: %s = %v\n", f.Name, f.Tag.Get("json"), reflect.ValueOf(u).Field(i))
}
// Name: name = Alice
// Age: age = 30
```

---

### 70. How do you dynamically set a struct field using reflection?

**Answer:**

```go
func setField(obj interface{}, fieldName string, value interface{}) error {
    rv := reflect.ValueOf(obj)
    if rv.Kind() != reflect.Ptr || rv.Elem().Kind() != reflect.Struct {
        return errors.New("expected pointer to struct")
    }
    fv := rv.Elem().FieldByName(fieldName)
    if !fv.IsValid()    { return fmt.Errorf("field %s not found", fieldName) }
    if !fv.CanSet()     { return fmt.Errorf("field %s cannot be set", fieldName) }
    fv.Set(reflect.ValueOf(value))
    return nil
}

type Config struct{ Port int }
cfg := &Config{}
setField(cfg, "Port", 8080)
fmt.Println(cfg.Port) // 8080
```

---

### 71. When should you use reflection in Go?

**Answer:**

| Appropriate Use | Poor Use |
|----------------|----------|
| Frameworks (JSON, ORM, DI) | Business logic |
| Generic utilities (marshal/unmarshal) | Simple operations on known types |
| Struct tag inspection | Code that can use interfaces |
| CLI argument binding | Hot paths (reflection is 10–100× slower) |

Prefer interfaces over reflection whenever possible.

---

## JSON Handling

### 72. How do you handle optional fields in JSON?

**Answer:**

```go
type User struct {
    Name    string  `json:"name"`                       // always included
    Email   string  `json:"email,omitempty"`             // omitted if empty string
    Age     *int    `json:"age,omitempty"`               // omitted if nil pointer
    Address *string `json:"address,omitempty"`
}

u := User{Name: "Alice"}
data, _ := json.Marshal(u)
// {"name":"Alice"}  — email, age, address omitted
```

---

### 73. How do you implement custom JSON marshaling?

**Answer:**

```go
type Color int

const (
    Red Color = iota
    Green
    Blue
)

func (c Color) MarshalJSON() ([]byte, error) {
    names := map[Color]string{Red: "RED", Green: "GREEN", Blue: "BLUE"}
    name, ok := names[c]
    if !ok { return nil, fmt.Errorf("unknown color: %d", c) }
    return json.Marshal(name)
}

func (c *Color) UnmarshalJSON(data []byte) error {
    var s string
    if err := json.Unmarshal(data, &s); err != nil { return err }
    codes := map[string]Color{"RED": Red, "GREEN": Green, "BLUE": Blue}
    code, ok := codes[s]
    if !ok { return fmt.Errorf("unknown color: %s", s) }
    *c = code
    return nil
}
```

---

### 74. What is `json.RawMessage`?

**Answer:**
`json.RawMessage` delays decoding of a JSON field — useful for polymorphic payloads:

```go
type Event struct {
    Type    string          `json:"type"`
    Payload json.RawMessage `json:"payload"` // decode later based on Type
}

var ev Event
json.Unmarshal(data, &ev)

switch ev.Type {
case "order":
    var order OrderPayload
    json.Unmarshal(ev.Payload, &order)
case "payment":
    var payment PaymentPayload
    json.Unmarshal(ev.Payload, &payment)
}
```

---

## Advanced Error Handling

### 75. What is `errors.Join` (Go 1.20+)?

**Answer:**
`errors.Join` wraps multiple errors into one, all accessible via `errors.Is` and `errors.As`:

```go
var errs []error
for _, item := range items {
    if err := validate(item); err != nil {
        errs = append(errs, err)
    }
}
if len(errs) > 0 {
    return errors.Join(errs...)  // joined errors, all unwrappable
}
```

---

### 76. What is the difference between `fmt.Errorf("%s", err)` and `fmt.Errorf("%w", err)`?

**Answer:**

```go
// %s — creates new error with string; original error NOT preserved
err1 := fmt.Errorf("wrapped: %s", originalErr)
errors.Is(err1, originalErr) // false — chain broken

// %w — wraps original error; preserved in chain
err2 := fmt.Errorf("wrapped: %w", originalErr)
errors.Is(err2, originalErr) // true — chain intact
```

Always use `%w` when wrapping errors to preserve `errors.Is`/`errors.As` behavior.

---

## Go Scheduler Deep Dive

### 77. What happens when a goroutine is blocked on I/O?

**Answer:**
When a goroutine blocks on I/O (e.g., reading from a network socket):
1. Go runtime detects the block via `netpoll` (epoll/kqueue)
2. The goroutine is parked (moved off its P's run queue)
3. The OS thread (M) is released to run other goroutines
4. When I/O completes, the goroutine is rescheduled on an available P

This is how Go achieves lightweight concurrency — goroutines don't hold OS threads while waiting.

---

### 78. What is preemption in Go's scheduler?

**Answer:**
Go uses **cooperative preemption** — goroutines yield at certain points (function calls, channel operations, system calls). Since Go 1.14, **asynchronous preemption** allows the runtime to interrupt goroutines even in tight loops using signals, preventing one goroutine from starving others.

---

### 79. What is GOMAXPROCS?

**Answer:**
`GOMAXPROCS` sets the maximum number of OS threads that can execute Go code simultaneously (number of logical processors P):

```go
runtime.GOMAXPROCS(4)        // use 4 logical processors
n := runtime.GOMAXPROCS(0)  // read current value (0 = query only)
```

Default: number of logical CPUs. For I/O-bound work, increasing slightly helps. For CPU-bound, stay at CPU count.

---

## Memory

### 80. What is `runtime.GC()` and when should you use it?

**Answer:**
`runtime.GC()` triggers a garbage collection cycle. In production, **never call it** — the GC is self-tuning. Use it only in tests/benchmarks to force a clean GC state before measurement.

---

### 81. What is `runtime.ReadMemStats`?

**Answer:**
Reports current memory usage metrics:

```go
var stats runtime.MemStats
runtime.ReadMemStats(&stats)
fmt.Printf("HeapAlloc: %d KB\n", stats.HeapAlloc/1024)
fmt.Printf("HeapSys: %d KB\n", stats.HeapSys/1024)
fmt.Printf("NumGC: %d\n", stats.NumGC)
fmt.Printf("PauseNs: %v\n", stats.PauseNs[(stats.NumGC+255)%256])
```

---

## Advanced Testing

### 82. What is `httptest` package?

**Answer:**
`net/http/httptest` provides utilities for testing HTTP handlers without starting a real server:

```go
func TestHandler(t *testing.T) {
    req := httptest.NewRequest(http.MethodGet, "/users/1", nil)
    w := httptest.NewRecorder()

    handler := NewUserHandler(mockService)
    handler.GetUser(w, req)

    resp := w.Result()
    if resp.StatusCode != http.StatusOK {
        t.Errorf("want 200, got %d", resp.StatusCode)
    }
}
```

---

### 83. What is fuzzing in Go (1.18+)?

**Answer:**
Fuzzing automatically generates random inputs to find bugs:

```go
func FuzzParseDate(f *testing.F) {
    f.Add("2024-01-15")  // seed corpus
    f.Add("not-a-date")

    f.Fuzz(func(t *testing.T, s string) {
        // Should never panic — only return error
        _, err := time.Parse("2006-01-02", s)
        _ = err // error is ok, panic is not
    })
}
```

Run: `go test -fuzz=FuzzParseDate -fuzztime=30s`

---

### 84. What is `go vet` and what does it check?

**Answer:**
`go vet` is a static analysis tool that reports suspicious code patterns:

- Incorrect format verb (e.g., `fmt.Printf("%d", "string")`)
- Unreachable code
- Goroutine lock copying (`sync.Mutex` copied by value)
- Missing `Error()` return from error
- Struct tags with wrong syntax

Run: `go vet ./...`

---

### 85. What is `golangci-lint`?

**Answer:**
`golangci-lint` is the standard Go linting runner that runs 50+ linters in parallel:

| Linter | Checks |
|--------|-------|
| `errcheck` | Unhandled errors |
| `govet` | Standard `go vet` checks |
| `staticcheck` | Advanced static analysis |
| `gosec` | Security issues |
| `revive` | Style guidelines |
| `unused` | Unused code |

---

## HTTP Client

### 86. How do you make an HTTP request in Go?

**Answer:**

```go
client := &http.Client{Timeout: 10 * time.Second}

req, _ := http.NewRequestWithContext(ctx, http.MethodGet, "https://api.example.com/users", nil)
req.Header.Set("Authorization", "Bearer "+token)

resp, err := client.Do(req)
if err != nil { return fmt.Errorf("http request: %w", err) }
defer resp.Body.Close()

if resp.StatusCode != http.StatusOK {
    return fmt.Errorf("unexpected status: %d", resp.StatusCode)
}

var result UserResponse
json.NewDecoder(resp.Body).Decode(&result)
```

Always: set `Timeout`, pass `context`, close response body, check status code.

---

### 87. Why should you reuse `http.Client`?

**Answer:**
`http.Client` manages a connection pool (`http.Transport`). Creating a new client per request:
- Skips connection reuse (new TCP handshake per request)
- Skips TLS session reuse (new TLS handshake per request)
- Creates idle goroutines per connection

**Use a package-level singleton:**
```go
var httpClient = &http.Client{
    Timeout: 10 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
    },
}
```

---

### 88. What is the `net/http` `http.ServeMux` vs third-party routers?

**Answer:**

| Feature | `http.ServeMux` | `chi` | `gin` |
|---------|----------------|-------|-------|
| Path params | ❌ (Go 1.22 adds limited support) | ✅ `:id` | ✅ `:id` |
| Middleware | Manual | ✅ Native | ✅ Native |
| Request grouping | ❌ | ✅ | ✅ |
| Performance | Fast | Fast | Very fast |
| Standard library | ✅ | ❌ | ❌ |

Go 1.22 added pattern matching to `ServeMux`: `{method} /path/{param}` — closing the gap with third-party routers.

---

### 89. What is Go's `log/slog` package (Go 1.21)?

**Answer:**
`log/slog` is the standard library's structured logging package:

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))

logger.Info("user created",
    slog.String("user_id", "123"),
    slog.Int("age", 30),
    slog.Duration("latency", 45*time.Millisecond),
)
// {"time":"...","level":"INFO","msg":"user created","user_id":"123","age":30,"latency":45000000}
```

Supports: JSON and text handlers, log levels, custom handlers, context attributes.

---

### 90. What is `slices` package in Go 1.21+?

**Answer:**

```go
import "slices"

nums := []int{3, 1, 4, 1, 5}
slices.Sort(nums)                         // sort in place
idx, found := slices.BinarySearch(nums, 4) // binary search after sorting
slices.Contains(nums, 5)                  // true
slices.Reverse(nums)                      // reverse in place
unique := slices.Compact(nums)            // remove consecutive duplicates
slices.Max(nums)                          // maximum value
slices.Min(nums)                          // minimum value
```

---

### 91. What is the loop variable fix in Go 1.22?

**Answer:**
Before Go 1.22, loop variables were reused across iterations — the classic goroutine closure trap:

```go
// Pre-1.22 (all goroutines print 3)
for i := 0; i < 3; i++ {
    go func() { fmt.Println(i) }() // captures shared i
}

// Go 1.22+: each iteration gets its own i copy
for i := 0; i < 3; i++ {
    go func() { fmt.Println(i) }() // prints 0, 1, 2 (correctly)
}
```

---

### 92. What is `range` over integers in Go 1.22?

**Answer:**

```go
// Go 1.22+: range over integer directly
for i := range 5 {
    fmt.Println(i) // 0, 1, 2, 3, 4
}

// Equivalent to
for i := 0; i < 5; i++ {
    fmt.Println(i)
}
```

---

### 93. How is `errors.Is` different from `==` for error comparison?

**Answer:**
`errors.Is` traverses the entire error chain (via `Unwrap()`), correctly matching wrapped errors:

```go
var ErrNotFound = errors.New("not found")

// Wrapped error
err := fmt.Errorf("get user: %w", ErrNotFound)

err == ErrNotFound          // false — wrapped
errors.Is(err, ErrNotFound) // true — unwraps and matches
```

---

### 94. What is `errors.As` used for?

**Answer:**
`errors.As` finds the first error in the chain that matches a target type:

```go
type DBError struct {
    Code    int
    Message string
}
func (e *DBError) Error() string { return fmt.Sprintf("db error %d: %s", e.Code, e.Message) }

err := fmt.Errorf("query: %w", &DBError{Code: 1062, Message: "duplicate key"})

var dbErr *DBError
if errors.As(err, &dbErr) {
    fmt.Println("DB error code:", dbErr.Code) // 1062
}
```

---

### 95. What is `context.Background()` vs `context.TODO()`?

**Answer:**

- `context.Background()` — the root context; use in `main()`, top-level tests, startup code
- `context.TODO()` — placeholder when you know a context is needed but haven't plumbed it yet

Both are never cancelled and have no values or deadline. The distinction is purely semantic — helps grep for places that need proper context plumbing later.

---
