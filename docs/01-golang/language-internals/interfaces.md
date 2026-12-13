# Go Interfaces

## Contents

1. [The mental model](#1-the-mental-model)
2. [Declaring and satisfying interfaces](#2-declaring-and-satisfying-interfaces)
3. [Method sets: the pointer-receiver trap](#3-method-sets-the-pointer-receiver-trap)
4. [What an interface value really is (runtime layout)](#4-what-an-interface-value-really-is)
5. [The nil-interface trap](#5-the-nil-interface-trap)
6. [Type assertions and type switches](#6-type-assertions-and-type-switches)
7. [Composition: embedding and small interfaces](#7-composition-embedding-and-small-interfaces)
8. [The standard library's interfaces you must know](#8-the-standard-librarys-interfaces-you-must-know)
9. [Design patterns with interfaces](#9-design-patterns-with-interfaces)
10. [Errors are interfaces](#10-errors-are-interfaces)
11. [Comparing and copying interface values](#11-comparing-and-copying-interface-values)
12. [Performance: what interfaces cost](#12-performance-what-interfaces-cost)
13. [Interfaces and generics (constraint interfaces)](#13-interfaces-and-generics)
14. [Design rules and anti-patterns](#14-design-rules-and-anti-patterns)
15. [Pitfall cheat sheet](#15-pitfall-cheat-sheet)
16. [Version notes](#16-version-notes)
17. [Practice exercises](#17-practice-exercises)
18. [References](#references)

---

## 1. The mental model

### Analogy: a wall socket

A wall socket does not care whether you plug in a lamp, a laptop, or a kettle. It only specifies the **shape of the plug**. Any device with that plug works, and the device's maker never had to sign a contract with the socket's maker.

A Go **interface** is the socket: a list of methods (the plug shape). **Any type that has those methods fits**, with no `implements` declaration anywhere. This is *structural typing*, and it is Go's main tool for decoupling code.

```
  consumer code                           producers (any package, any time)
 +---------------------+                +------------------------------+
 | func Save(w Writer) |  <--- fits --- | *os.File     has Write(...)   |
 |   w.Write(data)     |  <--- fits --- | *bytes.Buffer has Write(...)  |
 +---------------------+  <--- fits --- | your own type has Write(...)  |
        depends on the                  +------------------------------+
        PLUG SHAPE only                  none of them mention "Writer"
```

Three consequences you will use constantly:

1. **Consumers define interfaces; producers just have methods.** The interface lives next to the code that *uses* it.
2. **You can add an interface later** to abstract existing types you do not own (e.g. wrap `*sql.DB` or `*http.Client` behind a two-method interface for tests).
3. **Small interfaces compose** (`io.Reader` + `io.Writer` = `io.ReadWriter`); big ones are hard to implement, fake, and reason about.

---

## 2. Declaring and satisfying interfaces

An interface type is a set of method signatures. A type **satisfies** (implements) it if its method set includes all of them. Satisfaction is checked at compile time wherever a value is converted to the interface type.

```go
// Package ifaces holds the runnable examples for the Go interfaces guide.
package ifaces

import "math"

// Shape is satisfied by ANY type that has these methods. No "implements" keyword.
type Shape interface {
	Area() float64
	Perimeter() float64
}

type Circle struct{ R float64 }
type Rect struct{ W, H float64 }

func (c Circle) Area() float64      { return math.Pi * c.R * c.R }
func (c Circle) Perimeter() float64 { return 2 * math.Pi * c.R }
func (r Rect) Area() float64        { return r.W * r.H }
func (r Rect) Perimeter() float64   { return 2 * (r.W + r.H) }

// TotalArea works on any mix of shapes, including types written later by other packages.
func TotalArea(shapes ...Shape) float64 {
	var sum float64
	for _, s := range shapes {
		sum += s.Area()
	}
	return sum
}

// Compile-time proof that the types satisfy the interface (zero runtime cost).
var (
	_ Shape = Circle{}
	_ Shape = Rect{}
	_ Shape = (*Rect)(nil) // pointer types also get the value-receiver methods
)
```

```go
func ExampleTotalArea() {
	fmt.Printf("%.2f\n", TotalArea(Circle{1}, Rect{2, 3}, &Rect{1, 1}))
	// Output: 10.14
}
```

Points to notice:

- `Circle` and `Rect` never mention `Shape`. `TotalArea` accepts values of *any* future type with the two methods.
- `var _ Shape = Circle{}` is the **compile-time assertion idiom**: if someone removes a method, the *definition site* fails to compile instead of a distant call site. It costs nothing at run time.
- A **missing method** is rejected by the compiler with a precise message (real output):

```text
./main.go:12:16: cannot use Sq{} (value of struct type Sq) as Shape value in variable declaration:
                 Sq does not implement Shape (missing method Perimeter)
```

---

## 3. Method sets: the pointer-receiver trap

Each type has a **method set**: the methods callable on a value of that type *for the purpose of interface satisfaction*.

| Type of value | Method set contains |
|---|---|
| `T` | methods declared with receiver `T` only |
| `*T` | methods declared with receiver `T` **and** `*T` |

Why: a method with a pointer receiver may modify the receiver. If an interface held a *copy* (a `T` value), such a call would silently modify the copy. Go refuses instead.

```go
package ifaces

// Counter has a method with a POINTER receiver, so only *C is a Counter, not C.
type Counter interface{ Inc() int }

type C struct{ n int }

func (c *C) Inc() int { c.n++; return c.n }

// UseCounter takes the interface; callers must pass &C{}, not C{}.
func UseCounter(c Counter) int { c.Inc(); return c.Inc() }
```

```go
var c Counter = C{}   // does not compile
```

Real compiler output:

```text
./main.go:9:18: cannot use C{} (value of struct type C) as Counter value in variable declaration:
                C does not implement Counter (method Inc has pointer receiver)
```

```go
func ExampleUseCounter() {
	fmt.Println(UseCounter(&C{})) // pass a POINTER: *C has Inc in its method set
	// Output: 2
}
```

Rules of thumb:

- If **any** method needs a pointer receiver, give **all** methods pointer receivers and pass `*T` everywhere. Mixed receivers confuse callers.
- Value receivers (`func (s Shape) Area()`) make both `T` and `*T` satisfy the interface (as `Circle` and `*Rect` above).
- Addressable variables get automatic `&` for direct *calls* (`c.Inc()` works on a variable `c C`), but **not** for interface conversion: that is why the trap is surprising.

---

## 4. What an interface value really is

### Analogy: a shipping label on a box

An interface value is a **box plus a label**. The label says *what type of thing is in the box* (and, for non-empty interfaces, where to find the methods for that type). The box holds the value (or points to it).

### Runtime layout (two machine words)

There are two internal representations in the gc runtime:

```go
// empty interface: any / interface{}                   // non-empty interface: Shape, io.Reader, error ...
type eface struct {                                     type iface struct {
    _type *_type          // dynamic type descriptor        tab  *itab         // type + method table
    data  unsafe.Pointer  // the value, or a pointer to it  data unsafe.Pointer
}                                                       }

type itab struct {                // one per (interface type, concrete type) pair, cached by the runtime
    Inter *interfacetype          // which interface
    Type  *_type                  // which concrete type
    Hash  uint32                  // copy of Type.hash: fast type switches
    Fun   [N]uintptr              // method pointers, in the interface's sorted method order
}
```

```
 var s Shape = Circle{R: 2}                      var e any = 42
 +--------+--------+                             +--------+--------+
 |  tab   |  data  |   16 bytes                  | _type  |  data  |   16 bytes
 +---+----+---+----+                             +---+----+---+----+
     |        |                                      |        |
     |        +--> heap copy of Circle{R:2}          |        +--> heap copy of 42  (or a static cell for small ints)
     v                                              v
  itab{Inter: Shape, Type: Circle, Fun: [Area, Perimeter]}     type descriptor of int
```

Verified facts (from `lang/ifaces/internals.go`, a teaching peek using `unsafe`; never ship that):

```go
package ifaces

import "unsafe"

// eface mirrors the runtime's layout of an EMPTY interface (any): two words.
// (Teaching code: relies on unsafe and on the current gc layout; never ship this.)
type eface struct {
	typ  unsafe.Pointer // *runtime._type  (the dynamic type descriptor)
	data unsafe.Pointer // pointer to the value (or the value itself for pointer-shaped types)
}

func TypeWord(v any) unsafe.Pointer { return (*eface)(unsafe.Pointer(&v)).typ }
func DataWord(v any) unsafe.Pointer { return (*eface)(unsafe.Pointer(&v)).data }
func SizeOfAny() uintptr            { var v any; return unsafe.Sizeof(v) }
func SizeOfShape() uintptr          { var s Shape; return unsafe.Sizeof(s) }

//go:noinline
func Box(i int) any { return i } // converting a non-pointer value to an interface may allocate

//go:noinline
func BoxPtr(p *int) any { return p } // pointer-shaped: stored directly in the data word, no allocation
```

Captured test output:

```text
sizeof(any)=16 sizeof(Shape)=16 bytes
any(int) type word equal for 1000 and 2000: true; differs for string: true
allocs: Box(1000)=1  Box(7)=0  Box(0)=0  BoxPtr=0
```

What each line proves:

1. **Every interface value is 2 words (16 bytes on 64-bit)**, empty or not.
2. Two interfaces holding the *same dynamic type* share one type descriptor pointer; different types differ. A type assertion is therefore "compare one pointer" (for concrete targets).
3. **Boxing allocates**, with exceptions: converting `1000` to `any` allocated once; converting `7` or `0` did not (the runtime keeps static cells for single-byte values and the zero value); a **pointer** (`*int`) needs no allocation because a pointer fits directly in the data word. This is why `fmt.Println(x)` in a hot loop shows up in allocation profiles.

### How a method call works

`s.Area()` on an interface compiles to: load `s.tab`, load `tab.Fun[i]`, **indirect call** passing `s.data` as the receiver. That is **dynamic dispatch**: one extra load and an indirect jump, and the compiler usually cannot inline the callee (Section 12 measures it).

### When `itab`s are created

For conversions the compiler can see (`var s Shape = Circle{}`) the itab is generated at compile time. For conversions that depend on run-time types (a type assertion to a non-empty interface: `x.(io.Writer)`) the runtime builds the itab on first use and caches it in a global hash table. Assertions to *concrete* types are just a pointer comparison.

---

## 5. The nil-interface trap

An interface is `nil` only when **both** words are nil: no type *and* no value. If you put a nil **pointer of a concrete type** into an interface, the type word is set, so the interface is **not nil**.

```
 var e *MyErr = nil          var err error = e
 e:   nil pointer            err:  +--------+--------+
                                   | tab -> | nil    |   tab is NOT nil (type *MyErr)  => err != nil  !!!
                                   | (*MyErr)        |
                                   +--------+--------+
```

```go
package ifaces

import "fmt"

type MyErr struct{ Code int }

func (e *MyErr) Error() string { return fmt.Sprintf("myerr %d", e.Code) }

// BuggyFail returns a TYPED nil pointer wrapped in a non-nil error interface.
func BuggyFail(fail bool) error {
	var e *MyErr // nil *MyErr
	if fail {
		e = &MyErr{Code: 7}
	}
	return e // BUG: interface (type=*MyErr, value=nil) != nil
}

// GoodFail returns the interface's own nil.
func GoodFail(fail bool) error {
	if fail {
		return &MyErr{Code: 7}
	}
	return nil
}
```

```go
func ExampleBuggyFail() {
	err := BuggyFail(false)
	fmt.Println("BuggyFail(false) == nil ?", err == nil)
	fmt.Printf("dynamic type=%T\n", err)
	fmt.Println("GoodFail(false) == nil ?", GoodFail(false) == nil)
	// Output:
	// BuggyFail(false) == nil ? false
	// dynamic type=*ifaces.MyErr
	// GoodFail(false) == nil ? true
}
```

This bug ships to production regularly: a function declared to return `error` returns a typed-nil pointer, and `if err != nil` is true while `err.Error()` panics with a nil dereference.

**Rules:**

1. In a function returning an interface, **return the literal `nil`** for "no value". Never return a nil concrete pointer variable.
2. Do not declare `var e *MyErr` and return it as `error`.
3. When you must handle it: `if p, ok := err.(*MyErr); ok && p == nil {...}`, but fix the producer instead.

A *truly* nil interface called with a method panics too (real output):

```text
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x1 addr=0x0 pc=...]
```

(`var s Stringer; s.String()`: no dynamic type, no method to call.)

---

## 6. Type assertions and type switches

You recover the concrete type with an assertion or a switch.

```go
v := x.(T)          // panics if x does not hold a T
v, ok := x.(T)      // ok=false instead of panicking (the "comma-ok" form)
w, ok := x.(io.Writer)   // T may be an INTERFACE: "does the dynamic type also have Write?"
```

The panic message (real) tells you both types:

```text
panic: interface conversion: interface {} is string, not int
```

```go
package ifaces

import (
	"fmt"
	"strconv"
)

// Describe uses a type switch on the dynamic type stored in the interface.
func Describe(v any) string {
	switch x := v.(type) {
	case nil:
		return "nil"
	case int:
		return "int " + strconv.Itoa(x)
	case string:
		return "string " + strconv.Quote(x)
	case []int:
		return fmt.Sprintf("[]int len=%d", len(x))
	case fmt.Stringer: // interface case: matches anything with String()
		return "Stringer " + x.String()
	case error:
		return "error " + x.Error()
	default:
		return fmt.Sprintf("other %T", x)
	}
}
```

```go
func ExampleDescribe() {
	for _, v := range []any{nil, 42, "hi", []int{1, 2}, name("bob"), errors.New("boom"), 3.5, struct{}{}} {
		fmt.Println(Describe(v))
	}
	// Output:
	// nil
	// int 42
	// string "hi"
	// []int len=2
	// Stringer name:bob
	// error boom
	// other float64
	// other struct {}
}
```

Notes:

- **Case order matters**: the first matching case wins. `fmt.Stringer` came before `error` above; a type with both methods would match `Stringer`.
- `case nil` matches only a nil *interface* (not a typed nil).
- A case with several types (`case int, string:`) leaves `x` with the interface's static type.
- Prefer **assertion to a small behaviour interface** (`x.(io.WriterTo)`) over assertion to a concrete type: it keeps code open to new types. (Section 9.3.)
- Large type switches over concrete types in business logic are a design smell: add a method to the interface instead (the visitor/sum-type problem; see Section 14).

---

## 7. Composition: embedding and small interfaces

### Interface embedding builds bigger contracts from small ones

```go
type Reader interface{ Read(p []byte) (n int, err error) }
type Writer interface{ Write(p []byte) (n int, err error) }
type ReadWriter interface {
    Reader
    Writer
}
```

Overlapping method sets are allowed since Go 1.14 (embedding two interfaces that both declare `Close() error` is fine if the signatures are identical).

### Struct embedding promotes methods (so the outer type satisfies the interface)

```go
package ifaces

// Namer is satisfied by value receivers, so BOTH T and *T go in the interface, with different semantics.
type Namer interface{ Name() string }

type Person struct{ N string }

func (p Person) Name() string { return p.N }

// Animal + embedding: Dog gets Speak() promoted from Base, so Dog satisfies Speaker without writing it.
type Speaker interface{ Speak() string }
type Base struct{ Sound string }

func (b Base) Speak() string { return b.Sound }

type Dog struct {
	Base // embedded: its methods are promoted into Dog's method set
	Tag  string
}

// Loud wraps any Speaker (composition by embedding an INTERFACE) and overrides one method.
type Loud struct{ Speaker }

func (l Loud) Speak() string { return l.Speaker.Speak() + "!!!" }
```

```go
func ExampleLoud() {
	var s Speaker = Dog{Base{"woof"}, "rex"}
	fmt.Println(s.Speak(), Loud{s}.Speak())
	// Output: woof woof!!!
}
```

`Dog` has no `Speak` of its own, but the embedded `Base`'s method is **promoted** into `Dog`'s method set. `Loud` embeds an **interface** and overrides one method: this is the decorator pattern in two lines.

### Small interfaces are the point

The standard library's most powerful interfaces have one method: `io.Reader`, `io.Writer`, `fmt.Stringer`, `error`, `http.Handler`, `sort.Interface` (three). The smaller the interface, the more types satisfy it and the easier it is to fake. Compose behaviour by **wrapping**:

```go
package ifaces

import (
	"bytes"
	"io"
	"unicode"
)

// upperReader decorates ANY io.Reader. Small interface + composition = reusable pieces.
type upperReader struct{ r io.Reader }

func NewUpperReader(r io.Reader) io.Reader { return &upperReader{r} }

func (u *upperReader) Read(p []byte) (int, error) {
	n, err := u.r.Read(p)
	copy(p[:n], bytes.ToUpper(p[:n]))
	return n, err
}

// CountingWriter decorates any io.Writer and counts bytes.
type CountingWriter struct {
	W io.Writer
	N int64
}

func (c *CountingWriter) Write(p []byte) (int, error) {
	n, err := c.W.Write(p)
	c.N += int64(n)
	return n, err
}

// CountLetters accepts the smallest interface it needs: io.Reader.
func CountLetters(r io.Reader) (int, error) {
	b, err := io.ReadAll(r)
	n := 0
	for _, c := range string(b) {
		if unicode.IsLetter(c) {
			n++
		}
	}
	return n, err
}
```

```go
func ExampleNewUpperReader() {
	var buf bytes.Buffer
	cw := &CountingWriter{W: &buf}
	io.Copy(cw, NewUpperReader(strings.NewReader("hello, interfaces")))
	fmt.Println(buf.String(), cw.N)
	n, _ := CountLetters(strings.NewReader("a1b2 c3"))
	fmt.Println(n)
	// Output:
	// HELLO, INTERFACES 17
	// 3
}
```

`CountLetters` demands only `io.Reader`, so it works with a file, a network connection, a string, a gzip stream, or the decorated reader, with no changes. This is why `io.Reader`/`io.Writer` pipelines (`io.Copy`, `io.TeeReader`, `bufio`, `gzip`, `http.Request.Body`) interoperate.

---

## 8. The standard library's interfaces you must know

| Interface | Method(s) | Where you meet it | Notes |
|---|---|---|---|
| `error` | `Error() string` | everywhere | Section 10 |
| `fmt.Stringer` | `String() string` | `fmt.Print*` uses it for `%v`/`%s` | Beware infinite recursion: `fmt.Sprintf("%v", t)` inside `t.String()` |
| `io.Reader` | `Read(p []byte) (n int, err error)` | files, sockets, bodies | May return `n>0` **and** `err` (including `io.EOF`); handle bytes before the error |
| `io.Writer` | `Write(p []byte) (n int, err error)` | files, buffers, `http.ResponseWriter` | Must return a non-nil error if `n < len(p)` |
| `io.Closer`, `io.ReadCloser`... | `Close() error` | `*os.File`, `http.Response.Body` | Always close bodies |
| `io.WriterTo` / `io.ReaderFrom` | `WriteTo(w)` / `ReadFrom(r)` | `io.Copy` fast paths | Optional-interface upgrade (9.3) |
| `http.Handler` | `ServeHTTP(w, r)` | net/http | `http.HandlerFunc` adapter |
| `sort.Interface` | `Len, Less, Swap` | `sort.Sort` | Prefer `slices.SortFunc` in new code |
| `context.Context` | `Deadline, Done, Err, Value` | request scoping | Pass as first parameter; do not store in structs |
| `encoding.TextMarshaler` / `json.Marshaler` | `MarshalText()` / `MarshalJSON()` | encoders call them via interface assertion | Value vs pointer receiver decides if they are used for non-addressable values |
| `sql.Scanner` / `driver.Valuer` | `Scan`, `Value` | database/sql | |
| `reflect`-free sets: `heap.Interface` | `Push, Pop` + `sort.Interface` | container/heap | |

Standard-library *types are often concrete* (`*os.File`, `*bytes.Buffer`) while *parameters* are interfaces (`io.Reader`): the "accept interfaces, return concrete types" rule in action.

---

## 9. Design patterns with interfaces

### 9.1 Dependency injection and test fakes (no mocking library)

Define the interface **where it is consumed**, with only the methods the consumer calls:

```go
package ifaces

import "errors"

type User struct {
	ID   int
	Name string
}

var ErrNotFound = errors.New("not found")

// UserStore is defined where it is USED (the consumer), and is as small as the consumer needs.
type UserStore interface {
	Get(id int) (User, error)
}

type Greeter struct{ Store UserStore }

func (g Greeter) Greet(id int) (string, error) {
	u, err := g.Store.Get(id)
	if err != nil {
		return "", err
	}
	return "Hi " + u.Name, nil
}
```

```go
func ExampleGreeter_Greet() {
	g := Greeter{Store: fakeStore{1: {1, "Ada"}}} // a fake: no DB, no mocking library
	fmt.Println(g.Greet(1))
	_, err := g.Greet(2)
	fmt.Println(errors.Is(err, ErrNotFound))
	// Output:
	// Hi Ada <nil>
	// true
}
```

`fakeStore` is a 6-line `map` type in the *test file*. Production wires `Greeter{Store: realDB}` where `realDB` has a `Get(id int) (User, error)` method; no interface declaration is needed in the database package. A one-method interface makes the fake trivial; a ten-method interface makes you reach for a mock generator.

### 9.2 Function adapters: `http.HandlerFunc` and middleware

A function type can have methods, so a plain function can satisfy a one-method interface:

```go
type HandlerFunc func(w ResponseWriter, r *Request)
func (f HandlerFunc) ServeHTTP(w ResponseWriter, r *Request) { f(w, r) }   // net/http
```

Middleware is "Handler in, Handler out" (a decorator):

```go
package ifaces

import (
	"fmt"
	"net/http"
)

// http.Handler is a one-method interface; http.HandlerFunc is a function type that implements it.
// A middleware is just "Handler in, Handler out".
func Logging(log *[]string) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			*log = append(*log, fmt.Sprintf("-> %s %s", r.Method, r.URL.Path))
			next.ServeHTTP(w, r)
			*log = append(*log, "<- done")
		})
	}
}

type Hello struct{ Name string }

func (h Hello) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "hello %s", h.Name)
}
```

```go
func ExampleLogging() {
	var log []string
	h := Logging(&log)(Hello{"gopher"})
	rec := httptest.NewRecorder()
	h.ServeHTTP(rec, httptest.NewRequest(http.MethodGet, "/hi", nil))
	fmt.Println(rec.Body.String(), log)
	// Output: hello gopher [-> GET /hi <- done]
}
```

### 9.3 Optional interfaces ("interface upgrade")

Accept the smallest interface, then **probe for a better one** at run time. `io.Copy` does this: if the source implements `io.WriterTo` or the destination implements `io.ReaderFrom`, it skips the 32 KiB copy loop.

```go
package ifaces

import "io"

// CopyTo shows the "optional interface" (interface upgrade) pattern used all over the standard library
// (io.Copy does exactly this with io.WriterTo and io.ReaderFrom).
func CopyTo(dst io.Writer, src io.Reader) (path string, n int64, err error) {
	if wt, ok := src.(io.WriterTo); ok { // fast path if the source knows how to write itself
		n, err = wt.WriteTo(dst)
		return "WriterTo", n, err
	}
	n, err = io.Copy(dst, struct{ io.Reader }{src}) // hide ReaderFrom/WriterTo to force the generic loop
	return "generic loop", n, err
}
```

```go
func ExampleCopyTo() {
	var sink bytes.Buffer
	p1, _, _ := CopyTo(&sink, bytes.NewBufferString("x")) // *bytes.Buffer implements io.WriterTo
	p2, _, _ := CopyTo(&sink, strings.NewReader("x"))     // *strings.Reader also implements WriterTo
	p3, _, _ := CopyTo(&sink, struct{ io.Reader }{strings.NewReader("x")})
	fmt.Println(p1, "|", p2, "|", p3)
	// Output: WriterTo | WriterTo | generic loop
}
```

The same idea: `http.Flusher`, `http.Hijacker`, `io.Seeker`, `fmt.Formatter`. Caveat: **wrapping hides optional interfaces**. If a middleware wraps an `http.ResponseWriter` in its own struct, the wrapper no longer implements `Flusher`/`Hijacker` unless you forward them (this is why `http.ResponseController` exists in newer Go versions).

### 9.4 Strategy: swap behaviour behind one interface

```go
type Compressor interface{ Compress(io.Writer) io.WriteCloser }
// gzipCompressor, zstdCompressor, noopCompressor all fit; choose one at construction time from config.
```

### 9.5 Interface as a seam around third-party types

```go
// You do not own *s3.Client, but you can depend on only what you use:
type Uploader interface {
    PutObject(ctx context.Context, in *s3.PutObjectInput, opts ...func(*s3.Options)) (*s3.PutObjectOutput, error)
}
```

(Defining the interface in *your* package is legal because satisfaction is structural.)

---

## 10. Errors are interfaces

`error` is `interface{ Error() string }`. Since Go 1.13, errors form a **chain** (`fmt.Errorf("...: %w", err)`), searched with `errors.Is` (value equality) and `errors.As` (type match, **including interface targets**).

```go
package ifaces

import (
	"errors"
	"fmt"
)

type NotFoundError struct{ Key string }

func (e *NotFoundError) Error() string { return "not found: " + e.Key }

// Temporary is an interface used as an errors.As target: "any error in the chain that can say it is temporary".
type Temporary interface{ Temporary() bool }

type netErr struct{}

func (netErr) Error() string   { return "network blip" }
func (netErr) Temporary() bool { return true }

func Lookup(key string) error {
	return fmt.Errorf("lookup failed: %w", &NotFoundError{Key: key}) // wraps, keeps the chain
}

func Dial() error { return fmt.Errorf("dial: %w", netErr{}) }

func Classify(err error) string {
	var nf *NotFoundError
	var tmp Temporary
	switch {
	case errors.As(err, &nf):
		return "not-found(" + nf.Key + ")"
	case errors.As(err, &tmp) && tmp.Temporary():
		return "retryable"
	default:
		return "fatal"
	}
}
```

```go
func ExampleClassify() {
	fmt.Println(Classify(Lookup("k1")), Classify(Dial()), Classify(errors.New("x")))
	// Output: not-found(k1) retryable fatal
}
```

Mechanics worth knowing:

- `errors.As(err, &target)` requires `target` to be a **non-nil pointer to a type that implements `error` or to any interface type**. `&nf` is `**NotFoundError`; `&tmp` is a pointer to the `Temporary` interface. Passing the wrong thing panics.
- Interface targets let you ask a **behavioural** question ("can this be retried?") instead of listing concrete types; this is how `net.Error` (`Timeout()`) is used.
- Custom error types should use **pointer receivers** (`*NotFoundError`) so `errors.As` targets are pointers and comparisons by identity behave. Return them as `error`, never as `*NotFoundError` (Section 5).
- Prefer sentinel values (`var ErrNotFound = errors.New(...)`) + `errors.Is` for "which condition"; use typed errors + `errors.As` when callers need **data** (the key, the status code).
- `errors.Join` (Go 1.20) and multi-`%w` in `fmt.Errorf` (1.20) wrap several errors; both `Is` and `As` search all of them.

---

## 11. Comparing and copying interface values

### Equality: (dynamic type, dynamic value), and a run-time panic

Two interface values are equal if they hold the **same dynamic type** and **equal values**. If the dynamic type is **not comparable** (slice, map, function, or a struct containing one), `==` **panics at run time** (the compiler cannot know).

```go
package ifaces

import "fmt"

// SafeEqual shows that == on interfaces compares (dynamic type, dynamic value),
// and PANICS at run time if the dynamic type is not comparable (slice, map, func).
func SafeEqual(a, b any) (eq bool, err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("%v", r)
		}
	}()
	return a == b, nil
}
```

```go
func ExampleSafeEqual() {
	fmt.Println(SafeEqual(1, 1))
	fmt.Println(SafeEqual(1, int64(1)))
	fmt.Println(SafeEqual("a", "a"))
	fmt.Println(SafeEqual([]int{1}, []int{1}))
	// Output:
	// true <nil>
	// false <nil>
	// true <nil>
	// false runtime error: comparing uncomparable type []int
}
```

Consequences: `any(1) != any(int64(1))` (different types); interfaces as **map keys** work only if every key's dynamic type is comparable (a slice key panics on insert); `switch x { case someInterfaceValue: }` can panic the same way.

### Copy semantics: what is inside the box

Converting a **value** to an interface stores a **copy**; converting a **pointer** stores the pointer, so later mutations are visible through the interface:

```go
func ExamplePerson() {
	p := Person{"ann"}
	var byValue Namer = p // the interface holds a COPY of p
	var byPtr Namer = &p  // the interface holds a pointer to p
	p.N = "bob"
	fmt.Println(byValue.Name(), byPtr.Name())
	// Output: ann bob
}
```

(Type and methods are in `copy.go`, shown in Section 7.) Two corollaries:

- Storing a **large struct by value** in an interface copies it (and heap-allocates the copy); store a pointer if the value is big or must be shared.
- **An interface value is two words and is not written atomically.** Assigning to an interface variable from one goroutine while another reads it is a **data race** that can tear the type and data words (crash). Guard with a mutex, or use `atomic.Value` / `atomic.Pointer[T]` for lock-free swaps (config reloads).

---

## 12. Performance: what interfaces cost

Measured on the test machine (Go 1.24, `go test -bench`; three runs each, ranges shown):

```text
BenchmarkDirectCall      1.7 - 1.8 ns/op   0 B/op  0 allocs/op     (noinline direct method call)
BenchmarkInterfaceCall   3.5 - 3.8 ns/op   0 B/op  0 allocs/op     (same work through an interface: ~2x)
BenchmarkBoxIntToAny    15.7 - 18.5 ns/op  8 B/op  1 allocs/op     (boxing a non-small int into any)
```

How to read it:

| Cost | Size | When it matters |
|---|---|---|
| **Dynamic dispatch** | ~2 ns extra per call; blocks inlining | Hot inner loops (millions of calls/sec per core); the loss of inlining often costs more than the call itself |
| **Boxing allocation** | ~16 ns + 8-16 bytes + GC work | Per-element conversions in hot paths (`[]any`, `fmt.Sprintf` args, `map[string]any`) |
| **Escape to heap** | A value passed as an interface parameter often escapes | See `go build -gcflags=-m` |
| **Cache effects** | Pointer chasing for slices of interfaces | `[]Shape` holding pointers is slower to iterate than `[]Circle` |

Guidance:

1. **Do not avoid interfaces for speed by default.** 2 ns per call is irrelevant outside tight loops; clarity wins. *Measure* with a CPU profile first (see `profiling.md`).
2. In a measured hot path: pass **concrete types** or use **generics** (which can avoid boxing; see `generics.md`: a 1024-element sum was ~0.45 µs concrete/generic vs ~2.7 µs through an interface slice, about 6x).
3. **Devirtualization.** The compiler turns an interface call into a direct call (and may inline it) when it can prove the concrete type; profile-guided optimisation extends this to hot call sites seen in production profiles (GA since Go 1.21; see `profiling.md` D9). Keep the concrete type visible near the call when it matters.
4. Prefer **pointer-shaped** values in `any` (pointers, maps, channels, funcs) when you must box: they do not allocate.
5. Check where boxing happens: `go build -gcflags='-m' ./... 2>&1 | grep 'escapes to heap'`, or the `allocs` profile (`runtime.convT*` frames).

---

## 13. Interfaces and generics

Since Go 1.18, an interface can also be a **constraint**: a set of types, used only as a type-parameter bound.

```go
type Number interface{ ~int | ~int64 | ~float64 }   // type set: constraint-only
func Sum[T Number](xs []T) T { ... }
```

- A **basic interface** (methods only) works both as an ordinary type and as a constraint.
- A **constraint interface** (with a `|` union, `~T` terms, or embedded `comparable`) **cannot be used as the type of a variable or parameter**; it is only legal in `[T Constraint]`.
- `any` is an alias for `interface{}`. `comparable` is a constraint satisfied by types supporting `==` (since Go 1.20, interface types satisfy it too, with the run-time-panic risk from Section 11).

Choosing between them (full treatment in `generics.md`): use an **interface** when the *behaviour differs per type* (call `Area()`); use **generics** when the *algorithm is identical* and only the *element type* varies (`Map`, `Set`, `Max`).

---

## 14. Design rules and anti-patterns

**Rules that hold up in large codebases**

1. **Accept interfaces, return concrete types.** Parameters as small interfaces give callers freedom; concrete returns keep fields and extra methods reachable and avoid typed-nil problems.
2. **Define the interface in the consumer's package**, near its use, with only the methods used.
3. **Keep interfaces small** (1-3 methods). If you need ten, you probably have a struct dependency, not an abstraction.
4. **Wait for a second implementation or a test seam** before introducing an interface. Do not create `FooInterface` next to every `Foo`.
5. **Name by behaviour**: `Reader`, `Closer`, `Validator`; the `-er` convention. Avoid `IFoo` and `FooInterface`.
6. **Document the contract** (concurrency safety, error semantics, whether `nil` is allowed), because the compiler cannot.
7. **Return the literal `nil`** for "no error"/"no value" (Section 5).
8. **Don't embed a large interface in a struct just to implement part of it**: the embedded nil interface panics when an unimplemented method is called.

**Anti-patterns**

| Anti-pattern | Why it hurts | Instead |
|---|---|---|
| "Interface pollution": an interface per struct, exported, one implementation | Indirection with no benefit; mocks drift from reality | Use the concrete type; add an interface at the consumer when needed |
| Huge `Repository` interface with 20 methods | Every fake must implement all; changes ripple | Several tiny consumer-side interfaces |
| Returning `interface{}`/`any` from APIs | Callers need assertions; type-safety lost | Generics or a concrete type |
| Giant `switch x.(type)` in business logic | Adding a type means editing every switch | Add a method to the interface (dynamic dispatch) |
| `any` for "flexibility" (`map[string]any` everywhere) | Runtime panics, allocations | Typed structs or generics |
| Interface that mirrors a third-party type exactly | Duplicates the API surface | Only the calls you make |
| Interface holding a nil pointer returned as `error` | The typed-nil bug | Return `nil` |

---

## 15. Pitfall cheat sheet

| Symptom | Cause | Fix |
|---|---|---|
| `X does not implement Y (method M has pointer receiver)` | Method set of `T` excludes pointer-receiver methods | Pass `&x`; or use value receivers |
| `err != nil` but the error looks empty / panics | Typed nil pointer in an `error` | Return `nil` literally |
| `panic: interface conversion: interface {} is string, not int` | Unchecked assertion | Comma-ok or type switch |
| `panic: runtime error: comparing uncomparable type []int` | `==` / map key on interface holding a slice/map/func | Compare with `reflect.DeepEqual`/`slices.Equal` or change the key |
| Interface method call on nil interface: nil-pointer panic | No dynamic type | Check `!= nil` before use; construct properly |
| Mutation of a struct is not visible through the interface | Interface holds a **copy** | Store a pointer |
| `errors.As` panics: "target must be a non-nil pointer" | Wrong target type | `var t *MyErr; errors.As(err, &t)` |
| Middleware lost `Flush`/`Hijack` | Wrapper hides optional interfaces | Forward them, or use `http.ResponseController` |
| High allocation rate at call sites using `fmt`, `any` | Boxing | Avoid `any` in hot paths; use `strconv`/typed APIs |
| Data race on a shared interface variable | Two-word non-atomic write | Mutex or `atomic.Value`/`atomic.Pointer` |
| Infinite recursion in `String()` | `%v` on the receiver inside `String` | Convert to the underlying type first |

---

## 16. Version notes

| Version | Change relevant to interfaces |
|---|---|
| Go 1.9 | Type aliases (`type A = B`) |
| Go 1.13 | `errors.Is/As`, `%w` wrapping |
| Go 1.14 | Overlapping embedded interface method sets allowed |
| Go 1.18 | `any` alias; constraint interfaces (type sets, `~`); generics |
| Go 1.20 | `comparable` satisfied by interface types; `errors.Join`; multi-`%w` |
| Go 1.21 | PGO general availability (enables profile-driven devirtualization) |
| Go 1.22 | Per-iteration loop variables (removes a classic closure/goroutine capture bug) |
| Go 1.23 | Range-over-func and `iter.Seq` (interfaces are not involved, but they replace many "iterator interface" designs) |
| Go 1.24 | Generic type aliases |
| Newer releases | Further runtime work on type-switch caching and escape analysis **(verify)**; never rely on layout details such as `eface` |

---

## 17. Practice exercises

1. **Method sets.** Create a type with one value-receiver and one pointer-receiver method, an interface requiring both, and find every way to make it compile.
2. **Typed nil.** Write a function that returns `error` through three different code paths; write a test that fails for the typed-nil bug.
3. **Decorators.** Build a `Writer` that adds a timestamp prefix per line and chain it with `CountingWriter`; verify with `bytes.Buffer`.
4. **Optional interface.** Define `type Flusher interface{ Flush() error }` and write `WriteAll(w io.Writer, data []byte)` that flushes only if the writer supports it. Test with a wrapper that hides `Flush`.
5. **Fakes.** Add a `Delete(id int) error` need to `Greeter`'s store, introduce a *second* tiny interface instead of widening `UserStore`, and write the fake.
6. **Measure.** Write a benchmark comparing `[]Shape` iteration with `[]Circle`; use `-benchmem` and a CPU profile to explain the gap.

---

## References

Only primary sources. The URLs could not be fetched while writing; confirm they resolve.

1. **The Go Programming Language Specification: "Interface types", "Method sets", "Type assertions", "Type switches"** (go.dev/ref/spec). The normative definitions behind every rule in Sections 2-6 and 11.
2. **Russ Cox, "Go Data Structures: Interfaces"** (research.swtch.com/interfaces). The classic description of the `itab`/two-word layout used in Section 4 (details have evolved; treat the layout as an explanation, not a contract).
3. **Go FAQ: "Why is my nil error value not equal to nil?"** (go.dev/doc/faq#nil_error). The official explanation of the typed-nil trap in Section 5.
4. **Go source: `runtime/iface.go`, `internal/abi/iface.go`, `io/io.go`, `errors/wrap.go`** (go.googlesource.com/go). Ground truth for itab construction and caching, the `io` interfaces, and `errors.Is/As`.
5. **Go Blog: "Working with Errors in Go 1.13"** (go.dev/blog/go1.13-errors). The design of error wrapping and interface-based `errors.As` targets from Section 10.
