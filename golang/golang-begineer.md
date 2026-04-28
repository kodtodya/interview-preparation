# Go Interview Questions — Beginner

---

## Basics

### 1. What is Golang and why is it used?

**Answer:**
Go is a **statically typed, compiled language** created by Google. It is widely used because it offers:

- Fast compilation
- Built-in concurrency via goroutines
- Simple and readable syntax
- A strong standard library
- Good performance
- Ideal for microservices and cloud-native applications

---

### 2. Why choose Go over Java for microservices?

**Answer:**

- Lower memory footprint
- Faster startup time
- Single binary deployment (no JVM needed)
- Native concurrency without complex thread management
- Ideal for infrastructure and network services

---

### 3. What is `package main`?

**Answer:**
`package main` is the entry point package for any executable Go program. Every Go program that needs to be run as a binary must have `package main` and a `main()` function.

---

### 4. What is the `main()` function?

**Answer:**
Program execution starts in `main()`. It is the entry point of a Go executable. There can be only one `main()` function per program.

---

### 5. What is `import` in Go?

**Answer:**
`import` is used to include external or standard library packages into a file.

```go
import (
    "fmt"
    "net/http"
)
```

---

## Variables & Constants

### 6. What is the difference between `var` and `:=`?

**Answer:**

- `var` is used for package-level or explicit type declarations
- `:=` is shorthand declaration and assignment, usable only inside functions

```go
var name string = "Go"
name := "Go"  // shorthand
```

---

### 7. Can we declare multiple variables at once?

**Answer:**
Yes.

```go
var a, b int = 1, 2
x, y := "hello", true
```

---

### 8. What are constants in Go?

**Answer:**
Constants are immutable values declared with `const`. They are evaluated at compile time.

```go
const Pi = 3.14
const AppName = "MyApp"
```

---

### 9. Can constants be computed at runtime?

**Answer:**
No. Constants in Go are compile-time only. They cannot depend on values computed at runtime.

---

### 10. What is `iota`?

**Answer:**
`iota` is a special identifier in Go used inside `const` blocks. It auto-increments from 0 for each constant declaration.

```go
const (
    A = iota // 0
    B        // 1
    C        // 2
)
```

---

## Data Types

### 11. What are the basic data types in Go?

**Answer:**

- Integer: `int`, `int8`, `int16`, `int32`, `int64`
- Float: `float32`, `float64`
- Boolean: `bool`
- String: `string`
- Byte: `byte` (alias for `uint8`)
- Rune: `rune` (alias for `int32`, represents a Unicode code point)

---

### 12. What is a `rune`?

**Answer:**
`rune` is an alias for `int32` and represents a Unicode character (code point). It is used when working with multi-byte characters (UTF-8).

```go
var r rune = 'A'
```

---

### 13. What is a `byte`?

**Answer:**
`byte` is an alias for `uint8`. It represents a single byte of data, typically used when working with raw binary data or ASCII characters.

---

### 14. What is the difference between `string` and `[]byte`?

**Answer:**

- `string` is **immutable** — you cannot modify characters in place
- `[]byte` is **mutable** — you can modify individual bytes

```go
s := "hello"
b := []byte(s)
b[0] = 'H'
```

---

### 15. What is type conversion in Go?

**Answer:**
Go requires **explicit type conversion** — there is no implicit casting.

```go
var x float64 = 3.14
var y int = int(x)
```

---

## Control Flow

### 16. Does Go have a `while` loop?

**Answer:**
No. Go only has `for`, but it can be used as a `while` loop:

```go
for condition {
    // ...
}
```

---

### 17. What are the different forms of the `for` loop?

**Answer:**

```go
// Classic
for i := 0; i < 10; i++ {}

// Condition only (while-style)
for x > 0 {}

// Infinite loop
for {}

// Range loop
for i, v := range slice {}
```

---

### 18. What is `switch` in Go?

**Answer:**
`switch` is a multi-condition branching construct. Each case is matched top-down and does not fall through by default.

```go
switch x {
case 1:
    fmt.Println("one")
case 2:
    fmt.Println("two")
default:
    fmt.Println("other")
}
```

---

### 19. Does Go's `switch` need a `break` statement?

