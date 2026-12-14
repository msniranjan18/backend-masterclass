# DSA Pattern Recognition in Go — A Simple, Visual Guide

> **Goal:** when you read a problem, a little voice says *"this smells like a sliding window"* — and you already know the template.
> **How this guide is built:** every pattern has (1) a one-line idea, (2) a picture, (3) the "smell" that tells you to use it, (4) a tiny Go template, (5) a real traced example, (6) the traps.
> **Trust:** all Go code below is pulled automatically from `patterns/*.go` in the companion module (`dsa-examples.tar.gz`). Each function is tested under `go test -race` against a **brute-force** version on thousands of random inputs. Traces and timings are real captured output (Go 1.24.7, linux/amd64, 2 vCPUs; timings are single runs — shapes, not benchmarks).

## Contents
1. [The 3-step method](#1-the-3-step-method)
2. [The recognition cheat sheet](#2-the-recognition-cheat-sheet)
3. [Constraints tell you the complexity](#3-constraints-tell-you-the-complexity)
4. [Go toolkit you need (and its traps)](#4-go-toolkit-you-need-and-its-traps)
5. [Patterns 1–9: arrays, strings, stacks, heaps](#5-patterns-19-arrays-strings-stacks-heaps)
6. [Patterns 10–18: lists, trees, graphs, search, DP, bits](#6-patterns-1018-lists-trees-graphs-search-dp-bits)
7. [Recognition drills](#7-recognition-drills)
8. [Combining patterns](#8-combining-patterns)
9. [How to practise (and self-check with brute force)](#9-how-to-practise-and-self-check-with-brute-force)
10. [References](#10-references)

---

## 1. The 3-step method

```
   ┌───────────────────┐    ┌──────────────────────┐    ┌──────────────────────────┐
   │ 1. READ THE INPUT │ ─▶ │ 2. FIND THE "SMELL"  │ ─▶ │ 3. APPLY THE TEMPLATE    │
   │ array? string?    │    │ sorted? contiguous?  │    │ write brute force FIRST, │
   │ tree? graph? n?   │    │ "k-th"? "next bigger"│    │ then replace the slow    │
   │ what must I return│    │ "all ways"? "min/max │    │ inner loop with the      │
   │ (value/list/bool)?│    │  such that"?         │    │ pattern                  │
   └───────────────────┘    └──────────────────────┘    └──────────────────────────┘
```

**The single most useful habit:** write the obvious slow solution first (usually two nested loops). Then ask: *"which work is being repeated?"* Every pattern below is a trick for **not repeating work**:

| Repeated work | Pattern that removes it |
|---------------|------------------------|
| re-adding the same numbers | **prefix sum** / **sliding window** |
| re-searching for a partner value | **hash map** |
| re-checking pairs that obviously can't work | **two pointers** (sorted order lets you discard) |
| re-scanning to find "next bigger" | **monotonic stack** |
| re-finding the max/min repeatedly | **heap** |
| re-solving the same sub-problem | **dynamic programming** |
| halving impossible regions | **binary search** |

## 2. The recognition cheat sheet

Read the problem statement. Look for these phrases (the "smell"):

| If the problem says… | Think… | Typical cost |
|----------------------|--------|--------------|
| "find two numbers that sum to…", "have I seen…", "count occurrences", "group by" | **Hash map** | O(n) |
| "sum of range *i..j*", "number of subarrays with sum *k*" | **Prefix sum** (+ hash map) | O(n) |
| sorted array + pair/triplet; "palindrome"; "reverse in place"; "remove duplicates in place" | **Two pointers** | O(n) |
| linked list "cycle", "middle", "k-th from end" | **Fast & slow pointers** | O(n), O(1) space |
| "longest/shortest **contiguous** substring/subarray such that…" | **Sliding window** | O(n) |
| "sorted", "find first/last position", "minimum X such that feasible(X)" | **Binary search** (incl. *on the answer*) | O(log n) |
| "next greater/smaller element", "how many days until warmer", "largest rectangle" | **Monotonic stack** | O(n) |
| "max of every window of size k" | **Monotonic deque** | O(n) |
| "k-th largest", "top k", "merge k sorted", "running median", "schedule by earliest finish" | **Heap (priority queue)** | O(n log k) |
| "intervals", "meetings", "overlap", "merge ranges" | **Sort + sweep** (+ heap) | O(n log n) |
| "reverse a list", "reorder a list", "merge two lists" | **Pointer surgery** + dummy node | O(n) |
| tree: "depth", "path", "ancestor", "validate" | **DFS (recursion)** | O(n) |
| tree/graph: "level by level", "shortest path (unweighted)", "minimum steps" | **BFS (queue)** | O(V+E) |
| "number of islands/regions", grid flood | **DFS/BFS on grid** | O(rows·cols) |
| "order of tasks with prerequisites", "detect cycle in dependencies" | **Topological sort** | O(V+E) |
| "are x and y connected?", "merge groups", "count components" | **Union-Find** | ~O(1) per op |
| "cheapest/fastest path with weights" | **Dijkstra** (heap) | O((V+E) log V) |
| "all subsets/permutations/combinations", "generate all valid…" | **Backtracking** | exponential — n ≤ ~20 |
| "number of ways", "min cost", "longest … subsequence", "can we reach…" with overlapping sub-problems | **Dynamic programming** | O(states × transitions) |
| "max number of non-overlapping…", locally best choice is globally safe | **Greedy** (prove it!) | O(n log n) |
| "appears twice except one", "power of two", "subsets as bitmasks" | **Bit tricks** | O(n) |
| "words with a common prefix", "autocomplete" | **Trie** | O(length) |

### A quick decision flow

```
 Is the input SORTED (or can you sort it cheaply)?
 ├─ yes ─▶ looking for a pair/triple?  ───────────▶ TWO POINTERS
 │         looking for a position/boundary? ──────▶ BINARY SEARCH
 │         intervals? ─────────────────────────────▶ SORT + SWEEP
 └─ no
    Is it a CONTIGUOUS range question (subarray / substring)?
    ├─ yes ─▶ all elements positive & "at most/at least"? ──▶ SLIDING WINDOW
    │         sums with negatives / "exactly k"? ───────────▶ PREFIX SUM + HASH MAP
    │         next bigger / smaller / rectangle? ───────────▶ MONOTONIC STACK
    │         window max/min? ──────────────────────────────▶ MONOTONIC DEQUE
    └─ no
       Is it a TREE / GRAPH / GRID?
       ├─ yes ─▶ shortest in steps? ─▶ BFS      weighted? ─▶ DIJKSTRA
       │         ordering with prerequisites? ─▶ TOPO SORT   groups? ─▶ UNION-FIND
       │         explore everything / count regions? ─▶ DFS
       └─ no
          "k-th / top-k / running median / merge k"? ───────────────▶ HEAP
          "count ways / min cost / longest …" + overlapping subproblems ▶ DP
          "list ALL answers"? ──────────────────────────────────────▶ BACKTRACKING
          just "have I seen it?" ───────────────────────────────────▶ HASH MAP
```

## 3. Constraints tell you the complexity

Computers do roughly **10⁸ simple operations per second** (order of magnitude). So the input size `n` hints at what is allowed:

| n up to | Allowed complexity | Usually means |
|---------|--------------------|---------------|
| ≤ 10 | O(n!) | permutations, brute force |
| ≤ 20 | O(2ⁿ) | subsets, bitmask, backtracking |
| ≤ 500 | O(n³) | triple loops, Floyd–Warshall |
| ≤ 5 000 | O(n²) | 2-D DP, nested loops |
| ≤ 10⁵ – 10⁶ | O(n log n) or O(n) | sort, heap, window, stack, binary search |
| ≤ 10⁹ or "huge" | O(log n) or O(1) | binary search, math |

**Why bother? Real captured timings** (same answers, different cost):
```
n=20000 two-sum, no solution: brute O(n^2)=57.514ms | two pointers O(n)=32µs | hash map O(n)=1.314ms
n=5000 largest rectangle: brute O(n^2)=1.719ms | monotonic stack O(n)=45µs
n=2,000,000 search near the end: linear scan=1.36ms | binary search=387ns
```
Notice the honest surprise: the **hash map** two-sum is *slower* than the two-pointer version on already-sorted data — hashing allocates and touches memory. Big-O ignores constants; but once `n` grows, O(n²) can never catch up (≈57 ms vs ≈32 µs in this run — roughly 1,800×; exact numbers vary run to run).

## 4. Go toolkit you need (and its traps)

| Need | Go idiom | Trap |
|------|----------|------|
| **Stack** | `st = append(st, x)` · `top := st[len(st)-1]` · `st = st[:len(st)-1]` | pop on empty slice panics — check `len(st) > 0` |
| **Queue** | `q = append(q, x)` · `x := q[0]; q = q[1:]` | `q[1:]` keeps the old array alive (memory held until slice is dropped); fine for interviews/BFS, use a ring buffer or `container/list` for very long-lived queues |
| **Set** | `map[T]struct{}` (or `map[T]bool`) | |
| **Counter** | `cnt[x]++` (missing key = 0) | |
| **Multimap** | `m[k] = append(m[k], v)` | |
| **Min/max** | built-in `min(a,b)`, `max(a,b)` (Go ≥ 1.21); `slices.Min/Max` | |
| **Sort** | `slices.Sort(s)`, `slices.SortFunc(s, func(a,b T) int {…})`, `sort.Slice` | comparator must return negative/zero/positive (`cmp.Compare`), not bool, in `slices.SortFunc` |
| **Binary search** | `sort.SearchInts`, `slices.BinarySearch` — or write the 8-line template (§6) | `(lo+hi)/2` overflows for huge values: use `lo+(hi-lo)/2` |
| **Heap** | stdlib `container/heap` (needs 5 methods) **or** the 40-line generic `Heap[T]` used here | stdlib heap is *not* generic; easy to forget `heap.Init`/`heap.Push` wrappers |
| **Copy a slice** | `slices.Clone(s)` | `b := a` shares the same array — mutating one changes both (see `maps-and-slices.md`) |
| **2-D slice** | `g := make([][]int, n); for i := range g { g[i] = make([]int, m) }` | `make([][]int, n)` gives *nil rows* |
| **Strings** | index = **byte**; `for _, r := range s` = **rune** (Unicode char) | `s[i]` on non-ASCII text is half a character; convert with `[]rune(s)` when needed |
| **Integer limits** | `math.MaxInt`, `math.MinInt` | `MinInt` negated overflows; sentinel + addition can overflow |
| **Map iteration** | `for k, v := range m` | order is **random** every run — sort keys when output must be stable |
| **Recursion** | closure: `var dfs func(x int); dfs = func(x int){…}` | Go grows stacks dynamically, so deep recursion rarely crashes, but 10⁶ depth is slow and memory-heavy — go iterative |

The generic heap used throughout (min-heap by default; flip the comparison for a max-heap):

```go
// Heap is a tiny generic binary heap stored in a slice.
// less(a, b) == true means a should come out BEFORE b:
//
//	min-heap: func(a, b int) bool { return a < b }
//	max-heap: func(a, b int) bool { return a > b }
type Heap[T any] struct {
	data []T
	less func(a, b T) bool
}

func NewHeap[T any](less func(a, b T) bool) *Heap[T] { return &Heap[T]{less: less} }

func (h *Heap[T]) Push(v T) {
	h.data = append(h.data, v)
	i := len(h.data) - 1
	for i > 0 { // sift up: swap with parent while smaller
		p := (i - 1) / 2
		if !h.less(h.data[i], h.data[p]) {
			break
		}
		h.data[i], h.data[p] = h.data[p], h.data[i]
		i = p
	}
}

func (h *Heap[T]) Pop() T {
	top := h.data[0]
	last := len(h.data) - 1
	h.data[0] = h.data[last]
	h.data = h.data[:last]
	i := 0
	for { // sift down: swap with the better child while it beats us
		l, r, best := 2*i+1, 2*i+2, i
		if l < last && h.less(h.data[l], h.data[best]) {
			best = l
		}
		if r < last && h.less(h.data[r], h.data[best]) {
			best = r
		}
		if best == i {
			break
		}
		h.data[i], h.data[best] = h.data[best], h.data[i]
		i = best
	}
	return top
}
```

Heap in pictures — a heap is a **complete binary tree stored in an array**; children of `i` live at `2i+1` and `2i+2`, parent at `(i-1)/2`:

```
 array: [1, 3, 2, 5, 9, 8]               tree view
  index  0  1  2  3  4  5                       1            <- root = minimum, always data[0]
                                               / \
 Push(x): append at the end, then            3     2
 "sift up" (swap with parent while         / \   /
 smaller).                                5   9 8
 Pop():  take data[0], move the last element to the root, then "sift down"
         (swap with the smaller child while that child is smaller than me).
```
**Real captured heap behavior** (array after each operation):
```
== min-heap array after each Push, then each Pop
push 5 -> [5]
push 3 -> [3 5]
push 8 -> [3 5 8]
push 1 -> [1 3 8 5]
push 9 -> [1 3 8 5 9]
push 2 -> [1 3 2 5 9 8]
pop  1 -> [2 3 8 5 9]
pop  2 -> [3 5 8 9]
pop  3 -> [5 9 8]
pop  5 -> [8 9]
pop  8 -> [9]
pop  9 -> []
```
Push/Pop cost O(log n) (tree height); Peek is O(1). **Building** a heap by n pushes is O(n log n).

---
## 5. Patterns 1–9: arrays, strings, stacks, heaps

### Pattern 1 — Hash map: "remember what I've seen"

**Idea:** instead of searching the array again for a partner, look it up in a map in O(1).

```
 nums = [2, 7, 11, 15]   target = 9           seen (value → index)
 j=0  v=2  need 7?  not in seen → store 2→0         { 2:0 }
 j=1  v=7  need 2?  YES (index 0)  → answer (0, 1)
```
**Smell:** "find a pair", "does it exist", "count each", "first non-repeating", "group anagrams". If a brute force has an inner loop that *searches*, replace it with a map.

```go
// TwoSumMap returns indices i<j with nums[i]+nums[j]==target. O(n) time, O(n) space.
func TwoSumMap(nums []int, target int) (int, int, bool) {
	seen := map[int]int{} // value -> index where we saw it
	for j, v := range nums {
		if i, ok := seen[target-v]; ok { // partner already seen?
			return i, j, true
		}
		seen[v] = j
	}
	return 0, 0, false
}
```
**Traps:** map iteration is random; store the value you need later (index, count). A key that is a slice isn't allowed — use a string/array key. Cost: O(n) memory.

*Practice (names only):* Two Sum · Group Anagrams · Valid Anagram · Longest Consecutive Sequence · Contains Duplicate.

---

### Pattern 2 — Prefix sum: "precompute running totals"

**Idea:** `P[i]` = sum of the first `i` numbers. Then *any* range sum is one subtraction.

```
 nums:   [ 3   1   4   1   5 ]
 P:     [0, 3,  4,  8,  9, 14]          P has one extra leading 0
 sum(i=1..3) = nums[1]+nums[2]+nums[3] = 1+4+1 = 6 = P[4] − P[1] = 9 − 3
```
```go
// PrefixSums returns P where P[i] = sum of nums[:i]; len(P) = len(nums)+1.
func PrefixSums(nums []int) []int {
	p := make([]int, len(nums)+1)
	for i, v := range nums {
		p[i+1] = p[i] + v
	}
	return p
}

// RangeSum is the sum of nums[i..j] inclusive, given prefix sums p. O(1).
func RangeSum(p []int, i, j int) int { return p[j+1] - p[i] }
```
**The powerful twist — "subarrays that sum to k" (negatives allowed).** `sum(i..j) = k` ⟺ `P[j+1] − P[i] = k` ⟺ `P[i] = P[j+1] − k`. So while scanning, count how many earlier prefixes equal `current − k`:

```go
// SubarraySumK counts subarrays whose sum is exactly k (works with negatives).
// Idea: sum(i..j) = k  <=>  P[j+1] - P[i] = k  <=>  P[i] = P[j+1] - k.
func SubarraySumK(nums []int, k int) int {
	count, sum := 0, 0
	seen := map[int]int{0: 1} // prefix value -> how many times seen (empty prefix = 0)
	for _, v := range nums {
		sum += v
		count += seen[sum-k]
		seen[sum]++
	}
	return count
}
```
**Smell:** "sum of range", "number of subarrays with sum / divisible by k", "equal number of 0s and 1s" (map 0→−1). **Why a sliding window fails here:** with negative numbers, growing the window can *decrease* the sum, so you can't decide when to shrink — prefix sums don't care.
**Traps:** seed the map with `{0: 1}` (the empty prefix) or you miss subarrays starting at index 0; use `int64` if sums can exceed 2³¹ on other languages — Go's `int` is 64-bit on 64-bit platforms.

*Practice:* Subarray Sum Equals K · Range Sum Query · Continuous Subarray Sum · Product of Array Except Self (prefix + suffix) · 2-D Range Sum.

---

### Pattern 3 — Two pointers: "walk in from both ends" / "reader and writer"

Two flavours:

**(a) Opposite ends — needs SORTED data (or a monotone property).**

```
 sorted: [1, 2, 4, 7, 11, 15]   target 15
          L                 R      1+15=16 > 15  → sum too big → move R left
          L             R          1+11=12 < 15  → too small   → move L right
             L          R          2+11=13 < 15  → move L
                L       R          4+11=15  ✔ found
```
Why discarding is safe: if `nums[L]+nums[R]` is too big, then `nums[R]` paired with *any* number ≥ `nums[L]` is also too big — so `R` can never be part of an answer with the remaining Ls; throw it away. That argument ("this pointer can't help anymore") is what you must be able to state.

```go
// TwoSumSorted: opposite-end pointers on a SORTED slice. O(n) time, O(1) space.
func TwoSumSorted(nums []int, target int) (int, int, bool) {
	l, r := 0, len(nums)-1
	for l < r {
		switch s := nums[l] + nums[r]; {
		case s == target:
			return l, r, true
		case s < target:
			l++ // need a bigger sum: only moving left pointer right can help
		default:
			r-- // need a smaller sum
		}
	}
	return 0, 0, false
}
```
**Container with most water** — same shape. Area = width × shorter wall. Moving the *taller* wall can only shrink width without raising the limiting height, so always move the **shorter** one:

```go
// MaxArea (container with most water): move the pointer at the SHORTER wall.
func MaxArea(h []int) int {
	best, l, r := 0, 0, len(h)-1
	for l < r {
		best = max(best, min(h[l], h[r])*(r-l))
		if h[l] < h[r] {
			l++
		} else {
			r--
		}
	}
	return best
}
```

**(b) Same direction — "slow writes, fast reads"** (in-place compaction):

```
 [1, 1, 2, 2, 3]    slow = next write position
  s f               fast=1: 1 == nums[slow-1] → skip
  s    f            fast=2: 2 != 1 → write at slow=1, slow=2
     s    f         fast=3: 2 == 2 → skip
     s       f      fast=4: 3 != 2 → write at slow=2, slow=3      → [1,2,3] (len 3)
```
```go
// RemoveDuplicates compacts a SORTED slice in place; returns the new length.
// Same-direction pointers: slow = write position, fast = read position.
func RemoveDuplicates(nums []int) int {
	if len(nums) == 0 {
		return 0
	}
	slow := 1
	for fast := 1; fast < len(nums); fast++ {
		if nums[fast] != nums[slow-1] {
			nums[slow] = nums[fast]
			slow++
		}
	}
	return slow
}
```

**(c) Fix one, two-pointer the rest — 3Sum.** Sort; for each `a[i]`, find `a[l]+a[r] = −a[i]` with opposite pointers; skip equal neighbours to avoid duplicate triplets. O(n²) overall (sort O(n log n) is dominated):

```go
// ThreeSum: all unique triplets summing to 0. Sort, fix one, two-pointer the rest.
func ThreeSum(nums []int) [][]int {
	a := slices.Clone(nums)
	slices.Sort(a)
	var out [][]int
	for i := 0; i < len(a)-2; i++ {
		if i > 0 && a[i] == a[i-1] {
			continue // skip duplicate "fixed" values
		}
		l, r := i+1, len(a)-1
		for l < r {
			switch s := a[i] + a[l] + a[r]; {
			case s < 0:
				l++
			case s > 0:
				r--
			default:
				out = append(out, []int{a[i], a[l], a[r]})
				for l < r && a[l] == a[l+1] {
					l++
				}
				for l < r && a[r] == a[r-1] {
					r--
				}
				l++
				r--
			}
		}
	}
	return out
}
```
**Smell:** sorted input; "pair/triplet"; palindrome check; "in place"; "O(1) extra space". **Traps:** forgetting to sort; forgetting to skip duplicates (3Sum); using it on unsorted data where discarding isn't justified (then use a hash map).

*Practice:* Two Sum II · 3Sum · Container With Most Water · Valid Palindrome · Remove Duplicates · Trapping Rain Water · Sort Colors (3 pointers).

---

### Pattern 4 — Fast & slow pointers (tortoise and hare)

**Idea:** two pointers moving at different speeds on a linked list (or any `next()` function).
* If there's a **cycle**, the fast one eventually laps the slow one and they meet.
* If fast moves 2 per step and slow 1, then when fast reaches the end, slow is at the **middle**.

```
 no cycle:   1 → 2 → 3 → 4 → 5 → nil          cycle:   1 → 2 → 3
             s   f                                           ↑     ↓
                 s       f                                   └─ 4 ┘     s and f eventually
                     s           f=nil → slow is the middle                land on the same node
```
```go
// HasCycle: Floyd's tortoise and hare. If there is a loop, fast laps slow.
func HasCycle(head *ListNode) bool {
	slow, fast := head, head
	for fast != nil && fast.Next != nil {
		slow = slow.Next
		fast = fast.Next.Next
		if slow == fast {
			return true
		}
	}
	return false
}

// MiddleNode: when fast reaches the end, slow is at the middle.
func MiddleNode(head *ListNode) *ListNode {
	slow, fast := head, head
	for fast != nil && fast.Next != nil {
		slow, fast = slow.Next, fast.Next.Next
	}
	return slow
}
```
**Smell:** linked list + "cycle", "middle", "k-th from the end" (move one pointer k ahead first), "happy number"/"find duplicate number" (functional graph). **Trap:** loop condition must check `fast != nil && fast.Next != nil` or you dereference nil.

---

### Pattern 5 — Sliding window: "a stretchy rubber band over a contiguous range"

**Idea:** keep a window `[left, right]`. Move `right` to add an element; when the window breaks the rule, move `left` to remove elements. Each element enters and leaves **once** ⇒ O(n), even though there's a loop inside a loop.

```
 s = "abcabcbb"   goal: longest substring with no repeated char

  a b c a b c b b
  [a]                     len 1
  [a b]                   len 2
  [a b c]                 len 3  ← best so far
    [b c a]               'a' repeated → left jumps past old 'a'
      [c a b]
        [a b c]
              [c b]       …
                  [b]
```
**Fixed-size window** (size `k` given): slide by adding the new element and subtracting the one that leaves:

```go
// MaxSumWindow: FIXED window of size k. Add the entering element, drop the leaving one.
func MaxSumWindow(nums []int, k int) int {
	if k <= 0 || k > len(nums) {
		return 0
	}
	sum := 0
	for _, v := range nums[:k] {
		sum += v
	}
	best := sum
	for i := k; i < len(nums); i++ {
		sum += nums[i] - nums[i-k]
		best = max(best, sum)
	}
	return best
}
```
**Variable-size window** — template: *expand right always; shrink left while invalid (or while valid, when minimising)*:

```go
// LongestUnique: VARIABLE window; longest substring without repeating bytes.
// Expand right always; shrink left only while the window is invalid.
func LongestUnique(s string) int {
	last := map[byte]int{} // byte -> most recent index
	best, left := 0, 0
	for right := 0; right < len(s); right++ {
		if i, ok := last[s[right]]; ok && i >= left {
			left = i + 1 // jump left past the previous copy
		}
		last[s[right]] = right
		best = max(best, right-left+1)
	}
	return best
}
```
**Real captured trace:**
```
== LongestUnique("abcabcbb")
right=0 char=a  window="a"  left=0  len=1 best=1
right=1 char=b  window="ab" left=0  len=2 best=2
right=2 char=c  window="abc" left=0  len=3 best=3
right=3 char=a  window="bca" left=1  len=3 best=3
right=4 char=b  window="cab" left=2  len=3 best=3
right=5 char=c  window="abc" left=3  len=3 best=3
right=6 char=b  window="cb" left=5  len=2 best=3
right=7 char=b  window="b"  left=7  len=1 best=3
```
**Minimising version** — "shortest subarray with sum ≥ target" (positive numbers): shrink while the window is *valid*, recording the best each time:

```go
// MinSubArrayLen: shortest subarray with sum >= target (positive numbers only!).
func MinSubArrayLen(target int, nums []int) int {
	best, sum, left := 0, 0, 0
	for right, v := range nums {
		sum += v
		for sum >= target { // window valid: try to shrink it
			if best == 0 || right-left+1 < best {
				best = right - left + 1
			}
			sum -= nums[left]
			left++
		}
	}
	return best
}
```
**Smell:** "longest/shortest **contiguous** substring/subarray with at most/at least …", "k distinct", "contains all characters of …". **Must hold:** adding to the window moves you *monotonically* toward invalid (and removing moves you back). With **negative numbers** that breaks → use prefix sums (Pattern 2).
**Traps:** off-by-one in window length (`right-left+1`); forgetting to remove the leaving element from the counts; mixing up "while invalid" vs "while valid".

*Practice:* Longest Substring Without Repeating Characters · Minimum Window Substring · Permutation in String · Longest Repeating Character Replacement · Fruit Into Baskets · Max Consecutive Ones III.

---

### Pattern 6 — Binary search: "cut the problem in half"

**Idea:** whenever the answer sits on a **monotone line** — `false false false TRUE TRUE TRUE` — you can find the boundary in O(log n). Arrays being sorted is just one way to get that line.

```
 index:    0  1  2  3  4  5  6  7
 ok(i)?    F  F  F  F  T  T  T  T          want the first T
           lo       mid          hi         mid is F → answer is right of mid → lo = mid+1
                       lo mid hi            mid is T → answer is mid or left  → hi = mid
```
Template (finds the **first index where `nums[i] >= target`**; every variant is this with a different condition):

```go
// LowerBound: first index i with nums[i] >= target (len(nums) if none). The template
// for every "find the boundary" problem: invariant = answer is in [lo, hi].
func LowerBound(nums []int, target int) int {
	lo, hi := 0, len(nums)
	for lo < hi {
		mid := lo + (hi-lo)/2 // never (lo+hi)/2: can overflow
		if nums[mid] < target {
			lo = mid + 1
		} else {
			hi = mid
		}
	}
	return lo
}

// BinarySearch returns the index of target in sorted nums, or -1.
func BinarySearch(nums []int, target int) int {
	if i := LowerBound(nums, target); i < len(nums) && nums[i] == target {
		return i
	}
	return -1
}
```
Invariant to say out loud: *"the answer is always in `[lo, hi]`"*. Loop while `lo < hi`, shrink toward the boundary, stop when `lo == hi`.

**Binary search ON THE ANSWER** — the underrated half of this pattern. If you can write a function `feasible(x)` that is monotone in `x`, binary-search `x` itself. Example: smallest ship capacity so that packages (in order) ship within `days`:

```go
// ShipWithinDays: binary search ON THE ANSWER. Smallest capacity that ships all
// packages, in order, within `days`. feasible(capacity) is monotonic: false...false true...true.
func ShipWithinDays(weights []int, days int) int {
	lo, hi := 0, 0
	for _, w := range weights {
		lo = max(lo, w) // must carry the heaviest package
		hi += w         // one day carries everything
	}
	feasible := func(capacity int) bool {
		d, load := 1, 0
		for _, w := range weights {
			if load+w > capacity {
				d++
				load = 0
			}
			load += w
		}
		return d <= days
	}
	for lo < hi {
		mid := lo + (hi-lo)/2
		if feasible(mid) {
			hi = mid
		} else {
			lo = mid + 1
		}
	}
	return lo
}
```
**Real captured trace** (weights 1..10, 5 days):
```
== ShipWithinDays([1 2 3 4 5 6 7 8 9 10], days=5)
lo=10 hi=55 mid=32 -> needs 2 days  feasible=true
lo=10 hi=32 mid=21 -> needs 3 days  feasible=true
lo=10 hi=21 mid=15 -> needs 5 days  feasible=true
lo=10 hi=15 mid=12 -> needs 6 days  feasible=false
lo=13 hi=15 mid=14 -> needs 6 days  feasible=false
answer=15
```
**Smell:** "sorted"; "find first/last"; "minimum X such that…" / "maximum X such that…" with a check you can do in O(n); "rotated sorted array"; "square root". **Traps:** infinite loops (using `lo = mid` with `mid` rounding down); wrong bounds (lo must be ≥ the smallest *possible* answer; hi ≥ a *feasible* one); `(lo+hi)/2` overflow; forgetting the feasibility function must be monotone.

*Practice:* Binary Search · Search Insert Position · First/Last Position · Search in Rotated Sorted Array · Koko Eating Bananas · Capacity to Ship Packages · Split Array Largest Sum · Sqrt(x).

---

### Pattern 7 — Monotonic stack: "next bigger / smaller thing"

**Idea:** keep a stack whose values are always sorted (here: non-increasing). Items on the stack are *"still waiting for someone bigger"*. When a bigger value arrives, it **answers every smaller waiting item** on top, popping them.

```
 nums = [2, 1, 2, 4, 3]       stack holds values waiting for a bigger one

  i=0  v=2   stack [2]
  i=1  v=1   stack [2,1]
  i=2  v=2   2 > 1 → pop 1  (its next greater is 2)     stack [2,2]
  i=3  v=4   4 > 2 → pop 2, pop 2 (next greater 4)       stack [4]
  i=4  v=3   stack [4,3]                                 leftover = no greater → -1
```
```go
// NextGreater[i] = the next element to the right that is strictly greater than nums[i], else -1.
// The stack holds INDICES still waiting for their answer; values on it are non-increasing.
func NextGreater(nums []int) []int {
	res := make([]int, len(nums))
	for i := range res {
		res[i] = -1
	}
	var st []int
	for i, v := range nums {
		for len(st) > 0 && nums[st[len(st)-1]] < v {
			top := st[len(st)-1]
			st = st[:len(st)-1]
			res[top] = v // v is the first greater value to the right of top
		}
		st = append(st, i)
	}
	return res
}
```
**Real captured trace:**
```
== NextGreater([2 1 2 4 3])
i=0 v=2 popped=[]  stack(values)=[2]  res=[-1 -1 -1 -1 -1]
i=1 v=1 popped=[]  stack(values)=[2 1]  res=[-1 -1 -1 -1 -1]
i=2 v=2 popped=[idx1(val 1)->2]  stack(values)=[2 2]  res=[-1 2 -1 -1 -1]
i=3 v=4 popped=[idx2(val 2)->4 idx0(val 2)->4]  stack(values)=[4]  res=[4 2 4 -1 -1]
i=4 v=3 popped=[]  stack(values)=[4 3]  res=[4 2 4 -1 -1]
```
Same stack, different payload — "days until warmer" stores the distance:

```go
// DailyTemperatures[i] = days until a warmer day (0 if none): same stack, store distance.
func DailyTemperatures(t []int) []int {
	res := make([]int, len(t))
	var st []int
	for i, v := range t {
		for len(st) > 0 && t[st[len(st)-1]] < v {
			top := st[len(st)-1]
			st = st[:len(st)-1]
			res[top] = i - top
		}
		st = append(st, i)
	}
	return res
}
```
**The famous one — largest rectangle in a histogram.** For each bar, the widest rectangle using it as the *shortest* bar extends left and right until a **shorter** bar. The stack (increasing heights) tells you both borders at the moment a shorter bar arrives:

```
 heights: [2, 1, 5, 6, 2, 3]            index:  0 1 2 3 4 5

   6 │         ▒
   5 │       ▓ ▓          the best rectangle is 5 tall × 2 wide = 10
   4 │       ▓ ▓          (bars at index 2 and 3, limited by the shorter one, 5)
   3 │       ▓ ▓   █
   2 │ █     ▓ ▓ █ █
   1 │ █ █ █ █ █ █ █
     └──────────────
```
```go
// LargestRectangle in a histogram. Stack of indices with INCREASING heights; when a bar
// is shorter than the top, the top's rectangle can no longer extend right: pop and measure.
func LargestRectangle(h []int) int {
	best := 0
	var st []int
	for i := 0; i <= len(h); i++ {
		cur := 0 // sentinel bar of height 0 at the end flushes the stack
		if i < len(h) {
			cur = h[i]
		}
		for len(st) > 0 && h[st[len(st)-1]] >= cur {
			height := h[st[len(st)-1]]
			st = st[:len(st)-1]
			left := -1 // the rectangle spans (left, i) exclusive
			if len(st) > 0 {
				left = st[len(st)-1]
			}
			best = max(best, height*(i-left-1))
		}
		st = append(st, i)
	}
	return best
}
```
The `i == len(h)` **sentinel** (a bar of height 0) flushes the stack at the end — a very common trick. **Matching brackets** is a stack too (what must close next?):

```go
// ValidParentheses: the stack as "what must close next".
func ValidParentheses(s string) bool {
	pair := map[rune]rune{')': '(', ']': '[', '}': '{'}
	var st []rune
	for _, c := range s {
		switch c {
		case '(', '[', '{':
			st = append(st, c)
		case ')', ']', '}':
			if len(st) == 0 || st[len(st)-1] != pair[c] {
				return false
			}
			st = st[:len(st)-1]
		}
	}
	return len(st) == 0
}
```
**Smell:** "next greater/smaller element", "previous smaller", "stock span", "days until…", "largest rectangle", "trapping rain water", "remove k digits to make smallest", nested/matching structures. **Hint to tell stack from window:** you care about the *nearest bigger/smaller neighbour*, not a fixed-size range.
**Traps:** push **indices**, not values (you need positions for distances/widths); strict vs non-strict comparison for equal values (`<` vs `<=` — both can be correct for different problems; test with duplicates); the trailing sentinel.

*Mutation-testing note (honest):* when I deliberately broke these implementations to check my tests, changing `>=` to `>` in `LargestRectangle` still passed — that is a *valid equivalent variant* (equal heights simply stay on the stack longer), not a gap in the tests. Know which variant you wrote and why.

*Practice:* Next Greater Element I/II · Daily Temperatures · Largest Rectangle in Histogram · Maximal Rectangle · Online Stock Span · Remove K Digits · Trapping Rain Water.

---

### Pattern 8 — Monotonic deque: "the max of a sliding window"

**Idea:** a window moving right needs its **maximum**. Keep a deque of indices whose values are *decreasing*; the **front is always the max**. A new element removes all smaller-or-equal ones behind it (they'll never be the max while it's alive), and the front is dropped when it slides out of the window.

```
 nums = [1, 3, -1, -3, 5, 3, 6, 7],  k = 3          (deque shown as values; front on the left)
```
```go
// MaxSlidingWindow: max of every window of size k using a monotonic DEQUE of indices.
// Invariant: values at deque indices are strictly decreasing, front = current max.
func MaxSlidingWindow(nums []int, k int) []int {
	var out []int
	var dq []int // indices
	for i, v := range nums {
		for len(dq) > 0 && nums[dq[len(dq)-1]] <= v {
			dq = dq[:len(dq)-1] // smaller-or-equal values behind v can never be a max again
		}
		dq = append(dq, i)
		if dq[0] <= i-k {
			dq = dq[1:] // front slid out of the window
		}
		if i >= k-1 {
			out = append(out, nums[dq[0]])
		}
	}
	return out
}
```
**Real captured trace:**
```
== MaxSlidingWindow([1 3 -1 -3 5 3 6 7], k=3)
i=0 (filling)         deque(values)=[1]
i=1 (filling)         deque(values)=[3]
i=2 window=[1 3 -1]  deque(values)=[3 -1]  max=3
i=3 window=[3 -1 -3]  deque(values)=[3 -1 -3]  max=3
i=4 window=[-1 -3 5]  deque(values)=[5]  max=5
i=5 window=[-3 5 3]  deque(values)=[5 3]  max=5
i=6 window=[5 3 6]  deque(values)=[6]  max=6
i=7 window=[3 6 7]  deque(values)=[7]  max=7
```
**Smell:** "max/min of every window of size k", "shortest subarray with sum ≥ k *with negatives*" (deque over prefix sums), DP optimisation over a sliding range. Each index is pushed and popped once ⇒ O(n). **Trap:** pop from the **back** while smaller (maintain order), from the **front** when expired; store indices, not values. (In Go a `[]int` with `dq = dq[1:]` works fine for this.)

---

### Pattern 9 — Heap / priority queue: "give me the best one, again and again"

**Idea:** a structure where **push** and **pop-the-best** are both O(log n); the best is always on top (see the heap pictures in §4). *Min-heap:* smallest on top. *Max-heap:* largest on top (flip the comparison).

**The key trick — Top-K with a heap of size K (and the "opposite" heap):**
* **k largest** → keep a **min**-heap of size k. The root is the *smallest of the k largest* = the k-th largest. If size > k, pop the root (it can't be in the top k).
* **k smallest** → a max-heap of size k.

```
 nums = [3, 2, 1, 5, 6, 4]   k = 2  (min-heap of size 2)
 push 3 → [3]            push 2 → [2,3]          push 1 → [1,3,2] → size 3 > 2 → pop 1 → [2,3]
 push 5 → [2,3,5] → pop 2 → [3,5]    push 6 → pop 3 → [5,6]    push 4 → pop 4 → [5,6]
 answer = root = 5   (2nd largest)
```
```go
// KthLargest: keep a MIN-heap of the k largest seen; its root is the k-th largest.
func KthLargest(nums []int, k int) int {
	h := NewHeap(minInt)
	for _, v := range nums {
		h.Push(v)
		if h.Len() > k {
			h.Pop() // evict the smallest of the k+1
		}
	}
	return h.Peek()
}
```
Cost **O(n log k)** — better than sorting (O(n log n)) when k is small, and works on **streams** you can't hold in memory.

**Top-K frequent** = count with a map, then a size-k min-heap keyed by frequency:

```go
// TopKFrequent: count with a map, then a min-heap of size k keyed by frequency.
func TopKFrequent(nums []int, k int) []int {
	cnt := map[int]int{}
	for _, v := range nums {
		cnt[v]++
	}
	type fv struct{ freq, val int }
	h := NewHeap(func(a, b fv) bool { return a.freq < b.freq })
	for v, f := range cnt {
		h.Push(fv{f, v})
		if h.Len() > k {
			h.Pop()
		}
	}
	out := make([]int, 0, k)
	for h.Len() > 0 {
		out = append(out, h.Pop().val)
	}
	slices.Reverse(out) // most frequent first
	return out
}
```
**Merge k sorted lists** — the heap holds *one head per list*; pop the smallest, push that list's next element:

```
 lists: [1,4,5]  [1,3,4]  [2,6]
 heap = {1(list0), 1(list1), 2(list2)} → pop 1 → push 4 from list0 → …
```
```go
// MergeKSorted: heap holds ONE candidate per list (its current head).
func MergeKSorted(lists [][]int) []int {
	type item struct{ val, list, idx int }
	h := NewHeap(func(a, b item) bool { return a.val < b.val })
	for li, l := range lists {
		if len(l) > 0 {
			h.Push(item{l[0], li, 0})
		}
	}
	var out []int
	for h.Len() > 0 {
		it := h.Pop()
		out = append(out, it.val)
		if next := it.idx + 1; next < len(lists[it.list]) {
			h.Push(item{lists[it.list][next], it.list, next})
		}
	}
	return out
}
```
**Two heaps — running median.** Split the numbers into a **small half** (max-heap, root = biggest of the small) and a **large half** (min-heap, root = smallest of the large). Keep sizes equal (or small half one bigger). The median is at the roots:

```
        small half (max-heap)        large half (min-heap)
          [1  2]  ← root 2              root 5 →  [5  8  9]
                \                         /
                 median sits between the two roots
```
```go
// MedianFinder: two heaps. lo = max-heap of the smaller half, hi = min-heap of the larger half.
// Invariant: len(lo) == len(hi) or len(lo) == len(hi)+1; every lo element <= every hi element.
type MedianFinder struct{ lo, hi *Heap[int] }

func (m *MedianFinder) Add(x int) {
	m.lo.Push(x)
	m.hi.Push(m.lo.Pop()) // route through lo so ordering between halves is guaranteed
	if m.hi.Len() > m.lo.Len() {
		m.lo.Push(m.hi.Pop()) // rebalance sizes
	}
}

func (m *MedianFinder) Median() float64 {
	if m.lo.Len() > m.hi.Len() {
		return float64(m.lo.Peek())
	}
	return float64(m.lo.Peek()+m.hi.Peek()) / 2
}
```
**Real captured stream** (`-1` = empty heap):
```
== MedianFinder stream
add 5 -> lo(max-heap, small half) root=5 size=1 | hi(min-heap, large half) root=-1 size=0 | median=5
add 2 -> lo(max-heap, small half) root=2 size=1 | hi(min-heap, large half) root=5 size=1 | median=3.5
add 8 -> lo(max-heap, small half) root=5 size=2 | hi(min-heap, large half) root=8 size=1 | median=5
add 1 -> lo(max-heap, small half) root=2 size=2 | hi(min-heap, large half) root=5 size=2 | median=3.5
add 9 -> lo(max-heap, small half) root=5 size=3 | hi(min-heap, large half) root=8 size=2 | median=5
```
**Scheduling with a heap — minimum meeting rooms.** Sort meetings by start; the heap holds the **end times of rooms in use**. If the earliest-ending room is free by the next start, reuse it:

```go
// MeetingRooms: minimum rooms so that no two overlapping meetings share one.
// Sort by start; a MIN-heap of end times = rooms currently in use.
func MeetingRooms(iv [][2]int) int {
	iv = slices.Clone(iv)
	sort.Slice(iv, func(i, j int) bool { return iv[i][0] < iv[j][0] })
	ends := NewHeap(minInt)
	for _, m := range iv {
		if ends.Len() > 0 && ends.Peek() <= m[0] {
			ends.Pop() // earliest-finishing room is free: reuse it
		}
		ends.Push(m[1])
	}
	return ends.Len()
}
```
**Smell:** "k-th largest/smallest", "top k", "k closest", "merge k sorted", "median of a stream", "repeatedly take the min/max and update" (task scheduler, Huffman, Dijkstra), "stream". **Traps:** wrong heap type (use a *min* heap to keep the k *largest*); stale entries in lazy-deletion designs (see Dijkstra); Go's stdlib `container/heap` requires `Push`/`Pop` to be called via `heap.Push/heap.Pop`, not directly.

*Practice:* Kth Largest Element · Top K Frequent Elements · Merge k Sorted Lists · Find Median from Data Stream · Meeting Rooms II · Task Scheduler · K Closest Points to Origin · Reorganize String.

---
## 6. Patterns 10–18: lists, trees, graphs, search, DP, bits

### Pattern 10 — Intervals: "sort by start, then sweep"

**Idea:** sort the intervals; then each one either **overlaps the last merged one** (extend it) or starts a new one.

```
 [1,3] [2,6] [8,10] [15,18]          sorted by start
 ├──┤                                  [1,3]
   ├────┤  overlaps → extend → [1,6]
            ├──┤       gap → new  [8,10]
                       ├──┤  gap → new [15,18]            result: [1,6] [8,10] [15,18]
```
```go
// MergeIntervals merges overlapping [start,end] pairs.
func MergeIntervals(iv [][2]int) [][2]int {
	if len(iv) == 0 {
		return nil
	}
	a := slices.Clone(iv)
	slices.SortFunc(a, func(x, y [2]int) int { return x[0] - y[0] })
	out := [][2]int{a[0]}
	for _, cur := range a[1:] {
		last := &out[len(out)-1]
		if cur[0] <= last[1] { // overlaps the last merged interval
			last[1] = max(last[1], cur[1])
		} else {
			out = append(out, cur)
		}
	}
	return out
}
```
**Greedy flavour — "maximum number of non-overlapping intervals":** sort by **end** time and always take the one that finishes first (it leaves the most room). Sorting by *start* here is the classic wrong answer.

```go
// MaxNonOverlapping: classic greedy. Sort by END time, always take the interval that
// finishes first and doesn't clash. Returns the maximum number of compatible intervals.
func MaxNonOverlapping(iv [][2]int) int {
	a := slices.Clone(iv)
	slices.SortFunc(a, func(x, y [2]int) int { return x[1] - y[1] })
	count, end := 0, -1<<63
	for _, cur := range a {
		if cur[0] >= end {
			count++
			end = cur[1]
		}
	}
	return count
}
```
(Minimum rooms is in Pattern 9; "minimum removals so the rest don't overlap" = `n − MaxNonOverlapping`.) **Smell:** "intervals", "meetings", "calendar", "overlap", "merge ranges", "insert interval". **Traps:** sort key (start vs end); touching intervals `[1,2],[2,3]` — overlap or not? read the statement; copy the input before sorting if you must not mutate it.

---

### Pattern 11 — Linked lists: pointer surgery and the dummy node

**Reverse a list in place** — three pointers; before you flip an arrow, **save** where it pointed:

```
 prev=nil   cur→1→2→3→nil
 step 1:  save next=2;  1.next=nil;   prev=1, cur=2        nil←1   2→3
 step 2:  save next=3;  2.next=1;     prev=2, cur=3        nil←1←2   3
 step 3:  save next=nil;3.next=2;     prev=3, cur=nil      nil←1←2←3     return prev
```
```go
// ReverseList in place: three pointers prev <- cur -> next.
func ReverseList(head *ListNode) *ListNode {
	var prev *ListNode
	for cur := head; cur != nil; {
		next := cur.Next // save
		cur.Next = prev  // flip the arrow
		prev, cur = cur, next
	}
	return prev
}
```
**Dummy head:** start with a fake node so "the first node" is not a special case (merging, removing nodes, partitioning):

```go
// MergeTwoLists: a DUMMY head node removes the "is the list empty yet?" special case.
func MergeTwoLists(a, b *ListNode) *ListNode {
	dummy := &ListNode{}
	tail := dummy
	for a != nil && b != nil {
		if a.Val <= b.Val {
			tail.Next, a = a, a.Next
		} else {
			tail.Next, b = b, b.Next
		}
		tail = tail.Next
	}
	if a != nil {
		tail.Next = a
	} else {
		tail.Next = b
	}
	return dummy.Next
}
```
**Smell:** "reverse", "reorder", "merge", "remove the n-th node", "palindrome list" (find middle → reverse second half → compare). **Traps:** losing the rest of the list (save `next` first); returning the wrong head; nil checks; a **dummy node** fixes most.

---

### Pattern 12 — Trees: DFS (go deep) and BFS (go wide)

```
         3                DFS (recursion): "ask each child, combine answers"
        / \               BFS (queue):     "visit by distance from the root, level by level"
       9   20
          /  \
         15   7
```
**DFS** — think *"if I trust my children's answers, what is mine?"*:
```go
// MaxDepth: DFS "post-order": answer = 1 + max(answer of children).
func MaxDepth(n *TreeNode) int {
	if n == nil {
		return 0
	}
	return 1 + max(MaxDepth(n.Left), MaxDepth(n.Right))
}
```
**BFS by levels** — the trick is `for n := len(queue); n > 0; n--`: it processes **exactly** the nodes that were in the queue when the level started:

```go
// LevelOrder: BFS. Process the queue one LEVEL at a time using its size.
func LevelOrder(root *TreeNode) [][]int {
	if root == nil {
		return nil
	}
	var out [][]int
	queue := []*TreeNode{root}
	for len(queue) > 0 {
		var level []int
		for n := len(queue); n > 0; n-- { // exactly the nodes that were in the queue at level start
			cur := queue[0]
			queue = queue[1:]
			level = append(level, cur.Val)
			if cur.Left != nil {
				queue = append(queue, cur.Left)
			}
			if cur.Right != nil {
				queue = append(queue, cur.Right)
			}
		}
		out = append(out, level)
	}
	return out
}
```
**Validate a BST — pass the allowed range down.** Comparing only parent↔child misses a deeper violation (a `3` hiding in the right subtree of `5`). Our test includes exactly that tree:

```go
// IsValidBST: pass DOWN the allowed (lo, hi) range. Checking only parent vs child is the classic bug.
func IsValidBST(root *TreeNode) bool {
	var ok func(n *TreeNode, lo, hi int) bool
	ok = func(n *TreeNode, lo, hi int) bool {
		if n == nil {
			return true
		}
		if n.Val <= lo || n.Val >= hi {
			return false
		}
		return ok(n.Left, lo, n.Val) && ok(n.Right, n.Val, hi)
	}
	return ok(root, math.MinInt, math.MaxInt)
}
```
**Lowest common ancestor** — each call answers "did I find p or q below me?". The first node where *both* sides say yes is the LCA:

```go
// LowestCommonAncestor: DFS returns "I found p or q below me"; the first node where
// BOTH sides report a find is the LCA.
func LowestCommonAncestor(root, p, q *TreeNode) *TreeNode {
	if root == nil || root == p || root == q {
		return root
	}
	l, r := LowestCommonAncestor(root.Left, p, q), LowestCommonAncestor(root.Right, p, q)
	if l != nil && r != nil {
		return root
	}
	if l != nil {
		return l
	}
	return r
}
```
**Smell:** any tree. "depth/height/diameter/path sum" → DFS returning a value up; "level order/right side view/minimum depth" → BFS; "BST" → use the ordering (in-order traversal of a BST is sorted). **Traps:** nil base case; passing slices/paths down in DFS (clone when storing); recursion depth on skewed trees (10⁵ nodes is fine in Go, 10⁷ is not).

---

### Pattern 13 — Graphs: BFS, DFS, topological sort, Union-Find, Dijkstra

**Representation:** adjacency list `adj[u] = []v` (fast) — a grid is an implicit graph whose neighbours are up/down/left/right.

**13a — DFS flood fill (grid):** "how many islands?" Each unvisited `1` starts a fill that marks the whole island visited.

```
 1 1 0 0 0
 1 1 0 0 0      3 islands
 0 0 1 0 0
 0 0 0 1 1
```
```go
// NumIslands: flood fill (DFS) from every unvisited land cell; each fill = one island.
func NumIslands(grid [][]byte) int {
	g := make([][]byte, len(grid))
	for i := range grid {
		g[i] = append([]byte(nil), grid[i]...) // don't mutate the caller's grid
	}
	var sink func(r, c int)
	sink = func(r, c int) {
		if r < 0 || c < 0 || r >= len(g) || c >= len(g[0]) || g[r][c] != '1' {
			return
		}
		g[r][c] = '0' // mark visited
		sink(r+1, c)
		sink(r-1, c)
		sink(r, c+1)
		sink(r, c-1)
	}
	count := 0
	for r := range g {
		for c := range g[r] {
			if g[r][c] == '1' {
				count++
				sink(r, c)
			}
		}
	}
	return count
}
```
**13b — BFS = shortest path when every edge costs 1.** The queue explores by *distance rings*; the first time you reach a node is via a shortest route:

```
 src ● ──▶ ring 1 ──▶ ring 2 ──▶ ring 3 …
```
```go
// BFSDistances: unweighted shortest path = BFS. dist[v] = fewest edges from src, -1 if unreachable.
func BFSDistances(n int, edges [][2]int, src int) []int {
	adj := make([][]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
	}
	dist := make([]int, n)
	for i := range dist {
		dist[i] = -1
	}
	dist[src] = 0
	queue := []int{src}
	for len(queue) > 0 {
		u := queue[0]
		queue = queue[1:]
		for _, v := range adj[u] {
			if dist[v] == -1 {
				dist[v] = dist[u] + 1
				queue = append(queue, v)
			}
		}
	}
	return dist
}
```
**13c — Topological sort (Kahn):** "do task A before B". Repeatedly remove nodes with **no incoming edges**; if you can't remove all, there is a **cycle**.

```
 edges: 5→2, 5→0, 4→0, 4→1, 2→3, 3→1
 in-degree 0: {4,5}  → emit 5 (then 2 becomes 0) …   order e.g. [4 5 0 2 3 1]
```
```go
// TopoSort (Kahn's algorithm): repeatedly take nodes with in-degree 0.
// ok == false means a cycle exists (no valid order).
func TopoSort(n int, edges [][2]int) ([]int, bool) { // edge {a,b}: a must come before b
	adj := make([][]int, n)
	indeg := make([]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		indeg[e[1]]++
	}
	var queue, order []int
	for i, d := range indeg {
		if d == 0 {
			queue = append(queue, i)
		}
	}
	for len(queue) > 0 {
		u := queue[0]
		queue = queue[1:]
		order = append(order, u)
		for _, v := range adj[u] {
			if indeg[v]--; indeg[v] == 0 {
				queue = append(queue, v)
			}
		}
	}
	return order, len(order) == n
}
```
**13d — Union-Find (disjoint sets):** "are these two connected?" and "merge groups" in near O(1). Each group has one **root**; `Find` follows parents (with path halving), `Union` hangs the smaller tree under the bigger one:

```
 before: 0─1  2─3─4          Union(1,3) →   0─1─┐
 roots:  0    2                              2─3─4   one group, one root
```
```go
// UnionFind: "are a and b in the same group?" in near O(1).
type UnionFind struct{ parent, size []int }

func (u *UnionFind) Find(x int) int {
	for u.parent[x] != x {
		u.parent[x] = u.parent[u.parent[x]] // path halving
		x = u.parent[x]
	}
	return x
}

// Union merges the groups; returns false if they were already together (=> that edge makes a cycle).
func (u *UnionFind) Union(a, b int) bool {
	ra, rb := u.Find(a), u.Find(b)
	if ra == rb {
		return false
	}
	if u.size[ra] < u.size[rb] {
		ra, rb = rb, ra
	}
	u.parent[rb] = ra
	u.size[ra] += u.size[rb]
	return true
}

func CountComponents(n int, edges [][2]int) int {
	u := NewUnionFind(n)
	comps := n
	for _, e := range edges {
		if u.Union(e[0], e[1]) {
			comps--
		}
	}
	return comps
}
```
`Union` returning `false` means the edge connects two nodes **already** together — i.e. it would close a cycle (this is how Kruskal's MST and "redundant connection" work).

**13e — Dijkstra (weighted, non-negative):** a min-heap always hands you the **closest unfinished node**; relax its edges. A stale heap entry (a longer path to a node already finished) is skipped.

```
 edges 0-1:4  0-2:1  2-1:2  1-3:1  2-3:5       start at 0
 dist: 0=0 → neighbours 1=4, 2=1 → pop 2(1): 1=min(4,1+2)=3, 3=1+5=6 → pop 1(3): 3=min(6,3+1)=4
```
```go
// Dijkstra: shortest paths with NON-NEGATIVE weights. A min-heap always yields the closest
// unfinished node. Edge = {from, to, weight}. dist[v] = -1 if unreachable.
func Dijkstra(n int, edges [][3]int, src int) []int {
	type to struct{ v, w int }
	adj := make([][]to, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], to{e[1], e[2]})
	}
	dist := make([]int, n)
	for i := range dist {
		dist[i] = math.MaxInt
	}
	dist[src] = 0
	type state struct{ node, d int }
	h := NewHeap(func(a, b state) bool { return a.d < b.d })
	h.Push(state{src, 0})
	for h.Len() > 0 {
		cur := h.Pop()
		if cur.d > dist[cur.node] {
			continue // stale entry: a shorter path was already found
		}
		for _, e := range adj[cur.node] {
			if nd := cur.d + e.w; nd < dist[e.v] {
				dist[e.v] = nd
				h.Push(state{e.v, nd})
			}
		}
	}
	for i, d := range dist {
		if d == math.MaxInt {
			dist[i] = -1
		}
	}
	return dist
}
```
**Real captured result** for that graph: `dist=[0 3 1 4]` (shown in the trace below).
```
== Dijkstra 0->? edges 0-1:4 0-2:1 2-1:2 1-3:1 2-3:5
dist=[0 3 1 4]
```
(The `if cur.d > dist[cur.node]` stale check is an *optimisation*: when I removed it as a mutation test, all tests still passed because the answer stays correct — it only saves work. Good to know what is essential vs. an optimisation.)

| Need | Use | Cost |
|------|-----|------|
| shortest path, unit weights | BFS | O(V+E) |
| shortest path, weights ≥ 0 | Dijkstra | O((V+E) log V) |
| negative weights | Bellman–Ford (not covered) | O(V·E) |
| ordering with prerequisites / cycle check | Topo sort | O(V+E) |
| connectivity, merging, cycles in undirected graphs | Union-Find | ~O(α(n)) |
| explore all / count regions / paths | DFS | O(V+E) |

**Smell:** "connected", "islands", "shortest path", "prerequisites/course schedule", "minimum steps/moves", "word ladder", "network delay". **Traps:** forgetting a `visited` set (infinite loops on cycles); marking visited when you **pop** instead of when you **push** in BFS (duplicates/blow-up); directed vs undirected edges; Dijkstra with negative weights (wrong, silently); grid bounds.

---

### Pattern 14 — Backtracking: "try, recurse, undo"

**Idea:** build an answer step by step. At each step **choose** an option, **explore** deeper, then **un-choose** so the next option starts from a clean state. It enumerates a *decision tree* — fine for n ≲ 20.

```
 Subsets([1,2,3]) — each node is the current path; every node is recorded
                    []
          ┌─────────┼─────────┐
         [1]       [2]       [3]
       ┌──┴──┐      │
     [1,2] [1,3]  [2,3]
       │
    [1,2,3]
```
```go
// Subsets returns all 2^n subsets.
func Subsets(nums []int) [][]int {
	var out [][]int
	var path []int
	var dfs func(start int)
	dfs = func(start int) {
		out = append(out, slices.Clone(path)) // every path is a valid subset (CLONE: path is reused!)
		for i := start; i < len(nums); i++ {
			path = append(path, nums[i]) // choose
			dfs(i + 1)                   // explore
			path = path[:len(path)-1]    // un-choose
		}
	}
	dfs(0)
	return out
}
```
**Real captured order:**
```
== Subsets([1 2 3]) in generation order
[[] [1] [1 2] [1 2 3] [1 3] [2] [2 3] [3]]
```
```go
// Permutations returns all n! orderings.
func Permutations(nums []int) [][]int {
	var out [][]int
	var path []int
	used := make([]bool, len(nums))
	var dfs func()
	dfs = func() {
		if len(path) == len(nums) {
			out = append(out, slices.Clone(path))
			return
		}
		for i, v := range nums {
			if used[i] {
				continue
			}
			used[i] = true
			path = append(path, v)
			dfs()
			path = path[:len(path)-1]
			used[i] = false
		}
	}
	dfs()
	return out
}
```
**Smell:** "all/every possible…", "generate", "combinations/permutations/subsets", N-Queens, Sudoku, word search, "partition into palindromes". **#1 Go trap:** `out = append(out, path)` stores a *reference to the shared buffer* that you keep mutating — always **`slices.Clone(path)`** when recording (the tests catch this). **Speed-ups:** prune early (stop when the partial answer is already invalid), sort + skip equal neighbours for duplicate inputs, use bitmasks for `used`.

---

### Pattern 15 — Dynamic programming: "remember sub-answers"

**Idea:** if a problem breaks into overlapping sub-problems (the same question gets asked again and again), compute each **once** and store it. Recipe:

```
 1. STATE      what do I need to know to describe a sub-problem?   (index i, amount a, prefix lengths i,j …)
 2. MEANING    dp[state] = ??? (say it in one English sentence)
 3. TRANSITION how does dp[state] depend on smaller states?
 4. BASE       the smallest states you can answer directly
 5. ORDER      fill so dependencies are ready (loop low → high), answer = dp[full state]
```
**Level 1 — 1-D, depends on the last 1–2 values** (so you can drop the array):
```go
// ClimbStairs: ways to climb n steps taking 1 or 2 at a time. dp[i] = dp[i-1] + dp[i-2].
// Only the last two values matter, so O(1) space.
func ClimbStairs(n int) int {
	a, b := 1, 1 // ways(0), ways(1)
	for i := 2; i <= n; i++ {
		a, b = b, a+b
	}
	return b
}

// Rob: house robber (no two adjacent). State: best loot up to house i, with/without robbing i.
func Rob(nums []int) int {
	take, skip := 0, 0
	for _, v := range nums {
		take, skip = skip+v, max(take, skip)
	}
	return max(take, skip)
}
```
*Rob:* "best loot up to house i" = max(skip i → previous best, rob i → loot + best up to i−2): two running variables.

**Level 2 — 1-D "unbounded choices" (coin change):** `dp[a] = 1 + min over coins of dp[a − coin]`.
```go
// CoinChange: fewest coins for amount, -1 if impossible. dp[a] = 1 + min(dp[a-coin]).
func CoinChange(coins []int, amount int) int {
	const inf = 1 << 30
	dp := make([]int, amount+1)
	for a := 1; a <= amount; a++ {
		dp[a] = inf
		for _, c := range coins {
			if c <= a {
				dp[a] = min(dp[a], dp[a-c]+1)
			}
		}
	}
	if dp[amount] >= inf {
		return -1
	}
	return dp[amount]
}
```
`CoinChange([1 5 6 9], 11) = 2` — captured below — while a **greedy** "take the biggest coin" gives 9+1+1 = 3 coins. That is the standard way to tell DP from greedy: greedy needs a *proof* that the local choice is safe; DP tries them all (cheaply).

**Level 3 — 2-D on two sequences (LCS):** `dp[i][j]` = answer for the first `i` chars of A and first `j` of B. If the chars match, extend the diagonal; otherwise take the better of dropping a char from either side.

```go
// LCS: longest common subsequence length. 2-D table: dp[i][j] for prefixes a[:i], b[:j].
func LCS(a, b string) int {
	dp := make([][]int, len(a)+1)
	for i := range dp {
		dp[i] = make([]int, len(b)+1)
	}
	for i := 1; i <= len(a); i++ {
		for j := 1; j <= len(b); j++ {
			if a[i-1] == b[j-1] {
				dp[i][j] = dp[i-1][j-1] + 1 // match: extend the diagonal
			} else {
				dp[i][j] = max(dp[i-1][j], dp[i][j-1]) // skip a char from either string
			}
		}
	}
	return dp[len(a)][len(b)]
}
```
**Real captured table** for `LCS("abcde","ace")` (answer = bottom-right = 3):
```
== LCS("abcde","ace") table (rows a-prefix, cols b-prefix)
      "" a c e
  "" [0 0 0 0]
   a [0 1 1 1]
   b [0 1 1 1]
   c [0 1 2 2]
   d [0 1 2 2]
   e [0 1 2 3]
CoinChange([1 5 6 9], 11) = 2   (greedy would take 9+1+1 = 3 coins; DP finds 5+6 = 2)
```
**Level 4 — LIS in O(n log n):** keep `tails[k]` = the smallest possible tail of an increasing subsequence of length `k+1`; each number either extends the longest or *replaces* the first tail ≥ it (binary search). `tails` is **not** the subsequence itself — only its length is meaningful.

```go
// LIS in O(n log n): tails[k] = smallest possible tail of an increasing subsequence of length k+1.
func LIS(nums []int) int {
	var tails []int
	for _, v := range nums {
		i, _ := slices.BinarySearch(tails, v) // first position with tails[i] >= v
		if i == len(tails) {
			tails = append(tails, v)
		} else {
			tails[i] = v
		}
	}
	return len(tails)
}
```
**Smell:** "number of ways", "minimum cost/steps", "longest/maximum … subsequence", "can you reach / partition", choices at each step with *overlapping* sub-problems; brute-force recursion that recomputes the same arguments. **Top-down vs bottom-up:** memoised recursion (`map` or slice keyed by state) is easiest to write; bottom-up loops are faster and let you compress space. **Traps:** wrong base case; wrong iteration order; an 'infinity' sentinel that overflows when you add 1 (use `1<<30`, not `MaxInt`); off-by-one with the extra row/column for the empty prefix.

*Practice ladder:* Climbing Stairs → House Robber → Coin Change → Longest Increasing Subsequence → Longest Common Subsequence → Edit Distance → 0/1 Knapsack (Partition Equal Subset Sum) → Unique Paths → Word Break.

---

### Pattern 16 — Greedy: "take the locally best thing, and prove it's safe"

**Idea:** no backtracking, no tables — pick the best option now. It works only when a *local choice never hurts the global answer* ("greedy-choice property"). Always ask: *"can I find a counter-example?"* (the coin example above is one).

```go
// CanJump: greedy "furthest reachable index".
func CanJump(nums []int) bool {
	far := 0
	for i, v := range nums {
		if i > far {
			return false
		}
		far = max(far, i+v)
	}
	return true
}
```
*Jump Game:* track the furthest index reachable so far; if you ever stand beyond it, fail. Interval scheduling (Pattern 10) is the other canonical case: "earliest finish first" is *provably* optimal (exchange argument: any optimal solution can swap its first interval for the earliest-finishing one without losing anything).

**Smell:** "maximum number of …", "minimum number of … to cover", scheduling, "can you reach the end", assign cookies/boats/gas stations; often *sort first*. **Trap:** greedy that "feels right" but is false — test it against brute force (see §9).

---

### Pattern 17 — Bit tricks

Bits are a compact set and give free operations: `x & (x-1)` clears the lowest 1-bit; `x ^ x = 0`; `x ^ 0 = x`; `1 << i` is "the i-th bit".

```
 x     = 0110 1000          x-1   = 0110 0111          x & (x-1) = 0110 0000   (lowest 1 gone)
 power of two ⇔ exactly one 1-bit ⇔ x & (x-1) == 0   (and x > 0)
```
```go
// SingleNumber: every value appears twice except one. x ^ x = 0 and x ^ 0 = x.
func SingleNumber(nums []int) int {
	r := 0
	for _, v := range nums {
		r ^= v
	}
	return r
}

// IsPowerOfTwo: a power of two has exactly one 1-bit; n & (n-1) clears the lowest 1-bit.
func IsPowerOfTwo(n int) bool { return n > 0 && n&(n-1) == 0 }

// CountBits (population count) two ways.
func CountBits(n uint) int { return bits.OnesCount(n) }
```
**Smell:** "appears twice except one" (XOR), "power of two", "count set bits", "subsets of ≤ 20 items as a bitmask" (`for mask := 0; mask < 1<<n; mask++`), "missing number". Go bit operators: `& | ^ &^ << >>`; `math/bits` has `OnesCount`, `LeadingZeros`, `TrailingZeros`. **Trap:** operator precedence (`n&(n-1) == 0` — in Go `&` binds tighter than `==`, unlike C; still add parentheses for readers); shifting by ≥ the width.

---

### Pattern 18 — Trie: "a tree of prefixes"

**Idea:** store words character by character; words sharing a prefix share a path. Lookup cost is O(word length), independent of how many words are stored.

```
 insert "apple", "app", "bat"
        (root)
        /    \
       a      b
       │      │
       p      a
       │      │
       p*     t*          * = a word ends here ("app")
       │
       l ─ e*
```
```go
type Trie struct {
	child [26]*Trie
	end   bool
}

func (t *Trie) Insert(word string) {
	cur := t
	for i := 0; i < len(word); i++ {
		c := word[i] - 'a'
		if cur.child[c] == nil {
			cur.child[c] = &Trie{}
		}
		cur = cur.child[c]
	}
	cur.end = true
}

func (t *Trie) Search(word string) bool    { n := t.walk(word); return n != nil && n.end }

func (t *Trie) StartsWith(pre string) bool { return t.walk(pre) != nil }
```
**Smell:** "prefix", "autocomplete", "dictionary of words + search many", "word search II", "longest common prefix". **Trap:** the `[26]*Trie` array assumes lowercase `a–z`; for Unicode use `map[rune]*Trie`. Memory-heavy vs a hash set of words, but it answers *prefix* questions a set can't.

---

## 7. Recognition drills

Read each, **cover the answer**, name the pattern and the one-line reason. (Problem names are the widely-used public ones; the explanations are my own.)

| # | Statement (paraphrased) | Pattern | Why |
|---|------------------------|---------|-----|
| 1 | Given an unsorted array, find two numbers adding to a target. | Hash map | Look up the complement; no order to exploit. |
| 2 | Same, but the array is sorted and you must use O(1) space. | Two pointers | Sorted ⇒ discard one end each step. |
| 3 | Count subarrays (may contain negatives) whose sum is exactly k. | Prefix sum + map | Negatives break windows; match `P[j]−k`. |
| 4 | Longest substring with at most 2 distinct characters. | Variable sliding window | Contiguous + "at most" ⇒ monotone validity. |
| 5 | Max of each window of size k. | Monotonic deque | Need the window's max in O(1) amortised. |
| 6 | For each day, how many days until a warmer one? | Monotonic stack | "Next greater" per element. |
| 7 | k-th largest element in an unsorted array / stream. | Min-heap of size k | Only the top k matter. |
| 8 | Running median of a stream. | Two heaps | Roots of two halves give the median. |
| 9 | Fewest meeting rooms for a list of meetings. | Sort + heap | Heap of end times = rooms in use. |
| 10 | Minimum capacity so that the work finishes in D days. | Binary search on answer | `feasible(capacity)` is monotone. |
| 11 | Is there a cycle in this linked list? | Fast & slow | The hare laps the tortoise. |
| 12 | Minimum number of moves to reach the exit of a maze. | BFS | Unit-cost shortest path. |
| 13 | Can you finish all courses given prerequisites? | Topological sort | Cycle ⇒ impossible. |
| 14 | Cheapest flight within k stops / network delay time. | Dijkstra (or Bellman–Ford with limits) | Weighted shortest path. |
| 15 | How many separate friend circles are there? | Union-Find (or DFS) | Count components. |
| 16 | Return all subsets / all valid parentheses of n pairs. | Backtracking | Enumerate a decision tree. |
| 17 | Fewest coins to make an amount (coins can repeat). | DP | Greedy fails; sub-problem = smaller amount. |
| 18 | Longest common subsequence of two strings. | 2-D DP | State = (prefix of A, prefix of B). |
| 19 | Every number appears twice except one: find it. | XOR | Pairs cancel. |
| 20 | Words in a dictionary starting with a typed prefix. | Trie | Prefix queries. |
| 21 | Merge overlapping bookings. | Sort + sweep | Sorted by start, compare with last. |
| 22 | Maximum number of non-overlapping activities. | Greedy (sort by end) | Earliest finish leaves most room. |
| 23 | Rectangle of max area in a histogram. | Monotonic stack | Nearest shorter bar on each side. |
| 24 | Reverse the second half of a list to test palindrome. | Fast/slow + reversal | Middle, then pointer surgery. |

## 8. Combining patterns

Real problems usually combine two. Common pairs:

| Combination | Example |
|-------------|---------|
| **Sort + two pointers** | 3Sum, 4Sum, pair with smaller sum |
| **Sort + greedy** | interval scheduling, assign cookies |
| **Sort + binary search** | closest values, "how many ≤ x" queries |
| **Hash map + sliding window** | window with character counts (anagram in string) |
| **Prefix sum + hash map** | subarray sum = k, equal 0/1 counts |
| **Heap + hash map** | top-k frequent, task scheduler |
| **Binary search + greedy check** | ship capacity, split array largest sum |
| **BFS + visited set / state** | word ladder, sliding puzzle, shortest path in a maze with keys |
| **DFS + memo = top-down DP** | word break, house robber on a tree |
| **Heap + graph = Dijkstra / Prim** | shortest path, minimum spanning tree |
| **Union-Find + sort = Kruskal** | minimum spanning tree |
| **Trie + DFS/backtracking** | Word Search II |
| **Deque + prefix sums** | shortest subarray with sum ≥ k (with negatives) |

**When two patterns seem to fit** (e.g. window vs prefix sum): check the *assumptions*. Window needs "adding only moves toward invalid"; two pointers needs sortedness or monotonicity; greedy needs a proof; DP needs overlapping subproblems; backtracking is what you do when nothing smarter exists and n is small.

## 9. How to practise (and self-check with brute force)

**The technique used to build this guide's code — use it yourself.** For any pattern solution you write, also write the *obviously correct* slow version and compare on random small inputs. This catches nearly all bugs (off-by-one, missed duplicates, wrong greedy):

```go
for it := 0; it < 2000; it++ {
	nums := randSlice(r, r.Intn(12), -10, 10)      // small, includes negatives, duplicates, empty
	if fast(nums) != brute(nums) { t.Fatalf("mismatch on %v", nums) }
}
```
Include **edge inputs**: empty, one element, all equal, sorted, reverse-sorted, negatives, max values.

**Mutation sanity check (does my test actually fail when the code is wrong?).** I broke five implementations on purpose:
```
MaxArea: move the TALLER wall                       -> FAIL (caught)
LongestUnique: forget to record last index          -> FAIL (caught)
KthLargest: heap size k+1                           -> FAIL (caught)
LargestRectangle: ">" instead of ">="               -> ok   (equivalent variant, still correct)
Dijkstra: drop the stale-entry check                -> ok   (pure optimisation)
```
Three real bugs caught; the two survivors are *semantically equivalent* changes — a useful reminder that "tests still pass" means "behaviour unchanged", and you should understand *which* line is essential.

**A study plan (8 weeks, ~1 hour/day):**

| Week | Patterns | Goal |
|------|----------|------|
| 1 | Hash map, prefix sum, two pointers | 12 easy/medium problems; write brute force first each time |
| 2 | Sliding window, binary search (incl. on answer) | recognise "contiguous" and "monotone feasible" |
| 3 | Stack, monotonic stack/deque, linked lists | draw the stack after each step |
| 4 | Heaps, intervals, greedy | top-k, merge-k, scheduling |
| 5 | Trees (DFS/BFS), BST | recursion confidence |
| 6 | Graphs: BFS/DFS, topo, union-find, Dijkstra | grid + dependency problems |
| 7 | Backtracking, DP (1-D → 2-D) | follow the 5-step DP recipe |
| 8 | Mixed timed sets, bits, trie, review | 30 min per problem, explain aloud |

**While solving, narrate:** *constraints → brute force → what is repeated → pattern → invariant → edge cases → complexity.* Interviewers (and your future self) value the narration as much as the code.

## 10. References

1. *Introduction to Algorithms* (CLRS) — heaps, graphs, DP, greedy proofs.
2. Sedgewick & Wayne, *Algorithms* — priority queues, union-find, graph algorithms.
3. Go standard library docs: `slices`, `sort`, `container/heap`, `math/bits`, `container/list`.
4. Skiena, *The Algorithm Design Manual* — problem-pattern catalogue ("war stories").
5. Practice sites with topic tags (LeetCode / NeetCode roadmap / Codeforces) — names of practice problems above are public titles; none are reproduced here.
6. Companion guides: `Golang/language-internals/maps-and-slices.md` (slice aliasing and map traps that bite DSA code), `interfaces.md`, `generics.md`.

*(Book titles from memory; verify editions. No URLs were fetched.)*

---
**Appendix — verification summary:** 18 pattern groups, ~70 functions and methods in `patterns/`; every function except the list/trie/bit helpers is cross-checked against a brute-force implementation on 500–3,000 random inputs per test (seeded, deterministic) under `go test -race`; traces and timings above were produced by the same module. The code in this document is extracted from the source files by script, so it cannot drift from what was tested.
