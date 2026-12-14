# Go Maps and Slices

> Audience: a working Go engineer who wants to stop being surprised. Every "tricky scenario" below has a test in the companion module (`ms-examples.tar.gz`); the outputs quoted are **real captured output** from Go 1.24.7 on linux/amd64 (2 vCPUs), run with `go test -race -v`. Timings are one run on a small VM — treat them as shape, not benchmarks.
> Not covered: `sync.Map` internals, generics (see `generics.md`), interface internals (see `interfaces.md`).

## Contents
- [0. How to read this guide](#0-how-to-read-this-guide)
- **Part A — Slices**
  - [A1. The mental model: array + window](#a1-the-mental-model-array--window)
  - [A2. Slicing, len, cap — and reslicing past len](#a2-slicing-len-cap--and-reslicing-past-len)
  - [A3. The append aliasing trap](#a3-the-append-aliasing-trap)
  - [A4. How append grows](#a4-how-append-grows)
  - [A5. The full slice expression `a[lo:hi:max]`](#a5-the-full-slice-expression-alohimax)
  - [A6. A tiny sub-slice can pin a huge array](#a6-a-tiny-sub-slice-can-pin-a-huge-array)
  - [A7. `range` semantics and loop variables](#a7-range-semantics-and-loop-variables)
  - [A8. Passing slices to functions](#a8-passing-slices-to-functions)
  - [A9. nil vs empty](#a9-nil-vs-empty)
  - [A10. Delete, filter, insert — safely](#a10-delete-filter-insert--safely)
  - [A11. `copy`](#a11-copy)
  - [A12. 2-D slices](#a12-2-d-slices)
  - [A13. Arrays vs slices, and conversions](#a13-arrays-vs-slices-and-conversions)
  - [A14. Runtime panics decoded](#a14-runtime-panics-decoded)
  - [A15. Pre-allocation](#a15-pre-allocation)
- **Part B — Maps**
  - [B1. The mental model](#b1-the-mental-model)
  - [B2. nil map, comma-ok, zero values](#b2-nil-map-comma-ok-zero-values)
  - [B3. Iteration order is randomized](#b3-iteration-order-is-randomized)
  - [B4. Mutating a map while ranging](#b4-mutating-a-map-while-ranging)
  - [B5. Map values are not addressable](#b5-map-values-are-not-addressable)
  - [B6. What can be a key — NaN, ±0, interfaces](#b6-what-can-be-a-key--nan-0-interfaces)
  - [B7. Maps are references; `Clone` is shallow](#b7-maps-are-references-clone-is-shallow)
  - [B8. Maps do not shrink](#b8-maps-do-not-shrink)
  - [B9. Size hints](#b9-size-hints)
  - [B10. Concurrency: the fatal error and three fixes](#b10-concurrency-the-fatal-error-and-three-fixes)
  - [B11. Idioms: sets, counters, multimaps, sorted output](#b11-idioms-sets-counters-multimaps-sorted-output)
- **Part C — Together**
  - [C1. Maps of slices, slices of maps](#c1-maps-of-slices-slices-of-maps)
  - [C2. 12 "what does this print?" drills](#c2-12-what-does-this-print-drills)
  - [C3. Version timeline](#c3-version-timeline)
  - [C4. Production checklist](#c4-production-checklist)
  - [C5. References](#c5-references)

## 0. How to read this guide

Each trap is shown as: **the code → what you'd expect → what actually happens (captured) → why → the fix**. If you only have 20 minutes, read A1, A3, A6, A8, B3, B5, B8, B10 and the drills in C2.

Everything runs as:

```bash
tar xzf ms-examples.tar.gz && cd ms
CGO_ENABLED=1 go test -race -v ./...          # all traps, with assertions
go build -o /tmp/racemap ./cmd/racemap && /tmp/racemap   # the fatal map-race demo
```

---

# Part A — Slices

## A1. The mental model: array + window

A slice is **not** a container. It is a 3-word *view* onto an array someone else owns:

```
 slice header (24 bytes on 64-bit)             backing array (heap or stack)
┌───────────┬───────┬───────┐                ┌───┬───┬───┬───┬───┬───┬───┬───┐
│ ptr  ─────┼───────┼───────┼──────────────▶ │ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │
│ len = 3   │       │       │                └───┴───┴───┴───┴───┴───┴───┴───┘
│ cap = 8   │       │       │                  ▲───len───▲
└───────────┴───────┴───────┘                  ▲─────────── cap ───────────────▲
```

* `len` = how many elements you may index. `cap` = how many exist from `ptr` to the **end of the array**.
* Assigning a slice, passing it to a function, or returning it **copies the 24-byte header**, never the elements. Two slices with overlapping windows see each other's writes.
* The header is a value; the array is shared. Nearly every slice surprise is one of: *"I thought it copied the array"* or *"I thought my header change was visible to the caller."*

Captured:

```
sizeof(slice header)=24 bytes; sizeof(array [4]int)=32
```

## A2. Slicing, len, cap — and reslicing past len

```go
a := make([]int, 3, 10)
b := a[1:2]
// b: ptr -> &a[1], len = 1, cap = 10-1 = 9
b = b[:5]     // legal! len may grow up to cap
```
Captured:
```
a: len=3 cap=10 | b=a[1:2]: len=1 cap=9 (cap counts to END of backing array)
b[:5] len=5 (exposes elements of a's array beyond a's len)
```
**Why it matters:** the elements between `len` and `cap` are *real memory that other slices may be using*. Reslicing `s[:cap(s)]` hands you whatever is there — stale data, or another slice's live data. Treat `cap` as "room I may write to **if nobody else owns it**" — which you usually cannot prove (see A3).

## A3. The append aliasing trap

`append(s, x)` does one of two things, decided by `len(s) < cap(s)`:

```
 room left (len < cap)                        full (len == cap)
 write x INTO the shared array;               allocate NEW array (bigger), copy,
 return header with len+1                     write x there; return header to the NEW array
 → result ALIASES s                           → result is DETACHED from s
```
Scenario 1 — two appends from the same parent:

```go
a := make([]int, 3, 4)
b := append(a, 100)
c := append(a, 200)      // same slot as b[3]!
```
Captured:
```
cap(a)=4: b=[0 0 0 200] c=[0 0 0 200]  b[3] was clobbered: true
cap(a)=len: b2=[0 0 0 0 100] c2=[0 0 0 0 200] independent
```
Same code, different `cap` → **opposite behavior**. This is why "does append copy?" has no static answer; code that "works in tests" (small, full slices) can corrupt under production sizes.

Scenario 2 — detach after growth:

```go
x := []int{1, 2, 3}      // cap 3
y := append(x, 4)        // reallocates
x[0] = 99
// y == [1 2 3 4]  -- x and y no longer share
```
Captured: `after realloc, x[0]=99 but y=[1 2 3 4] (no longer shared)`

**Rules that keep you safe**
1. Always use the result: `s = append(s, x)`. Never discard it.
2. Never keep using the old slice *and* the new one expecting either sharing or independence.
3. If you hand out sub-slices of a buffer you will later append to, limit capacity (A5) or copy.
4. A function that returns `append(param, ...)` may or may not alias `param` — document it, or `slices.Clone` first.

## A4. How append grows

Captured for `[]int` appended one at a time, and `[]byte`:

```
cap sequence for []int:  1 2 4 8 16 32 64 128 256 512 848 1280 1792 2560
cap sequence for []byte: 8 16 32 64 128 256 512
append(nil, 5 elems) -> len=5 cap=6
```
Reading it:
* Small slices **double** until 256 elements; after that growth tapers toward ~1.25× using `newcap += (newcap + 3*256) / 4` (Go ≥ 1.18). E.g. `512 + (512+768)/4 = 832`, which the allocator **rounds up to a size class** → 848 (6784 bytes).
* `[]byte` starts at 8 because the smallest size class is 8 bytes; `append(nil, 5 ints)` wants 40 bytes → rounded to the 48-byte class → cap 6. So **never assume cap == what you asked for**.
* Appending many at once jumps straight to the required size (then rounds), skipping the doubling.
* Exact numbers vary by element size and Go version (the formula changed in 1.18) — never hard-code them; only rely on "amortized O(1), may reallocate".

Implication: an append that triggers growth copies *all* elements — O(n). Amortized cost is fine, but a pointer/aliasing assumption across that boundary is not (A3), and a hot loop growing from empty wastes allocations (A15).

## A5. The full slice expression `a[lo:hi:max]`

`s[lo:hi]` has `cap = cap(s) - lo`. The 3-index form sets `cap = max - lo`, so you can **cap the window** and force the next append to copy.

```go
base := []int{0, 1, 2, 3, 4, 5}
sub := base[1:3];      sub = append(sub, 999)   // base becomes [0 1 2 999 4 5]  ← clobbered
sub  = base[1:3:3];    sub = append(sub, 999)   // base untouched
```
Captured:
```
a[1:3] append clobbers parent: base=[0 1 2 999 4 5]
a[1:3:3] append reallocates: base=[0 1 2 3 4 5] sub=[1 2 999]
```
Use it whenever you return or store a sub-slice of a buffer you still own — parsers handing out tokens, `bytes.Buffer`-like code, slab allocators. (The standard library does this: e.g. `bufio.Scanner` documents that returned slices are overwritten by the next `Scan`; that is the *opposite* contract and a classic bug when you retain them.)

## A6. A tiny sub-slice can pin a huge array

The GC frees an array only when **no slice points anywhere into it**. Keep 8 bytes of a 10 MiB buffer and you keep all 10 MiB.

```go
func headOf(b []byte) []byte   { return b[:8] }                  // leaks
func headCopy(b []byte) []byte { return slices.Clone(b[:8]) }    // fixed
```
Test: read 20 buffers of 10 MiB, keep only the first 8 bytes of each.
Captured:
```
keeping 20 x 8-byte heads: leaky=200 MiB retained; with Clone=0.01 MiB
```
This is the classic cause of "our service RSS grows although we only cache small IDs/headers". Typical sources: `line[:n]` of a big read buffer, `strings`/`[]byte` slices of a large HTTP body or file, `bytes.Split` results kept in a long-lived map. Fix: `slices.Clone`/`strings.Clone` (or `string([]byte)` conversion) **at the boundary where data becomes long-lived**.

Related: removing elements from a `[]*T` leaves the pointer in the tail of the array (A10) — same family, different root.

## A7. `range` semantics and loop variables

**`range` evaluates its operand once.** The loop iterates the *original header*; appending inside the loop doesn't extend iteration. And for an **array** it iterates a **copy**, for a slice it sees live writes.

```go
s := []int{1, 2, 3}
for i, v := range s {
    if i == 0 { s = append(s, 4); s[1] = 20 }   // cap 3 -> realloc; s now points elsewhere
    ...v...
}
// seen=[1 2 3] final s=[1 20 3 4]
arr := [3]int{1,2,3}; for i, v := range arr { if i==0 { arr[1]=20 } }  // v at i=1 is still 2
sl  := []int{1,2,3};  for i, v := range sl  { if i==0 { sl[1]=20 } }   // v at i=1 is 20
```
Captured:
```
range evaluated once: seen=[1 2 3] final s=[1 20 3 4]
array range (copy) saw [1 2 3]; slice range saw [1 20 3]
```
**`v` is a copy of the element.** `for _, it := range items { it.n *= 10 }` modifies the copy. Index in: `for i := range items { items[i].n *= 10 }` (captured: `[{10} {20}]`).

**Loop variable capture changed in Go 1.22** (when `go.mod` says `go 1.22`+): each iteration gets a *new* `v`, so `&v` and closures capture per-iteration values.
```
Go1.22+ &v per iteration: 1 2 3 (pre-1.22 would be 3 3 3)
```
The test file asserts this and will fail if your module's `go` directive is older — a deliberate canary. Beware: a library still declaring `go 1.21` keeps the old behavior for *its* code.

## A8. Passing slices to functions

The callee gets a **copy of the header**. So:

| In callee | Visible to caller? | Why |
|-----------|-------------------|-----|
| `s[i] = x` (i < len) | **yes** | same array |
| `s = append(s, x)` | **no** (len unchanged) | callee's header changed |
| `s = s[1:]` | no | callee's header changed |
| `append` into spare capacity | the *array slot* changes, caller's `len` doesn't see it — **but a later caller append overwrites it** | aliasing (A3) |

```go
func appendInside(s []int)  { s = append(s, 1) }
func setInside(s []int)     { s[0] = 42 }
func appendPtr(s *[]int)    { *s = append(*s, 1) }
s := make([]int, 1, 10)
appendInside(s)  // len(s) still 1, but s[:2][1] is now 1 !
```
Captured:
```
appendInside: len(s)=1 (caller's header unchanged) but array slot 1 = 1 (!)
setInside: s[0]=42 visible
appendPtr: len(s)=2
```
Idiomatic APIs: **return the new slice** (`func Add(s []T, x T) []T`, like `append`) or take `*[]T`. The "mutates but caller doesn't see growth" half-behavior is the worst of both worlds.

## A9. nil vs empty

```go
var n []int      // nil:   ptr == nil, len 0, cap 0
e := []int{}     // empty: ptr != nil (points at a zero-size sentinel), len 0
```
Captured:
```
nil==nil:true empty==nil:false len both 0/0 | json nil=null empty=[] | DeepEqual=false | slices.Equal=true
```
* `len`, `cap`, `range`, `append`, `copy`, `slices.*` all treat them identically — **use `len(s) == 0` to test emptiness**, not `s == nil`.
* They differ at API boundaries: **JSON** (`null` vs `[]` — a frequent client-breaking bug), `reflect.DeepEqual`/`testify.Equal`, `gob`, and any code testing `== nil`.
* Rule of thumb: return `nil` for "no results" internally; at an HTTP boundary decide explicitly (`if s == nil { s = []T{} }`) when clients expect `[]`.

## A10. Delete, filter, insert — safely

**Delete index i (order preserved):**
```go
s = append(s[:i], s[i+1:]...)       // [0 1 2 3 4 5] delete idx2 -> [0 1 3 4 5]
s = slices.Delete(s, i, i+1)        // same, plus zeroes the vacated tail (Go ≥ 1.22)
```
**Why `slices.Delete` zeroes the tail:** with `[]*T`, the naive form leaves a live pointer in the array slot past `len`, keeping the object alive and hiding a leak:
```
after naive delete tail slot still holds pointer: ps[2]=&{3} (keeps object alive)
slices.Delete zeroes the tail (Go 1.22+): backing tail=<nil>
```
**Delete without preserving order (O(1)):** `s[i] = s[len(s)-1]; s[len(s)-1] = zero; s = s[:len(s)-1]`.

**Filter in place** reuses the array — efficient, but it **destroys the original** (and anyone else aliasing it):
```go
orig := []int{1,2,3,4,5,6}
evens := orig[:0]
for _, v := range orig { if v%2 == 0 { evens = append(evens, v) } }
// evens=[2 4 6] orig now=[2 4 6 4 5 6]  ← corrupted
```
Captured: `in-place filter: evens=[2 4 6] orig now=[2 4 6 4 5 6] (corrupted!)`.
Use in place only when you *own* the slice and discard the original; otherwise allocate a new result. `slices.DeleteFunc(s, pred)` is the in-place version with tail clearing (`[1 2 3 4]` → `[1 3]`).

**Insert at i:** `s = slices.Insert(s, i, x)` (O(n), may reallocate). Hand-rolled: `s = append(s, zero); copy(s[i+1:], s[i:]); s[i] = x`.

Performance note: repeated `Delete`/`Insert` in a loop is O(n²). Build a new slice or use a different structure.

## A11. `copy`

`copy(dst, src)` copies `min(len(dst), len(src))` elements, handles overlap correctly (memmove), returns the count.

```go
a := []int{1,2,3,4,5};  copy(a[1:], a)       // a = [1 1 2 3 4], n=4  (shift right)
dst := make([]int, 2);  copy(dst, []int{7,8,9})   // n=2, dst=[7 8]
var e []int;            copy(e, []int{1})         // n=0 !
```
Captured:
```
copy overlap n=4 a=[1 1 2 3 4]
copy returns min(len): n=2 dst=[7 8]
copy into len-0 dst copies 0 (a common bug: dst := make([]T, 0, n))
```
**The bug:** `dst := make([]T, 0, len(src)); copy(dst, src)` copies nothing — copy uses `len`, not `cap`. Write `make([]T, len(src))` or `slices.Clone(src)` / `append([]T(nil), src...)`.

## A12. 2-D slices

```go
wrong := make([][]int, 2)
row := make([]int, 2)
for i := range wrong { wrong[i] = row }   // every row is the SAME array
wrong[0][0] = 1                            // [[1 0] [1 0]]
```
Captured: `shared rows: [[1 0] [1 0]]`.

Right (and faster — one allocation, contiguous, cache-friendly): allocate a flat slab and cut rows with capped windows:
```go
flat := make([]int, rows*cols)
grid := make([][]int, rows)
for i := range grid { grid[i] = flat[i*cols : (i+1)*cols : (i+1)*cols] }
```
Captured: `flat-backed rows: [[1 0 0] [0 0 0]]`. The 3-index form stops a row `append` from bleeding into the next row.

## A13. Arrays vs slices, and conversions

* `[3]int` is a **value type**: assignment copies all elements; length is part of the type; comparable with `==`; usable as a map key. `[]int` is none of those.
* `a[:]` makes a slice that **aliases** the array.
* Go 1.20+: slice → array **copy** `[2]int(s)`; slice → array **pointer** `(*[2]int)(s)` aliases. Both panic if `len(s)` is too short.

```
a=[1 8 3] b=[9 2 3] (arrays are values; a[:] aliases)
array conv copy=[100 8], pointer conv aliases: a=[55 8 3]
short slice->array panics: runtime error: cannot convert slice with length 3 to array or pointer to array with length 5
```
Use arrays for fixed-size keys (`[16]byte` UUIDs, `[32]byte` hashes) and zero-allocation fixed buffers; pass big arrays by pointer.

## A14. Runtime panics decoded

```
index      -> runtime error: index out of range [5] with length 2
slice>cap  -> runtime error: slice bounds out of range [:5] with capacity 4
low>high   -> runtime error: slice bounds out of range [3:1]
s[:4] legal (len 2, cap 4): [0 0 0 0]
```
Reading `s[a:b]`: need `0 ≤ a ≤ b ≤ cap(s)` (for slices; for strings/arrays, `len`). Note the *upper* bound is **capacity**, not length — the message says "with capacity" for exactly that reason.

## A15. Pre-allocation

When the final size is known (or estimable), allocate once:
```
BenchmarkAppendNoPrealloc-2   97735 ns/op   357625 B/op   19 allocs/op
BenchmarkAppendPrealloc-2     24381 ns/op    81920 B/op    1 allocs/op
```
(10,000 ints; ~4× faster, 19 → 1 allocation, one run on a 2-vCPU VM.) Patterns: `make([]T, 0, n)` + append, or `make([]T, n)` + index assign. For a speculative upper bound, don't over-reserve unbounded sizes from untrusted input (a request claiming `n = 1<<40` is a DoS).

`slices` package essentials (Go ≥ 1.21): `Clone, Equal, Contains, Index, Insert, Delete, DeleteFunc, Compact, Reverse, Sort, SortFunc, SortStableFunc, BinarySearch, Max, Min, Grow, Clip` (`Clip` = `s[:len:len]`, the A5 idiom). Go ≥ 1.23 adds iterator helpers `Collect, Sorted, Values, All, Chunk`.

---

# Part B — Maps

## B1. The mental model

A map is a **hash table**: `hash(key)` selects a slot group; entries hold key and value; lookups compare the full key. The variable `m` is a **pointer-sized handle** to a runtime structure (`runtime.hmap` / the swiss-table `Map`), which is why maps behave like references (B7).

```
 m ──▶ [ header: count, seed, ... ]
              │  hash(key, seed) → directory → table → group of 8 slots
              ▼
       ┌ctrl bytes┬ slot0 ┬ slot1 ┬ ... ┬ slot7 ┐   (Go ≥ 1.24: "Swiss table": control bytes
       │ h2 h2 .. │ k,v   │ k,v   │     │ k,v   │    filter candidates 8 at a time)
       └──────────┴───────┴───────┴─────┴───────┘
 growth: when load too high, rehash/split into larger tables incrementally
```
* Go 1.24 replaced the older bucket-chain implementation with a **Swiss-table** design; the language semantics below are unchanged (**verify** details/perf deltas for your version in the release notes).
* The per-process random **seed** is why iteration order and hash values differ between runs (B3).
* Keys must be **comparable** (`==` defined); the compiler rejects slices, maps, and funcs as key types.
* Average O(1) lookup/insert/delete; individual inserts can be slower when growth happens.

## B2. nil map, comma-ok, zero values

```go
var m map[string]int       // nil map
m["x"]                      // 0   — reads are fine
len(m); delete(m, "x"); for range m {}   // all fine
m["x"] = 1                  // PANIC
```
Captured:
```
nil map read: 0, len=0, delete ok, range ok
write to nil map -> assignment to entry in nil map
```
**Absent key returns the zero value**, which is indistinguishable from a stored zero:
```
m["zero"]=0 m["missing"]=0  -- indistinguishable without comma-ok
comma-ok: zero present=true, missing present=false
```
Always use `v, ok := m[k]` when zero is a legal value (counts, booleans, "0" prices, empty strings).

**Convenient consequence:** the zero value of the *value type* works as an auto-initialized default:
```go
g[k] = append(g[k], v)   // nil slice append works  → multimap
c[k]++                    // int zero → counter
```
**But nested maps need explicit init:**
```go
nested := map[string]map[string]int{}
nested["a"]["b"] = 1     // PANIC: inner map is nil
// fix: if nested["a"] == nil { nested["a"] = map[string]int{} }
```
Captured: `nested[a][b]=1 without init -> assignment to entry in nil map`.
A struct field of map type (`type S struct{ m map[string]int }`) is nil until you `make` it — **always construct via `NewS()`** or initialize lazily under the same lock that guards writes.

## B3. Iteration order is randomized

The spec says order is **unspecified**; the runtime deliberately randomizes the starting point *each time you range*, so you can't depend on it by accident.
```
20 iterations of the same 8-key map produced 7 distinct orders
deterministic: [0 1 2 3 4 5 6 7]
fmt.Sprint(map) is sorted: map[a:1 b:2 c:3]
```
Consequences:
* Tests that compare output built by ranging a map are **flaky** — sort first.
* Code that uses "first element I get from `range`" as a **random pick** is *not uniformly random* (distribution is biased) — don't use it for sampling.
* Deterministic output (logs, JSON canonicalization, hashing, golden files): collect and sort keys.
```go
for _, k := range slices.Sorted(maps.Keys(m)) { ... }          // Go ≥ 1.23
keys := make([]string, 0, len(m)); for k := range m { keys = append(keys, k) }; sort.Strings(keys)  // older
```
`fmt` and `encoding/json` print maps with **sorted keys**, so you can't "see" the randomness there — a source of false confidence.

## B4. Mutating a map while ranging

* **Delete** during range is explicitly allowed and well-defined: deleted entries not yet reached are **not** produced.
  ```
  delete during range ok: map[1:1 3:3]
  ```
* **Insert** during range is allowed, but a new entry **may or may not** be visited. Captured over 200 runs (3 original keys, each visit inserts one new key):
  ```
  insert during range: visits per run distribution map[3:28 4:46 5:47 6:79] (3..6 possible; NOT deterministic)
  ```
  So code relying on either behavior is wrong. If you need "process everything including what I add", use an explicit work queue (slice) and a loop; if you need "process only the original set", range a snapshot (`slices.Collect(maps.Keys(m))`) and mutate the map freely.
* Reassigning the *variable* (`m = other`) inside the loop does not change the map being iterated.

## B5. Map values are not addressable

```go
type point struct{ X, Y int }
m := map[string]point{"a": {1, 2}}
m["a"].X = 5            // compile error: cannot assign to struct field m["a"].X in map
```
Why: the runtime may **move entries when the table grows**, so `&m[k]` would dangle. The language forbids taking it. Three fixes, all captured:
```
copy-modify-store: map[a:{5 2}]               // p := m[k]; p.X = 5; m[k] = p
pointer values mutate in place: {5 2}          // map[string]*point : m[k].X = 5
slice value element write ok: map[a:[9 2]]     // sm[k][0] = 9 works: header copied, array shared
```
Trade-off **struct values vs pointers**: values are GC-friendlier (no per-entry allocation, no pointers to scan if the struct has none) and copying cost is small for ≤ ~64–128 bytes; pointers avoid copying large structs and allow in-place mutation but add allocation/GC work and make "shared mutable state" possible. For a map with millions of entries, `map[K]V` where K and V contain **no pointers** lets the GC skip scanning it entirely — often a big GC-pause win (**measure** with your workload).

## B6. What can be a key — NaN, ±0, interfaces

```
NaN keys: len=2 lookup ok=false (can only be cleared/ranged)
after clear: len=0
+0/-0 same key: map[-0:neg]
any keys: 1 vs 1.0 are different: len=4
slice as interface key -> runtime error: hash of unhashable type []int
struct/array keys: map[{1 2}:p] map[[1 2]:a]
pointer keys by identity: len=2
```
* **NaN ≠ NaN**, so every `m[NaN] = v` creates a *new, unreachable* entry. You can only remove them with `clear(m)` (Go ≥ 1.21) — `delete` can't find them. Never use floats from computations as keys; if you must, canonicalize (round to int/string).
* **+0 and −0** compare equal → same key; note the printed key afterwards is whichever was stored last (`-0`).
* **`map[any]V` / interface keys**: key equality = same dynamic type **and** equal value, so `1` (int) and `1.0` (float64) are distinct. If the dynamic type is unhashable (slice, map, func), inserting or looking up **panics at runtime** — the compiler can't catch it. Prefer concrete key types.
* **Struct / array keys** work if all fields are comparable — handy for composite keys (`map[[2]int]V`, `map[struct{Tenant, ID string}]V`) without string concatenation.
* **Pointer keys** compare identity, not content: two pointers to equal values are two keys.
* **String keys:** a string key points at its bytes; a small substring of a huge string as a key pins the whole string (same story as A6 — `strings.Clone`).

## B7. Maps are references; `Clone` is shallow

```go
b := a                 // same map
c := maps.Clone(a)     // new map, SAME value contents (shallow)
c["x"][0] = 99         // affects a too: the slice values share arrays
```
Captured:
```
a=map[x:[99] y:[]] (shares with b; slice shared with clone c); len(a)=2 len(c)=3
```
(`a` shows `y` because `b := a; b["y"] = nil` wrote through; `c` is separate for *membership* — len 3 — but not for pointer/slice/map **values**.) For a deep copy, clone the values yourself:
```go
dst := make(map[string][]int, len(src))
for k, v := range src { dst[k] = slices.Clone(v) }
```
Passing a map to a function lets the callee add/delete/modify entries visible to the caller (unlike slices, `len` growth *is* visible). Passing a nil map and letting the callee write will panic — pass `make`d maps or return a new one.

## B8. Maps do not shrink

Deleting entries frees the *values'* referents but **not the table's capacity**. A map that once held a million entries keeps its table at that size until the map itself becomes garbage (the exact behavior is runtime-version dependent — **verify** on yours; the test below asserts what 1.24.7 does).

```go
m := make(map[int][64]byte)
// insert 200_000 → delete all but 100 → HeapAlloc unchanged → rebuild into a new map → freed
```
Captured:
```
200k entries x 64B values: full=20.0 MiB, after deleting all but 100=20.0 MiB, after rebuild=-0.03 MiB (len=100)
```
(Negative number = rounding noise: the rebuilt map is smaller than the baseline measurement.)

Implications:
* **Long-lived maps with bursty size** (per-tenant caches, dedup windows, connection tables, "seen IDs" sets) leak capacity. Fix: periodically **rebuild** into a fresh map when `len` falls far below its high-water mark, or rotate generations (`cur`, `prev`), or use a bounded cache (LRU/TTL).
* `clear(m)` removes entries but **keeps** the table — good for reuse in hot loops, bad for shrinking.
* Deleting while a large `map[K]*V` is retained keeps *tables* around but frees the pointees — don't confuse the two measurements.

## B9. Size hints

`make(map[K]V, n)` pre-sizes for ~n entries and avoids repeated growth:
```
BenchmarkMapNoHint-2   5130027 ns/op   4729362 B/op   530 allocs/op
BenchmarkMapHint-2     4088019 ns/op   2364544 B/op   257 allocs/op
```
(100,000 `int→int` inserts; ~20% faster, half the memory and allocations, one run.) Like slices: use when `n` is known; bound it for untrusted input. The hint is a hint — it is not a hard capacity and the map still grows if exceeded.

## B10. Concurrency: the fatal error and three fixes

Maps are **not safe for concurrent use** when at least one goroutine writes. The runtime detects many violations (best effort — not all) and **kills the whole process**:

```go
m := map[int]int{}
for g := 0; g < 4; g++ { go func() { defer func() { recover() }(); for i := 0; i < 1e6; i++ { m[i%1000] = i } }() }
```
Captured (`cmd/racemap`, exit status 2):
```
fatal error: concurrent map writes

goroutine 18 [running]:
internal/runtime/maps.fatal({0x47eb71?, 0x0?})
...
```
* It's `fatal error`, **not a panic**: `recover()` cannot catch it. A single such race takes down the service.
* Read + write races are also fatal ("concurrent map read and map write"). Plain concurrent *reads* with no writers are fine.
* `go test -race` / `go run -race` finds races the built-in detector misses.

**Fix 1 — `sync.RWMutex` around a private map** (default choice; clear, fast enough):
```go
type SafeMap[K comparable, V any] struct { mu sync.RWMutex; m map[K]V }
func (s *SafeMap[K, V]) Get(k K) (V, bool)   { s.mu.RLock(); defer s.mu.RUnlock(); v, ok := s.m[k]; return v, ok }
func (s *SafeMap[K, V]) Update(k K, f func(V, bool) V) { s.mu.Lock(); defer s.mu.Unlock(); old, ok := s.m[k]; s.m[k] = f(old, ok) }
```
Do read-modify-write **inside one critical section** (`Update`). `Get` then `Set` as two calls is a race at the logic level even though each call is individually safe.

**Fix 2 — shard** to cut lock contention: N independent maps selected by `hash(key) % N`, each with its own mutex (see `Sharded` in the tests). Use when profiling shows lock contention (mutex profile) — not by default.

**Fix 3 — `sync.Map`** for two specific shapes: (a) keys written once, read many times; (b) disjoint sets of keys per goroutine. It stores `any`, has no `len`, and is slower than `RWMutex+map` for general mixed workloads. Treat it as a special-purpose tool.

Test under `-race` (8 goroutines × 1000 updates of 10 keys, executed):
```
RWMutex counter[3]=800 (expect 800), sharded len=10
```
Other options: confine the map to **one owner goroutine** and talk to it via channels (no locks, serialized); or **copy-on-write** (`atomic.Pointer[map]`, build a new map for each update, readers get a consistent snapshot — great for rarely-updated config/routing tables).

## B11. Idioms: sets, counters, multimaps, sorted output

```go
set := map[string]struct{}{}; set["a"] = struct{}{}; _, has := set["a"]    // struct{}{} costs 0 bytes
freq := map[string]int{}; for _, w := range words { freq[w]++ }            // counter
idx := map[string][]int{}; idx[k] = append(idx[k], v)                      // multimap
top := slices.SortedFunc(maps.Keys(freq), func(a, b string) int { return freq[b] - freq[a] })
```
Captured: `freq=map[a:3 b:2 c:1] top=a`.
`maps` package (Go ≥ 1.21/1.23): `Clone, Copy, DeleteFunc, Equal, EqualFunc` and iterators `Keys, Values, All, Collect, Insert`.

---

# Part C — Together

## C1. Maps of slices, slices of maps

* `map[K][]V` + `append` is safe on missing keys (nil append). **Aliasing returns:** if two keys store slices that share an array, appending through one can overwrite the other. Build each value from its own allocation; `slices.Clone` when you store something you were handed.
* Returning `m[k]` hands the caller an alias of the stored slice — they can mutate your internal state. Return `slices.Clone(m[k])` or expose iteration/read-only methods.
* `[]map[K]V`: each element is its own handle. `make([]map[string]int, n)` gives **n nil maps** — initialize each. `for _, mm := range s { mm["x"] = 1 }` works (the handle is copied, the map is shared) but panics for nil elements.
* Map of maps and `sync.Mutex` inside values: copying a struct value containing a mutex out of a map copies the lock (vet `copylocks` catches it). Store pointers (`map[K]*Entry`) for values that contain mutexes or must be mutated in place.

## C2. 12 "what does this print?" drills

Answers at the bottom — try before reading.

```go
// 1
a := []int{1, 2, 3}; b := a[:2]; b = append(b, 99); fmt.Println(a)
// 2
a := make([]int, 3, 3); b := append(a, 4); b[0] = 7; fmt.Println(a[0])
// 3
s := []int{1, 2, 3}; for i := range s { s = append(s, i) }; fmt.Println(len(s))
// 4
var s []int; fmt.Println(s == nil, len(s), cap(s)); s = append(s, 1); fmt.Println(s == nil)
// 5
a := [3]int{1,2,3}; for i, v := range a { a[2] = 10; if i == 2 { fmt.Println(v) } }
// 6
s := []int{1,2,3,4,5}; t := s[1:3]; fmt.Println(len(t), cap(t))
// 7
s := []int{1,2,3,4}; s = append(s[:1], s[2:]...); fmt.Println(s, len(s), cap(s))
// 8
m := map[string]int{}; m["a"]++; m["a"]++; v, ok := m["b"]; fmt.Println(m["a"], v, ok)
// 9
var m map[string]int; fmt.Println(m["x"], len(m)); m["x"] = 1
// 10
type T struct{ n int }; m := map[string]T{"a": {1}}; t := m["a"]; t.n = 2; fmt.Println(m["a"].n)
// 11
m := map[float64]int{}; nan := math.NaN(); m[nan] = 1; m[nan] = 2; fmt.Println(len(m))
// 12
fn := func(s []int) { s = append(s, 1); s[0] = 9 }; x := make([]int, 1, 1); fn(x); fmt.Println(x)
```
**Answers.** 1) `[1 2 99]` (cap 3 → in-place). 2) `0` (a is full → append reallocated, so `b[0]=7` is invisible). 3) `6` (range evaluated once with len 3). 4) `true 0 0` then `false`. 5) `3` (range over array iterates a copy). 6) `2 4`. 7) `[1 3 4] 3 4`. 8) `2 0 false`. 9) `0 0` then **panic** on the write. 10) `1` (copy modified, not stored). 11) `2` (NaN never equal). 12) `[0]` (append realloc'd; `s[0]=9` wrote to the new array).

## C3. Version timeline

| Go | Change relevant here |
|----|----------------------|
| 1.18 | append growth formula revised (smooth 2× → 1.25× transition after 256) |
| 1.20 | slice → array and array-pointer conversions |
| 1.21 | `clear`, `min`/`max` builtins; `slices` and `maps` packages |
| 1.22 | per-iteration loop variables (needs `go 1.22` in go.mod); `slices.Delete`/`DeleteFunc`/`Compact` zero removed tail elements |
| 1.23 | range-over-func iterators; `maps.Keys/Values`, `slices.Collect/Sorted/Values/All/Chunk` |
| 1.24 | Swiss-table map implementation (**verify** release-note details) |

## C4. Production checklist

1. Test emptiness with `len(x) == 0`; at JSON boundaries decide `null` vs `[]`.
2. Always assign `append`'s result; don't alias-and-append — use `slices.Clone` or `s[:n:n]`.
3. When storing a slice/string derived from a bigger buffer long-term, **clone** it.
4. Use `slices.Delete*` (tail cleared) rather than hand-rolled deletion for pointer element types.
5. Pre-size slices and maps when `n` is known; cap `n` from untrusted input.
6. Never rely on map iteration order; sort keys for anything observable.
7. Construct maps with `make`/literals; nested maps need per-level init; guard map fields in structs behind constructors.
8. Mutate map-held structs via copy-and-store, or store pointers (with ownership clear).
9. Every shared map has an owner: mutex, shard, single goroutine, or copy-on-write. Run tests with `-race`.
10. Long-lived maps with churn: rebuild/rotate; or bound with an eviction policy.
11. Avoid floats and `any` as keys; prefer comparable structs/arrays.
12. Run `go vet` (copylocks, loop var captures) and `staticcheck`; keep `go.mod`'s `go` directive ≥ 1.22 for loop-var semantics.

## C5. References
1. Go blog — *Go Slices: usage and internals* (Andrew Gerrand).
2. Go blog — *Arrays, slices (and strings): The mechanics of 'append'* (Rob Pike).
3. Go specification — "Slice expressions", "Appending to and copying slices", "Map types", "For statements with range clause".
4. Go blog — *Go maps in action*; Go 1.24 release notes (Swiss-table maps); Go 1.22 release notes (loop variable change).
5. Package docs: `slices`, `maps`, `sync`, `sync/atomic`.

*(URLs were not fetched while writing; titles are from memory — verify exact wording and links.)*

## Appendix — honesty notes
* All captured output above came from `go test -race -v` (and a non-race run for the allocation numbers' sizes) in the companion module on Go 1.24.7. Benchmarks are single runs on a 2-vCPU VM.
* Statements about runtime internals (Swiss tables, size classes, shrinking behavior) describe Go 1.24.x as observed/understood; they can change between releases — the tests are your regression canary.