**Answer:**
No. Go's `switch` cases break automatically. You must explicitly use `fallthrough` to continue to the next case.

---

### 20. What is `fallthrough` in Go?

**Answer:**
`fallthrough` forces execution to continue into the next `switch` case, regardless of its condition.

```go
switch x {
case 1:
    fmt.Println("one")
    fallthrough
case 2:
    fmt.Println("two") // also executed when x == 1
}
```

---

## Functions

### 21. Can functions return multiple values?

**Answer:**
Yes. Go functions can return multiple values, which is commonly used for returning a result and an error.

```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

---

### 22. What are named return values?

**Answer:**
Named return values are variables declared in the function signature. A bare `return` returns these named values.

```go
func minMax(arr []int) (min, max int) {
    min, max = arr[0], arr[0]
    for _, v := range arr {
        if v < min { min = v }
        if v > max { max = v }
    }
    return
}
```

---

### 23. What is a variadic function?

**Answer:**
A variadic function accepts a variable number of arguments of the same type using `...`.

```go
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}
sum(1, 2, 3, 4)
```

---

### 24. Can functions be passed as arguments?

**Answer:**
Yes. Functions are first-class citizens in Go and can be passed as arguments, returned from functions, and assigned to variables.

```go
func apply(f func(int) int, x int) int {
    return f(x)
}
```

---

### 25. What is an anonymous function?

**Answer:**
An anonymous function is a function without a name. It can be defined inline and immediately invoked or assigned to a variable.

```go
add := func(a, b int) int {
    return a + b
}
fmt.Println(add(2, 3))
```

---

## Pointers

### 26. What is a pointer?

**Answer:**
A pointer stores the memory address of a variable rather than the value itself.

---

### 27. How do you declare a pointer?

**Answer:**

```go
var p *int      // pointer to int, nil by default
x := 42
p = &x          // p holds the address of x
fmt.Println(*p) // dereference: prints 42
```

---

### 28. What is the `&` operator?

**Answer:**
`&` is the address-of operator. It returns a pointer to the variable.

```go
x := 10
p := &x // p is *int pointing to x
```

---

### 29. What is the `*` operator?

**Answer:**
`*` is the dereference operator. It retrieves the value stored at the pointer's address.

```go
fmt.Println(*p) // prints the value at address p
```

---

### 30. Does Go support pointer arithmetic?

**Answer:**
No. Go does not support pointer arithmetic (unlike C/C++). This improves safety and prevents common memory bugs.

---

## Arrays & Slices

### 31. What is the difference between an array and a slice?

**Answer:**

- **Array**: Fixed size, value type
- **Slice**: Dynamic size, reference type built on top of an array

```go
arr := [3]int{1, 2, 3}  // array
sl := []int{1, 2, 3}    // slice
```

A slice contains: a **pointer** to the underlying array, a **length**, and a **capacity**.

---

### 32. What are zero values in Go?

**Answer:**
Variables are automatically initialized to their zero value if not explicitly set:

```go
int     → 0
float64 → 0.0
string  → ""
bool    → false
pointer → nil
slice   → nil
map     → nil
```

This prevents uninitialized garbage values.

---

### 33. How do you create a slice from an array?

**Answer:**

```go
arr := [5]int{1, 2, 3, 4, 5}
sl := arr[1:3] // [2, 3]
```

---

### 34. What is slice capacity?

**Answer:**
Capacity is the maximum number of elements a slice can hold before needing a reallocation (i.e., the number of elements from the slice's start pointer to the end of the underlying array).

---

### 35. What is `append()` and what happens when a slice exceeds capacity?

**Answer:**
`append()` adds elements to a slice. If the slice exceeds its capacity, Go allocates a new, larger underlying array (usually double the capacity), copies existing elements, and returns the new slice.

```go
s := []int{1, 2}
s = append(s, 3) // may allocate new array
```

---

## Maps

### 36. What is a map?

**Answer:**
A map is a built-in key-value data structure (hash table) in Go.

---

### 37. What is the difference between `new()` and `make()`?

**Answer:**

- `new(T)` allocates memory for type T and returns a pointer (`*T`). The value is zeroed.
- `make()` initializes slices, maps, and channels (returns the type itself, not a pointer).

```go
p := new(int)               // *int, value is 0
m := make(map[string]int)   // initialized map
```

---

### 38. How do you create a map?

**Answer:**

```go
m := make(map[string]int)
m["score"] = 100
```

---

### 39. What happens when you access a missing key in a map?

**Answer:**
The zero value for the value type is returned. No panic occurs.

```go
m := map[string]int{}
fmt.Println(m["missing"]) // 0
```

---

### 40. How do you check if a key exists in a map?

**Answer:**
Use the two-value assignment form:

```go
val, ok := m["key"]
if ok {
    fmt.Println("found:", val)
}
```

---

### 41. Are maps thread-safe in Go?

**Answer:**
No. Concurrent reads are safe, but concurrent writes (or a mix of reads and writes) cause a panic. Use `sync.RWMutex` or `sync.Map` for concurrent access.

---

## Structs

### 42. What is a struct?

**Answer:**
A struct is a composite data type that groups named fields together under one type.

```go
type User struct {
    Name string
    Age  int
}
```

---

### 43. How do you initialize a struct?

**Answer:**

```go
u := User{Name: "Alice", Age: 30}
// or
var u User
u.Name = "Bob"
```

---

### 44. Can structs have methods?

**Answer:**
Yes. Methods are functions with a receiver type.

```go
func (u User) Greet() string {
    return "Hello, " + u.Name
}
```

---

### 45. What is the difference between a struct and a class?

**Answer:**
Go does not have classes. Structs in Go:

- Do not support inheritance (use embedding instead)
- Have no access modifiers — capitalized fields are exported, lowercase are unexported
- Behavior is added via methods, not built into a class definition

---

### 46. Can structs be compared?

**Answer:**
Yes, if all fields are comparable types (no slices, maps, or functions). Two structs of the same type are equal if all their fields are equal.

```go
a := User{Name: "A", Age: 1}
b := User{Name: "A", Age: 1}
fmt.Println(a == b) // true
```

---

## Miscellaneous

### 47. What is `defer`?

**Answer:**
`defer` schedules a function call to execute when the surrounding function returns, regardless of how it returns. Deferred calls are executed in LIFO order.

Used for cleanup:

```go
file, _ := os.Open("data.txt")
defer file.Close()
```

---

### 48. What is the zero-value initialization advantage?

**Answer:**
Go automatically initializes all variables to their zero values, eliminating the risk of reading uninitialized garbage memory — a common source of bugs in languages like C.

---

### 49. What is the blank identifier `_`?

**Answer:**
`_` is used to discard values that you don't need.

```go
val, _ := strconv.Atoi("42") // ignore error
for _, v := range items {}   // ignore index
```

---

### 50. What are Go's visibility rules?

**Answer:**
Exported (public): identifiers starting with a **capital letter** are accessible outside the package.
Unexported (private): identifiers starting with a **lowercase letter** are only accessible within the same package.

```go
type User struct {
    Name string // exported
    age  int    // unexported
}
```

---

### 51. What is `gofmt`?

**Answer:**
`gofmt` is Go's official code formatting tool. It enforces a consistent code style automatically, eliminating formatting debates in teams.

```bash
gofmt -w main.go
```

---

### 52. What are identifiers in Go?

**Answer:**
Identifiers are names given to variables, functions, types, constants, and packages. They must start with a letter or underscore and can contain letters, digits, and underscores.

---

### 53. What are keywords in Go?

**Answer:**
Go has 25 reserved keywords that cannot be used as identifiers:

```
break    default     func    interface  select
case     defer       go      map        struct
chan     else        goto    package    switch
const    fallthrough if      range      type
continue for         import  return     var
```

---

---

## Go Modules & Package Management

### 54. What is a Go module?

**Answer:**
A module is a collection of Go packages versioned together. Defined by a `go.mod` file at the root.

```bash
go mod init github.com/myorg/myapp   # creates go.mod
go get github.com/gin-gonic/gin      # adds dependency
go mod tidy                          # remove unused dependencies
```

---

### 55. What are the key fields in `go.mod`?

**Answer:**

```
module github.com/myorg/myapp   ← module path
go 1.21                         ← minimum Go version

