# Go Generics

## Contents

1. [Why generics exist](#1-why-generics-exist)
2. [Your first generic function](#2-your-first-generic-function)
3. [Constraints: what T is allowed to be](#3-constraints-what-t-is-allowed-to-be)
4. [Generic types](#4-generic-types)
5. [Useful building blocks](#5-useful-building-blocks)
6. [The standard library's generics](#6-the-standard-librarys-generics)
7. [Iterators (Go 1.23+)](#7-iterators-go-123)
8. [Advanced tricks](#8-advanced-tricks)
9. [How generics work inside (and what they cost)](#9-how-generics-work-inside-and-what-they-cost)
10. [Limitations, with the real compiler errors](#10-limitations-with-the-real-compiler-errors)
11. [Generics vs interfaces vs plain code](#11-generics-vs-interfaces-vs-plain-code)
12. [Pitfall cheat sheet](#12-pitfall-cheat-sheet)
13. [Version notes](#13-version-notes)
14. [Practice exercises](#14-practice-exercises)
15. [References](#references)

---

## 1. Why generics exist

### Analogy: a cookie cutter versus a labelled jar

Before generics, if you wanted "a list of things" you had three bad choices:

```
 1. COPY-PASTE      SumInts([]int)  SumFloats([]float64)  SumInt64s(...)     -> N copies to keep in sync
 2. any + assertion func Sum(xs []any) any   (slow, loses types, panics at run time)
 3. CODE GENERATION go generate templates                                  -> tooling and build complexity
```

Generics add a **type parameter**: a placeholder for a type that is filled in at the call site. You write the algorithm once, the compiler checks it once, and the compiler makes it work for every allowed type. The type stays **static**: no assertions, no run-time type errors.

```
   func Sum[T Number](xs []T) T        <- T is a placeholder; Number says which types are allowed
   Sum([]int{...})  -> T = int         <- the compiler fills it in
   Sum([]float64{}) -> T = float64
```

Use generics when **the algorithm is the same and only the element type differs** (containers, `Map/Filter`, `Max`, caches, set operations). Use interfaces when the **behaviour** differs per type (Section 11).

---

## 2. Your first generic function

```go
// Package gens holds the runnable examples for the Go generics guide.
package gens

import (
	"cmp"
	"fmt"
)

// Number is a constraint: a TYPE SET. "~" means "any type whose underlying type is ...".
type Number interface {
	~int | ~int8 | ~int16 | ~int32 | ~int64 | ~float32 | ~float64
}

// Sum works for every numeric type (including user-defined ones such as `type Celsius float64`).
func Sum[T Number](xs []T) T {
	var total T // zero value of T
	for _, x := range xs {
		total += x
	}
	return total
}

// Max works for anything ordered with < > (ints, floats, strings). cmp.Ordered is the standard constraint.
func Max[T cmp.Ordered](a, b T) T {
	if a > b {
		return a
	}
	return b
}

// Map transforms a slice. Two type parameters: input element type and output element type.
func Map[T, U any](xs []T, f func(T) U) []U {
	out := make([]U, 0, len(xs))
	for _, x := range xs {
		out = append(out, f(x))
	}
	return out
}

func Filter[T any](xs []T, keep func(T) bool) []T {
	var out []T
	for _, x := range xs {
		if keep(x) {
			out = append(out, x)
		}
	}
	return out
}

func Reduce[T, A any](xs []T, init A, f func(A, T) A) A {
	acc := init
	for _, x := range xs {
		acc = f(acc, x)
	}
	return acc
}

// Keys returns the keys of any map. K must be comparable (usable as a map key).
func Keys[K comparable, V any](m map[K]V) []K {
	out := make([]K, 0, len(m))
	for k := range m {
		out = append(out, k)
	}
	return out
}

// Ptr returns a pointer to a copy of v (handy for optional fields in structs and APIs).
func Ptr[T any](v T) *T { return &v }

// IndexOf needs == so T is comparable.
func IndexOf[T comparable](xs []T, want T) int {
	for i, x := range xs {
		if x == want {
			return i
		}
	}
	return -1
}

// Describe shows how to type-switch on a type parameter: convert to any first.
func Describe[T any](v T) string {
	switch x := any(v).(type) {
	case int:
		return fmt.Sprintf("int %d", x)
	case string:
		return fmt.Sprintf("string %q", x)
	default:
		return fmt.Sprintf("other %T", x)
	}
}

type Celsius float64 // underlying float64: satisfies Number only because of "~"
```

### Anatomy

```
 func Map [T, U any] ( xs []T , f func(T) U ) []U
      ^    ^^^^^^^^   ^^^^^^^^^^^^^^^^^^^^^^   ^^^
      |    type parameter list                 result uses the type params
      name   each parameter has a CONSTRAINT after its name(s): `any` = no requirement
```

### Calling it: inference and explicit instantiation

```go
func ExampleSum() {
	fmt.Println(Sum([]int{1, 2, 3}), Sum([]float64{1.5, 2.5}), Sum([]Celsius{20, 1.5}))
	// Output: 6 4 21.5
}
```

```go
func ExampleMax() {
	fmt.Println(Max(3, 7), Max("apple", "pear"), Max(2.5, 1.5)) // T inferred from arguments
	fmt.Println(Max[float64](3, 7.5))                           // explicit instantiation when inference needs help
	// Output:
	// 7 pear 2.5
	// 7.5
}
```

- **Type inference.** `Max(3, 7)` infers `T=int` from the arguments, so you almost never write `Max[int](...)`.
- **Explicit instantiation** is needed when nothing determines `T` (e.g. no arguments mention it, real error in Section 10) or to force a type: `Max[float64](3, 7.5)` makes the untyped constant `3` a `float64`.
- Untyped constants default sensibly: `Max(2.5, 1)` uses `float64`.
- Since Go 1.21 inference is stronger (it can use function-typed arguments and assignments), so more calls compile without explicit types.

### Map, Filter, Reduce

```go
func ExampleMap() {
	words := []string{"go", "generics", "rock"}
	lens := Map(words, func(s string) int { return len(s) })
	long := Filter(words, func(s string) bool { return len(s) > 2 })
	total := Reduce(lens, 0, func(a, n int) int { return a + n })
	fmt.Println(lens, long, total)
	// Output: [2 8 4] [generics rock] 14
}
```

`Reduce[T, A any]` has **two** type parameters: the element type and the accumulator type, which may differ (here both `int`, but you could reduce strings into a `map[string]int`).

---

## 3. Constraints: what T is allowed to be

A **constraint** is an interface that describes the set of allowed types. Inside the function you may only do what *every* type in the set supports.

| Constraint | Allowed types | What you can do with `T` |
|---|---|---|
| `any` | everything | assign, pass, store, compare **no** (`==` not allowed), no arithmetic |
| `comparable` | types usable with `==` and as map keys | `==`, `!=`, map keys |
| `cmp.Ordered` (standard library) | all integers, floats, strings | `<`, `<=`, `>`, `>=`, plus `cmp.Compare` |
| a union like `~int \| ~float64` | those underlying types | arithmetic that all members support (`+`, `-`, ...) |
| an interface with methods | types having those methods | call those methods |
| union **and** methods | both | both |

### The `~` ("underlying type") operator

`~int` means "`int`, or **any type whose underlying type is `int`**" (`type UserID int`, `time.Month`). Without `~` only the exact type `int` qualifies:

```go
type Number interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 | ~float32 | ~float64   // with ~ : MyInt and Celsius qualify
}
```

Real compiler message when you forget it (`type MyInt int` passed to `Sum[T int | float64]`):

```text
./main.go:7:22: MyInt does not satisfy int | float64 (possibly missing ~ for int in int | float64)
```

`Sum([]Celsius{20, 1.5})` in the earlier example works only because `Number` uses `~float64` and `Celsius` is `type Celsius float64`.

### Rules for the body

- `var zero T` gives the **zero value** of `T` (`0`, `""`, `nil`, empty struct...). It is the idiomatic way to return "nothing".
- You cannot use `==` on `any`-constrained `T`; use `comparable`.
- You cannot call a method unless the constraint lists it.
- Arithmetic works only when *every* type in the union supports it (`+` works for numbers and strings, `-` does not work for strings).

### A method constraint

```go
package gens

import "strconv"

// Constraint with a METHOD: T must have String().
type Stringish interface{ String() string }

func JoinAll[T Stringish](xs []T, sep string) string {
	out := ""
	for i, x := range xs {
		if i > 0 {
			out += sep
		}
		out += x.String()
	}
	return out
}

// The "pointer receiver" trick: we want to CREATE a T (a value) and call a method that needs *T.
// PT is constrained to be a pointer to T that also has Set.
type Setter[T any] interface {
	*T
	Set(string)
}

type IntBox struct{ N int }

func (b *IntBox) Set(s string) { b.N, _ = strconv.Atoi(s) }

func FromStrings[T any, PT Setter[T]](ss []string) []T {
	out := make([]T, len(ss))
	for i, s := range ss {
		PT(&out[i]).Set(s) // &out[i] is *T; PT lets us call Set on it
	}
	return out
}
```

```go
func ExampleJoinAll() {
	fmt.Println(JoinAll([]id{1, 2, 3}, ","))
	// Output: #1,#2,#3
}
```

The constraint `Stringish` (any type with `String() string`) lets `JoinAll` call `x.String()`. Every `fmt.Stringer` already fits.

---

## 4. Generic types

A **type** can have type parameters too. The parameter list follows the type name, and **methods repeat it on the receiver**:

```go
package gens

import "sort"

// Stack is a generic type: the type parameter is part of the TYPE, chosen at instantiation (Stack[int]).
type Stack[T any] struct{ items []T }

func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }

func (s *Stack[T]) Pop() (T, bool) {
	var zero T
	if len(s.items) == 0 {
		return zero, false
	}
	v := s.items[len(s.items)-1]
	s.items = s.items[:len(s.items)-1]
	return v, true
}

func (s *Stack[T]) Len() int { return len(s.items) }

// Set is a generic set. map keys must be comparable.
type Set[T comparable] map[T]struct{}

func NewSet[T comparable](vs ...T) Set[T] {
	s := Set[T]{}
	for _, v := range vs {
		s[v] = struct{}{}
	}
	return s
}
func (s Set[T]) Add(v T)      { s[v] = struct{}{} }
func (s Set[T]) Has(v T) bool { _, ok := s[v]; return ok }
func (s Set[T]) Union(o Set[T]) Set[T] {
	out := NewSet[T]()
	for v := range s {
		out.Add(v)
	}
	for v := range o {
		out.Add(v)
	}
	return out
}

// SortedKeys needs ordering, so this is a FUNCTION with a stricter constraint (methods cannot add constraints).
func SortedKeys[T interface{ ~int | ~string }](s Set[T]) []T {
	out := make([]T, 0, len(s))
	for v := range s {
		out = append(out, v)
	}
	sort.Slice(out, func(i, j int) bool { return out[i] < out[j] })
	return out
}

// Pair holds two values of possibly different types.
type Pair[K comparable, V any] struct {
	Key K
	Val V
}
```

```go
func ExampleStack() {
	var s Stack[string]
	s.Push("a")
	s.Push("b")
	v, _ := s.Pop()
	_, ok := (&Stack[int]{}).Pop()
	fmt.Println(v, s.Len(), ok)
	// Output: b 1 false
}
```

```go
func ExampleSet() {
	a, b := NewSet(1, 2, 3), NewSet(3, 4)
	u := a.Union(b)
	fmt.Println(SortedKeys(u), u.Has(4), a.Has(4))
	// Output: [1 2 3 4] true false
}
```

Notes:

- `Stack[int]` and `Stack[string]` are **distinct types**. `var s Stack[string]` works with its zero value (an empty slice), no constructor needed.
- **A method cannot declare its own type parameters** (Section 10). Operations like `Map` must be **functions** (`MapStack(s, f)`), not methods. This is the most common surprise.
- A method cannot tighten the type's constraint. `SortedKeys` needs ordering but `Set[T comparable]` doesn't guarantee it, so it is a **function** with a stronger constraint.
- Type parameters on a type are written once: `func (s *Stack[T]) Push(v T)` (the `T` here *names* the receiver's parameter, it is not a new one).
- Constructors: `NewSet(1, 2, 3)` infers `T=int`. For a type with no arguments to infer from you must write `NewCache[string, int](2)`.
- `Pair[K comparable, V any]` shows two parameters of different kinds.

---

## 5. Useful building blocks

### A concurrency-safe generic cache

```go
package gens

import "sync"

// Cache is a small concurrency-safe generic cache with a size bound (FIFO eviction).
type Cache[K comparable, V any] struct {
	mu    sync.RWMutex
	max   int
	data  map[K]V
	order []K
}

func NewCache[K comparable, V any](max int) *Cache[K, V] {
	return &Cache[K, V]{max: max, data: make(map[K]V, max)}
}

func (c *Cache[K, V]) Get(k K) (V, bool) {
	c.mu.RLock()
	defer c.mu.RUnlock()
	v, ok := c.data[k]
	return v, ok
}

func (c *Cache[K, V]) Put(k K, v V) {
	c.mu.Lock()
	defer c.mu.Unlock()
	if _, ok := c.data[k]; !ok {
		if len(c.order) >= c.max {
			oldest := c.order[0]
			c.order = c.order[1:]
			delete(c.data, oldest)
		}
		c.order = append(c.order, k)
	}
	c.data[k] = v
}

// GetOrLoad is the generic "memoize" pattern.
func (c *Cache[K, V]) GetOrLoad(k K, load func(K) V) V {
	if v, ok := c.Get(k); ok {
		return v
	}
	v := load(k)
	c.Put(k, v)
	return v
}
```

```go
func ExampleCache_GetOrLoad() {
	c := NewCache[string, int](2)
	calls := 0
	load := func(k string) int { calls++; return len(k) }
	fmt.Println(c.GetOrLoad("aa", load), c.GetOrLoad("aa", load), calls) // second call hits the cache
	c.Put("b", 1)
	c.Put("c", 1) // evicts "aa" (oldest)
	_, ok := c.Get("aa")
	fmt.Println(ok)
	// Output:
	// 2 2 1
	// false
}
```

`Cache[K comparable, V any]`: keys must be comparable (they index a map), values can be anything. `GetOrLoad` is the "memoize" pattern; for production add per-key single-flight (`golang.org/x/sync/singleflight`) so concurrent misses do not run `load` many times. `TestCacheRace` runs 8 goroutines against the cache under `-race` and passes.

### Tiny helpers worth having

- `Ptr[T any](v T) *T` : turn a literal into a pointer (`Ptr(5)`, `Ptr("x")`), handy for optional struct fields.
- `IndexOf[T comparable]`, `Keys[K comparable, V any]` : shown above. (The standard library now provides most of these; see next section before writing your own.)

---

## 6. The standard library's generics

Go 1.21 added generic packages **`slices`**, **`maps`**, **`cmp`**, and the builtins **`min`**, **`max`**, **`clear`**. Prefer them to hand-rolled helpers.

| Need | Use |
|---|---|
| Sort | `slices.Sort(s)` (ordered), `slices.SortFunc(s, func(a, b T) int {...})`, `slices.SortStableFunc` |
| Compare three-way | `cmp.Compare(a, b)` (-1/0/+1), `cmp.Or(a, b, c)` (first non-zero, Go 1.22) |
| Search | `slices.Index`, `slices.Contains`, `slices.BinarySearch`, `slices.IndexFunc` |
| Min/max of a slice | `slices.Min(s)`, `slices.Max(s)`; two values: builtin `min(a, b)`, `max(a, b)` |
| Equality | `slices.Equal(a, b)`, `maps.Equal(m1, m2)` |
| Copy/clone | `slices.Clone(s)`, `maps.Clone(m)`, `maps.Copy(dst, src)` |
| Edit | `slices.Insert`, `slices.Delete`, `slices.Reverse`, `slices.Compact` |
| Map keys/values (Go 1.23+, iterators) | `maps.Keys(m)`, `maps.Values(m)` return `iter.Seq`; `slices.Collect(seq)`, `slices.Sorted(seq)` materialise them |
| Reset | `clear(m)` / `clear(s)` |

```go
func ExampleKeys() {
	m := map[string]int{"b": 2, "a": 1, "c": 3}
	ks := Keys(m)
	slices.Sort(ks)
	fmt.Println(ks)
	// the standard library already does most of this (Go 1.23+ iterators):
	fmt.Println(slices.Sorted(maps.Keys(m)), slices.Max([]int{3, 9, 2}), slices.Index(ks, "c"))
	fmt.Println(slices.SortedFunc(maps.Keys(m), func(a, b string) int { return cmp.Compare(b, a) }))
	// Output:
	// [a b c]
	// [a b c] 9 2
	// [c b a]
}
```

Note `slices.Sorted(maps.Keys(m))`: the idiomatic way to get **deterministic** map-key order (Go map iteration order is randomised on purpose).

---

## 7. Iterators (Go 1.23+)

`iter.Seq[V]` is simply `func(yield func(V) bool)`. A `for ... range` loop can iterate it, and generic helpers can **compose lazily**, without building intermediate slices:

```go
package gens

import "iter"

// Go 1.23+: iter.Seq[V] is just func(yield func(V) bool). Generic helpers compose lazily, no intermediate slices.
func FilterSeq[T any](seq iter.Seq[T], keep func(T) bool) iter.Seq[T] {
	return func(yield func(T) bool) {
		for v := range seq {
			if keep(v) && !yield(v) {
				return
			}
		}
	}
}

func MapSeq[T, U any](seq iter.Seq[T], f func(T) U) iter.Seq[U] {
	return func(yield func(U) bool) {
		for v := range seq {
			if !yield(f(v)) {
				return
			}
		}
	}
}

// Count generates 0,1,2,... forever; consumers stop it with break or Take.
func Count() iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := 0; ; i++ {
			if !yield(i) {
				return
			}
		}
	}
}

func Take[T any](seq iter.Seq[T], n int) iter.Seq[T] {
	return func(yield func(T) bool) {
		if n <= 0 {
			return
		}
		i := 0
		for v := range seq {
			if !yield(v) {
				return
			}
			i++
			if i >= n {
				return
			}
		}
	}
}
```

```go
func ExampleTake() {
	evens := FilterSeq(Count(), func(n int) bool { return n%2 == 0 })
	squares := MapSeq(evens, func(n int) int { return n * n })
	fmt.Println(slices.Collect(Take(squares, 5))) // infinite source, lazy pipeline, stops after 5
	// Output: [0 4 16 36 64]
}
```

`Count()` is **infinite**; the pipeline is lazy, so only five elements are ever computed. `iter.Seq2[K, V]` yields pairs (used by `maps.All`, `slices.All`, `slices.Backward`). If a consumer `break`s, `yield` returns `false` and your iterator **must stop** (that is the `if !yield(v) { return }` in every helper). Ignoring that return value is the classic iterator bug.

---

## 8. Advanced tricks

### 8.1 The pointer-receiver constraint

You want a generic function to create values of `T` and call a **pointer-receiver** method on them. `T` itself has no such method (method sets, `interfaces.md` Section 3), `*T` does. Constrain a *second* type parameter `PT` to be "a `*T` with the method":

```go
type Setter[T any] interface {
    *T            // PT must be a pointer to T
    Set(string)   // ... that has this method
}
func FromStrings[T any, PT Setter[T]](ss []string) []T { ... PT(&out[i]).Set(s) ... }
```

```go
func ExampleFromStrings() {
	boxes := FromStrings[IntBox]([]string{"10", "20", "x"}) // T=IntBox; PT inferred as *IntBox
	fmt.Println(boxes)
	// Output: [{10} {20} {0}]
}
```

(`FromStrings[IntBox](...)`: you give `T`; the compiler infers `PT = *IntBox`.) This is how `encoding/json`-style "construct and fill" helpers are written generically.

### 8.2 Type switch on a type parameter

You cannot write `switch v.(type)` on a `T`-typed value directly; convert to `any` first:

```go
func ExampleDescribe() {
	fmt.Println(Describe(7), Describe("s"), Describe(2.5))
	// Output: int 7 string "s" other float64
}
```

Use sparingly: needing this usually means the function should not be generic (use an interface method or separate functions).

### 8.3 Generic type aliases (Go 1.24)

```go
type Dict[V any] = map[string]V      // an alias, not a new type: Dict[int] IS map[string]int
```

```go
func ExampleDict() {
	d := Dict[int]{"a": 1}
	fmt.Printf("%T\n", d)
	// Output: map[string]int
}
```

Aliases help when migrating types between packages or giving a short name to a parameterised type.

### 8.4 Constraints can combine

```go
type Integer interface{ ~int | ~int8 | ~int16 | ~int32 | ~int64 }
type Float   interface{ ~float32 | ~float64 }
type Number  interface{ Integer | Float }            // unions of constraint interfaces
type OrderedStringer interface { cmp.Ordered; fmt.Stringer }   // union terms AND methods
```

---

## 9. How generics work inside (and what they cost)

### The implementation: GC-shape stenciling with dictionaries

Go does not generate a fresh copy of the function for every type (C++ templates), nor box everything (Java generics). It compiles **one copy per "GC shape"**: types with the same underlying memory layout *as seen by the garbage collector* share one body, and a hidden **dictionary** argument carries the exact type information (for method calls, conversions to interfaces, `reflect`).

Real evidence: the symbols the linker produced for these calls (`go tool nm`), from a test program calling `Sum` with `int`, `MyInt` (underlying `int`) and `float64`, and `First` with `string`, `*int`, `*Big`, `Big`:

```text
main.Sum[go.shape.float64]      <- float64
main.Sum[go.shape.int]          <- BOTH int and MyInt share this one body
main.First[go.shape.string]
main.First[go.shape.*uint8]     <- ALL pointer types (*int and *Big) share this one body
main.First[go.shape.struct ...] <- Big (a struct) gets its own
```

Four `First` call sites and three `Sum` call sites produced only five function bodies: **pointers share one shape**, so `Map[*A, *B]` and `Map[*C, *D]` run the same machine code.

### What it costs

```
 Sum over 1024 ints (ns/op, 3 runs each, Go 1.24):
   hand-written for []int          445 - 525
   generic Sum[T Number]           437 - 530     <- same speed: basic-type shapes compile to direct arithmetic
   via interface slice []Valuer   2,713 - 2,767  <- ~6x slower: dynamic call + boxing + cache misses
```

So for **numeric/basic types, generics are as fast as hand-written code**, and much faster than an interface-based design. The costs to know about:

| Situation | Effect |
|---|---|
| `T` is a basic type (`int`, `float64`, `string`) | Direct code; no overhead |
| `T` is a **pointer** type, and you call methods on it through the constraint | The call goes through the **dictionary** (indirect), roughly like an interface call; inlining is limited |
| Many different **non-pointer shapes** (many struct layouts) | More compiled bodies: slightly larger binary |
| Converting `T` to `any` / `fmt` inside the function | Boxing allocation, same as non-generic code |
| Compile time | Generics add some; normally negligible |

**Takeaway:** use generics for containers and algorithms over *values*; do not expect a speed-up for generic code whose hot path calls methods on pointer type arguments. **Measure** with a benchmark/profile (see `profiling.md`) instead of assuming either way; implementation details may change between releases **(verify)**.

---

## 10. Limitations, with the real compiler errors

Captured with Go 1.24.7:

**1. Type does not satisfy the constraint**

```go
type P struct{ X int }
_ = Max(P{1}, P{2})     // Max[T cmp.Ordered]
```
```text
./main.go:9:22: P does not satisfy cmp.Ordered (P missing in ~int | ~int8 | ~int16 | ~int32 | ~int64 | ~uint | ... | ~float32 | ~float64 | ~string)
```
Fix: pass an ordered type, or take a comparison function (`slices.SortFunc` style: `func(a, b T) int`).

**2. Methods cannot have their own type parameters**

```go
func (b Box[T]) Map[U any](f func(T) U) U { ... }
```
```text
./main.go:5:20: syntax error: method must have no type parameters
```
Fix: make it a function: `func MapBox[T, U any](b Box[T], f func(T) U) U`.

**3. Cannot infer a type parameter that appears only in the result**

```go
func Zero[T any]() T { var z T; return z }
_ = Zero()
```
```text
./main.go:5:23: in call to Zero, cannot infer T (declared at ./main.go:3:11)
```
Fix: `Zero[int]()`.

**4. `==` needs `comparable`**

```go
func Eq[T any](a, b T) bool { return a == b }
```
```text
./main.go:3:38: invalid operation: a == b (incomparable types in type set)
```
Fix: `[T comparable]`.

**5. Forgetting `~`** (shown in Section 3).

Other limits you will meet:

- **No generic methods** (above), **no operator overloading**, **no specialisation** (you cannot provide a different implementation for `int`), **no default type arguments**.
- **You cannot use a type parameter as a constant**, nor take `unsafe.Sizeof(T)` as a constant expression.
- **Embedding a type parameter** in a struct (`struct{ T }`) is not allowed.
- **Type switches on `T`** need the `any(v)` conversion (Section 8.2).
- **Constraint interfaces cannot be used as ordinary types**: `var n Number` is an error.
- **Generic type inference does not look at the receiving variable's declared type in every case**; add explicit arguments when the compiler asks.

---

## 11. Generics vs interfaces vs plain code

```
              Is the algorithm the SAME for every type, only the element type varies?
                                   |
                  yes ---------------------------------- no (behaviour differs per type)
                   |                                       |
        Generics (Map, Set, Cache, Max)          Interface (Shape.Area, io.Reader, Handler)
                   |
     Is there only ONE type in your program using it?  -> then just write it concretely (copy later if needed)
```

| Question | Generics | Interface | Concrete code |
|---|---|---|---|
| Containers/collections (`Stack`, `Set`, `Cache`) | **Best** | Needs boxing (`any`) | Only for one type |
| Algorithms (`Map`, `Filter`, `Sort`, `Max`) | **Best** | `sort.Interface` style: verbose | One per type |
| Different behaviour per type (polymorphism) | No (same code runs for all `T`) | **Best** | Switch statements |
| Plugins / runtime-chosen implementation | No (types are fixed at compile time) | **Best** | n/a |
| Performance on basic types | **As fast as concrete** | Slower (dispatch + boxing) | Fastest |
| Readability for newcomers | Medium | High | **Highest** |

**The Go team's own advice**, restated: write ordinary code first; introduce a type parameter when you notice you are writing the *same function repeatedly for different types*, or building a container. Do not make a function generic "in case" (YAGNI). A generic function whose body is one `switch any(v).(type)` is an interface method in disguise.

**Generics and interfaces together:** constraints *are* interfaces. A generic function with `[T Shape]` (method constraint) is legal and, for pointer types, costs roughly what an interface call costs (Section 9): use it when you also need to **return or store `T`** (so the caller keeps the concrete type) rather than an interface value.

---

## 12. Pitfall cheat sheet

| Symptom | Cause | Fix |
|---|---|---|
| `X does not satisfy Y` | Type outside the constraint's set | Check constraint; use `~`; or relax the constraint |
| `cannot infer T` | `T` appears only in results/not in args | `F[Type](...)` |
| `method must have no type parameters` | Tried a generic method | Free function |
| `incomparable types in type set` | Used `==` with `any` | `comparable` |
| Runtime panic comparing a `comparable` interface value | Since 1.20, interface types satisfy `comparable`; if the dynamic type is a slice/map, `==` panics at run time | Use concrete key types |
| `var n Number` does not compile | Constraint interface used as a type | Use it only in `[T Number]` |
| Returned `nil` for `T` does not compile | `T` may not be nillable | `var zero T; return zero` |
| Iterator keeps running after `break` | Ignored `yield` result | `if !yield(v) { return }` |
| Slow generic code on pointer type arguments | Dictionary-based dispatch | Benchmark; consider concrete code in the hot path |
| `slices.Sort` on a slice of structs fails | Structs are not `cmp.Ordered` | `slices.SortFunc` with `cmp.Compare` on fields |
| Aliasing bugs after `slices.Delete`/`Insert` | They modify the backing array in place and return the new slice | Always use the returned slice; clone first if shared |
| Over-engineered `Repository[T Entity, ID comparable]` | Abstraction without a second use | Start concrete |

---

## 13. Version notes

| Version | Generics-related change |
|---|---|
| Go 1.18 | Generics introduced: type parameters, constraints, `any`, `comparable` |
| Go 1.20 | `comparable` satisfied by interface types (with the run-time-panic caveat) |
| Go 1.21 | `slices`, `maps`, `cmp` packages; builtins `min`, `max`, `clear`; much better type inference |
| Go 1.22 | `cmp.Or`; per-iteration loop variables (closures/goroutines in generic code behave intuitively) |
| Go 1.23 | `iter.Seq`/`iter.Seq2`, range-over-func, `slices.Collect/Sorted`, `maps.Keys/Values` as iterators |
| Go 1.24 | **Generic type aliases** fully supported |
| Newer releases | Further inference/performance work **(verify)**; check the release notes for your toolchain |

---

## 14. Practice exercises

1. **Warm-up.** Write `Contains[T comparable]`, `Unique[T comparable]` (preserve order), and `GroupBy[T any, K comparable](xs []T, key func(T) K) map[K][]T`. Test each with ints and structs.
2. **A typed event bus.** `Bus[E any]` with `Subscribe(func(E))` and `Publish(E)`; make it goroutine-safe and race-tested.
3. **LRU cache.** Turn `Cache` into a real LRU using `container/list`, generic over `K comparable, V any`; add a `Len()` and eviction callback.
4. **Result type.** `type Result[T any] struct{ Val T; Err error }` with `Map` as a **function** (why not a method?) and `Collect([]Result[T]) ([]T, error)`.
5. **Iterator pipeline.** Implement `Zip[A, B any](a iter.Seq[A], b iter.Seq[B]) iter.Seq2[A, B]` and `Chunk[T any](seq iter.Seq[T], n int) iter.Seq[[]T]`; test early `break`.
6. **Measure.** Benchmark `Map` on `[]int` versus a hand-written loop, then on `[]*T` with a method call through a constraint; read the generated symbols with `go tool nm` and compare with Section 9.

---

## References

Only primary sources. The URLs could not be fetched while writing; confirm they resolve.

1. **The Go Programming Language Specification: "Type parameter declarations", "Type constraints", "Instantiations"** (go.dev/ref/spec). Normative rules behind Sections 2-4 and 10.
2. **Go Blog: "An Introduction To Generics"** and **"When To Use Generics"** (go.dev/blog/intro-generics, go.dev/blog/when-generics). The authors' own explanation and the guidance summarised in Section 11.
3. **Go Blog: "All your comparable types"** (go.dev/blog/comparable). Why `comparable` changed in Go 1.20 and the run-time-panic caveat.
4. **Go Proposal: "Type Parameters Proposal" and the GC shape stenciling design** (go.googlesource.com/proposal, `design/generics-implementation-dictionaries-go1.18.md`). The source of the dictionary + GC-shape implementation described in Section 9.
5. **Package docs: `slices`, `maps`, `cmp`, `iter`** (pkg.go.dev/slices and siblings). The authoritative function list for Sections 6-7.