require (
    github.com/gin-gonic/gin v1.9.1   ← direct dependency
    github.com/stretchr/testify v1.8.4
)
```

`go.sum` contains cryptographic hashes of downloaded modules for verification.

---

### 56. What is the `replace` directive in `go.mod`?

**Answer:**
`replace` swaps a module dependency with a local path or different version — useful for local development:

```
replace github.com/myorg/mylib => ../mylib
replace golang.org/x/net v0.7.0 => golang.org/x/net v0.6.0
```

---

### 57. What is the difference between `go get` and `go mod tidy`?

**Answer:**

- `go get pkg@version` — adds or upgrades a specific dependency in `go.mod`
- `go mod tidy` — removes unused imports from `go.mod`/`go.sum` and adds missing ones

---

### 58. What is a Go workspace (`go.work`)?

**Answer:**
Go workspaces (Go 1.18+) allow working with multiple modules simultaneously without `replace` directives:

```bash
go work init ./module-a ./module-b
# Creates go.work referencing both local modules
```

```
use (
    ./module-a
    ./module-b
)
```

---

## Testing in Go

### 59. How do you write a basic test in Go?

**Answer:**
Test files end in `_test.go`; test functions begin with `Test`:

```go
// math.go
func Add(a, b int) int { return a + b }

// math_test.go
func TestAdd(t *testing.T) {
    got := Add(2, 3)
    if got != 5 {
        t.Errorf("Add(2,3) = %d, want 5", got)
    }
}
```

Run: `go test ./...`

---

### 60. What is a table-driven test?

**Answer:**
Table-driven tests define multiple test cases in a slice and run them in a loop — the idiomatic Go testing pattern:

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive", 2, 3, 5},
        {"negative", -1, -1, -2},
        {"zero", 0, 0, 0},
    }
    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            got := Add(tc.a, tc.b)
            if got != tc.expected {
                t.Errorf("Add(%d,%d) = %d, want %d", tc.a, tc.b, got, tc.expected)
            }
        })
    }
}
```

---

### 61. How do you write a benchmark in Go?

**Answer:**
Benchmark functions start with `Benchmark` and use `*testing.B`:

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(2, 3)
    }
}
```

Run: `go test -bench=. -benchmem ./...`

`b.N` is automatically adjusted by the testing framework to produce stable results.

---

### 62. What is `t.Parallel()` in Go tests?

**Answer:**
`t.Parallel()` marks a test to run in parallel with other tests that also call `t.Parallel()`:

```go
func TestSomething(t *testing.T) {
    t.Parallel()  // marks this test as parallel-safe
    // ...
}
```

Use inside `t.Run` subtests to run table-driven cases in parallel:

```go
for _, tc := range tests {
    tc := tc  // capture loop variable!
    t.Run(tc.name, func(t *testing.T) {
        t.Parallel()
        // ...
    })
}
```

---

### 63. How do you mock dependencies in Go tests?

**Answer:**
Define interfaces for dependencies and provide test doubles:

```go
// Interface
type UserRepository interface {
    FindByID(ctx context.Context, id int64) (*User, error)
}

// Mock implementation for tests
type MockUserRepo struct {
    users map[int64]*User
}
func (m *MockUserRepo) FindByID(_ context.Context, id int64) (*User, error) {
    u, ok := m.users[id]
    if !ok { return nil, ErrNotFound }
    return u, nil
}

// Test using the mock
func TestGetUser(t *testing.T) {
    repo := &MockUserRepo{users: map[int64]*User{1: {ID: 1, Name: "Alice"}}}
    svc := NewUserService(repo)
    u, err := svc.GetUser(context.Background(), 1)
    // assert...
}
```

Popular mock libraries: `github.com/stretchr/testify/mock`, `github.com/golang/mock`.

---

## Type System

### 64. What is the difference between a type alias and a defined type?

**Answer:**

```go
type Celsius float64      // defined type — new distinct type
type Fahrenheit = float64 // type alias — same type, another name

var c Celsius = 100
var f float64 = float64(c) // explicit conversion needed for defined type

type F = float64
var x F = 3.14
var y float64 = x // no conversion needed for alias
```

Defined types do not inherit the methods of the original type. Type aliases share all methods.

---

### 65. What is a type switch?

**Answer:**
A type switch tests the dynamic type of an interface value:

```go
func describe(i interface{}) string {
    switch v := i.(type) {
    case int:
        return fmt.Sprintf("int: %d", v)
    case string:
        return fmt.Sprintf("string: %q", v)
    case bool:
        return fmt.Sprintf("bool: %v", v)
    case nil:
        return "nil"
    default:
        return fmt.Sprintf("unknown type: %T", v)
    }
}
```

---

### 66. What is the `Stringer` interface?

**Answer:**
`fmt.Stringer` is an interface with one method `String() string`. Implementing it lets you control how a type is printed with `fmt.Println`, `%s`, `%v`:

```go
type Point struct{ X, Y int }

func (p Point) String() string {
    return fmt.Sprintf("(%d, %d)", p.X, p.Y)
}

p := Point{3, 4}
fmt.Println(p)        // (3, 4)
fmt.Printf("%v\n", p) // (3, 4)
```

---

### 67. What are `io.Reader` and `io.Writer`?

**Answer:**
Core interfaces of Go's I/O model:

```go
type Reader interface { Read(p []byte) (n int, err error) }
type Writer interface { Write(p []byte) (n int, err error) }
```

Anything that reads (`os.File`, `strings.Reader`, HTTP response body, bufio.Reader) implements `io.Reader`. Anything that writes implements `io.Writer`. This composability is powerful — functions accept interfaces, not concrete types.

```go
func processData(r io.Reader) {
    scanner := bufio.NewScanner(r)
    for scanner.Scan() { fmt.Println(scanner.Text()) }
}

// Works with any source:
processData(os.Stdin)
processData(strings.NewReader("hello\nworld"))
processData(resp.Body) // HTTP response
```

---

## Panic, Recover, and Error Handling

### 68. What is `panic` in Go?

**Answer:**
`panic` stops normal execution and begins unwinding the stack, running deferred functions along the way. If no `recover` is called, the program crashes with a stack trace.

```go
func divide(a, b int) int {
    if b == 0 { panic("division by zero") }
    return a / b
}
```

Use `panic` for programmer errors (invalid state, impossible conditions). Use `error` for expected failures.

---

### 69. What is `recover` and when do you use it?

**Answer:**
`recover()` stops a panicking goroutine and returns the panic value. It must be called inside a deferred function:

```go
func safeDiv(a, b int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered from panic: %v", r)
        }
    }()
    return a / b, nil
}
```

Use `recover` in:
- HTTP handler middleware (prevent one bad request from crashing the server)
- Top-level goroutine recovery
- Library code that wraps panics as errors

---

### 70. What is a sentinel error in Go?

**Answer:**
A sentinel error is a package-level variable used to signal a specific, known error condition:

```go
var (
    ErrNotFound    = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
)

func FindUser(id int) (*User, error) {
    if id <= 0 { return nil, ErrNotFound }
    // ...
}

// Caller
if errors.Is(err, ErrNotFound) { return http.StatusNotFound }
```

---

### 71. How do you create a custom error type in Go?

**Answer:**

```go
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error on field %s: %s", e.Field, e.Message)
}

// Usage
func validateAge(age int) error {
    if age < 0 { return &ValidationError{Field: "age", Message: "must be non-negative"} }
    return nil
}

// Unwrap with errors.As
var valErr *ValidationError
if errors.As(err, &valErr) {
    fmt.Println("invalid field:", valErr.Field)
}
```

---

## Go Version History

### 72. What are the key features introduced in major Go versions?

**Answer:**

| Version | Year | Key Features |
|---------|------|-------------|
| **Go 1.11** | 2018 | Modules (experimental), WebAssembly |
| **Go 1.13** | 2019 | Error wrapping (`%w`, `errors.Is`, `errors.As`), module proxy on by default |
| **Go 1.14** | 2020 | Overlapping interface methods, `defer` performance improved |
| **Go 1.16** | 2021 | `go:embed` directive, `io/fs` package, `go install pkg@version` |
| **Go 1.17** | 2021 | Module graph pruning, register-based calling convention |
| **Go 1.18** | 2022 | **Generics** (type parameters), fuzzing built-in, workspace mode |
| **Go 1.19** | 2022 | `atomic.Bool/Int32/Int64/Pointer`, softmemory limit |
| **Go 1.20** | 2023 | Comparable types in generics, multiple errors wrapping (`errors.Join`), PGO preview |
| **Go 1.21** | 2023 | `log/slog` package, `slices`/`maps` packages, `min`/`max` builtins, WASI support |
| **Go 1.22** | 2024 | Loop variable semantics fix (no more closure trap!), `range` over integers |
| **Go 1.23** | 2024 | Iterator functions (`range` over functions), `unique` package, timer improvements |

---

### 73. What is the `go:embed` directive?

**Answer:**
`//go:embed` embeds static files directly into the Go binary at compile time:

```go
import _ "embed"
import "embed"

//go:embed config.yaml
var configData []byte

//go:embed static/*
var staticFiles embed.FS

// Read from embedded FS
data, _ := staticFiles.ReadFile("static/index.html")
```

Eliminates the need to ship separate config/template/asset files alongside the binary.

---

## Generics (Go 1.18+)

### 74. What are generics in Go?

**Answer:**
Generics allow you to write functions and types that work with **any type satisfying a constraint**, without code duplication:

```go
// Without generics — need separate functions
func MaxInt(a, b int) int     { if a > b { return a }; return b }
func MaxFloat(a, b float64) float64 { if a > b { return a }; return b }

// With generics
func Max[T constraints.Ordered](a, b T) T {
    if a > b { return a }
    return b
}

// Works for any ordered type
Max(3, 5)         // int
Max(3.14, 2.71)   // float64
Max("b", "a")     // string
```

---

### 75. What is a type constraint in Go generics?

**Answer:**
A constraint defines what types are allowed for a type parameter. It is an interface:

```go
// Built-in constraint
type Ordered interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
    ~float32 | ~float64 | ~string
}

// Custom constraint
type Number interface {
    ~int | ~int32 | ~int64 | ~float32 | ~float64
}

func Sum[T Number](nums []T) T {
    var total T
    for _, n := range nums { total += n }
    return total
}

Sum([]int{1, 2, 3})          // 6
Sum([]float64{1.1, 2.2})     // 3.3
```

---

### 76. What is `~T` in a Go generic constraint?

**Answer:**
`~T` means the constraint includes `T` **and all types that have T as their underlying type**:

```go
type Celsius float64
type Fahrenheit float64

// Without ~, Celsius wouldn't satisfy
type FloatNumber interface { ~float64 }

func double[T FloatNumber](v T) T { return v * 2 }

double(Celsius(100))     // works — Celsius underlying type is float64
double(Fahrenheit(32))   // works
```

---

### 77. How do you write a generic data structure in Go?

**Answer:**

```go
// Generic stack
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(item T)  { s.items = append(s.items, item) }
func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.items) == 0 { return zero, false }
    top := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return top, true
}
func (s *Stack[T]) Len() int { return len(s.items) }

// Usage
s := Stack[int]{}
s.Push(1); s.Push(2); s.Push(3)
v, _ := s.Pop() // 3
```

---

## Formatting & Standard Library

### 78. What are common `fmt` format verbs?

**Answer:**

| Verb | Description | Example |
|------|-------------|---------|
| `%v` | Default format | `{3 4}` |
| `%+v` | Struct with field names | `{X:3 Y:4}` |
| `%#v` | Go syntax representation | `main.Point{X:3, Y:4}` |
| `%T` | Type of value | `main.Point` |
| `%d` | Base 10 integer | `42` |
| `%b` | Binary | `101010` |
| `%x` | Hex lowercase | `2a` |
| `%f` | Floating point | `3.140000` |
| `%.2f` | Float 2 decimal places | `3.14` |
| `%s` | String | `hello` |
| `%q` | Quoted string | `"hello"` |
| `%p` | Pointer address | `0xc0000b4010` |
| `%w` | Wrap error (fmt.Errorf) | — |

---

### 79. What are common `strings` package functions?

**Answer:**

```go
strings.Contains("foobar", "bar")       // true
strings.HasPrefix("foobar", "foo")      // true
strings.HasSuffix("foobar", "bar")      // true
strings.Index("foobar", "bar")          // 3
strings.Count("cheese", "e")            // 3
strings.Replace("foo", "o", "0", -1)   // "f00" (-1 = all)
strings.ToUpper("hello")               // "HELLO"
strings.ToLower("HELLO")               // "hello"
strings.TrimSpace("  hello  ")         // "hello"
strings.Split("a,b,c", ",")            // ["a", "b", "c"]
strings.Join([]string{"a","b"}, "-")   // "a-b"
strings.Builder// efficient string construction
```

---

### 80. How do you convert between types in Go's standard library?

**Answer:**

```go
// int ↔ string
s := strconv.Itoa(42)            // int → string: "42"
n, err := strconv.Atoi("42")    // string → int: 42

// float ↔ string
s := strconv.FormatFloat(3.14, 'f', 2, 64) // "3.14"
f, _ := strconv.ParseFloat("3.14", 64)      // 3.14

// bool ↔ string
s := strconv.FormatBool(true)   // "true"
b, _ := strconv.ParseBool("true") // true
```

---

### 81. What is `sync.Once`?

**Answer:**
`sync.Once` ensures a function is executed only once, regardless of how many goroutines call it:

```go
var instance *DB
var once sync.Once

func GetDB() *DB {
    once.Do(func() {
        instance = initDB()  // called exactly once
    })
    return instance
}
```

---

### 82. What is `sync.Pool`?

**Answer:**
`sync.Pool` is a pool of reusable objects that reduces GC pressure by recycling allocated objects:

```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

func handler(data []byte) string {
    buf := bufPool.Get().(*bytes.Buffer)
    defer func() { buf.Reset(); bufPool.Put(buf) }()
    buf.Write(data)
    return buf.String()
}
```

Objects in `sync.Pool` may be garbage-collected at any GC cycle — suitable for temporary short-lived reuse.

---

### 83. What are build tags (build constraints)?

**Answer:**
Build tags control which files are included in a build:

```go
//go:build linux && amd64   // include only on Linux AMD64
//go:build !windows         // exclude on Windows

// Old syntax (before Go 1.17)
// +build linux amd64
```

Common uses: OS-specific code, architecture-specific optimizations, excluding test helpers from production builds.

---

### 84. What is `go generate`?

**Answer:**
`go generate` runs commands specified by `//go:generate` directives in source files:

```go
//go:generate stringer -type=Status
//go:generate mockgen -source=service.go -destination=mock_service.go
```

Run with: `go generate ./...`

Used for: generating code from interfaces (mocks), generating `String()` methods for enums, generating protobuf code.

---

### 85. What is the `context.Value` use case and anti-pattern?

**Answer:**
`ctx.Value(key)` stores and retrieves request-scoped values (user ID, trace ID, locale):

```go
// Correct use: request-scoped metadata
type contextKey string
const userIDKey contextKey = "userID"

ctx = context.WithValue(ctx, userIDKey, user.ID)

// Retrieve
if uid, ok := ctx.Value(userIDKey).(int64); ok {
    log.Info("processing request", "user_id", uid)
}
```

**Anti-pattern:** Don't use `ctx.Value` to pass core business data (function parameters exist for that). Use it only for cross-cutting concerns like auth info, trace ID, request ID.

---

### 86. What is the difference between `os.Args` and flag package?

**Answer:**

```go
// os.Args: raw command-line arguments
prog := os.Args[0]  // program name
args := os.Args[1:] // all other arguments

// flag package: structured flag parsing
port := flag.Int("port", 8080, "HTTP server port")
host := flag.String("host", "localhost", "host to listen on")
flag.Parse()
// Usage: ./app -port=9090 -host=0.0.0.0
```

---

### 87. How do you read environment variables in Go?

**Answer:**

```go
dsn := os.Getenv("DATABASE_URL")            // "" if not set
dsn, ok := os.LookupEnv("DATABASE_URL")     // ok=false if not set
os.Setenv("KEY", "value")
os.Unsetenv("KEY")

// Pattern: with default
func env(key, defaultVal string) string {
    if v := os.Getenv(key); v != "" { return v }
    return defaultVal
}
```

---

### 88. What is a goroutine ID and can you get it?

**Answer:**
Go deliberately does **not expose goroutine IDs** — this discourages goroutine-local storage (which leads to complex, fragile code). If you need to correlate logging across calls in a goroutine, pass a `context.Context` with a request ID instead.

---

### 89. What is the `select` statement used for?

**Answer:**
`select` waits on multiple channel operations simultaneously, choosing whichever is ready first:

```go
select {
case msg := <-ch1:
    fmt.Println("ch1:", msg)
case msg := <-ch2:
    fmt.Println("ch2:", msg)
case <-time.After(5 * time.Second):
    fmt.Println("timeout")
case <-ctx.Done():
    fmt.Println("cancelled:", ctx.Err())
}
```

If multiple are ready, one is chosen at random. `default` case prevents blocking.

---

### 90. What is a done channel pattern?

**Answer:**
A done channel is used to signal goroutines to stop:

```go
func worker(done <-chan struct{}) {
    for {
        select {
        case <-done:
            return  // cleanly exit
        default:
            doWork()
        }
    }
}

done := make(chan struct{})
go worker(done)
// ... later:
close(done)  // signals all workers to stop
```

Closing the channel broadcasts the stop signal to all goroutines listening to `done`.

---

### 91. What is the difference between `make(chan T)` and `make(chan T, 1)`?

**Answer:**

```go
ch := make(chan int)    // unbuffered: send blocks until receiver ready
ch := make(chan int, 1) // buffered capacity 1: first send doesn't block
```

A buffer of size 1 is useful for "fire and forget" patterns where you want to send without waiting for the receiver, but only if the receiver is reasonably caught up.

---

### 92. What are common pitfalls with `defer` inside a loop?

**Answer:**
Defers inside a loop accumulate until the surrounding function returns — not the loop iteration:

```go
// BAD: files not closed until function returns
for _, path := range paths {
    f, _ := os.Open(path)
    defer f.Close()  // ← all defers stack up!
}

// GOOD: close in same scope using anonymous function
for _, path := range paths {
    func() {
        f, _ := os.Open(path)
        defer f.Close()  // deferred within anonymous function scope
        // use f
    }()
}
```

---

### 93. What is the `any` keyword in Go 1.18+?

**Answer:**
`any` is a built-in type alias for `interface{}`:

```go
var x interface{} = "hello"  // old style
var y any = "hello"          // new style (Go 1.18+)

func Process(data any) {     // cleaner signature
    // ...
}
```

They are identical — `any` is just more readable.

---

### 94. What is the difference between `new(T)` and `&T{}`?

**Answer:**

```go
p1 := new(int)      // allocates, returns *int, value is 0
p2 := new(MyStruct) // allocates, returns *MyStruct, fields are zero values

s1 := &MyStruct{}          // allocates zero-valued struct, returns pointer
s2 := &MyStruct{Name: "A"} // allocates with partial init, returns pointer
```

Both result in heap-allocated values. `&T{}` is more idiomatic for structs because you can set fields. `new()` is used for simple pointer creation.

---

### 95. What are Go's built-in functions?

**Answer:**

| Function | Purpose |
|----------|---------|
| `len(v)` | Length of array, slice, string, map, channel |
| `cap(v)` | Capacity of array, slice, channel |
| `make(T, args)` | Initialize slice, map, or channel |
| `new(T)` | Allocate zeroed value, return pointer |
| `append(s, elems)` | Append to slice |
| `copy(dst, src)` | Copy slice elements |
| `delete(m, key)` | Delete key from map |
| `close(ch)` | Close a channel |
| `panic(v)` | Start a panic |
| `recover()` | Stop a panic |
| `print`/`println` | Low-level print (no `fmt` import needed) |
| `complex(r,i)` | Create complex number |
| `real(c)`/`imag(c)` | Real/imaginary parts |
| `min(a,b)` | Minimum (Go 1.21+) |
| `max(a,b)` | Maximum (Go 1.21+) |
| `clear(m)` | Clear all map entries (Go 1.21+) |

---
