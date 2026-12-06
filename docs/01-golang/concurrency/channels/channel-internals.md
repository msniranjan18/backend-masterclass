# Go Channels Internals

## Table of Contents

1. **Chapter 1: What a Channel Actually Is (`runtime.hchan` & Memory Layout)**

   * The `hchan` Struct Dissected

   * Heap Allocation & The `noscan` Pointer-Free Optimization

   * Why Channels Are Passed by Value (And Still Mutate Shared State)

2. **Chapter 2: Buffered Channel Mechanics — The Circular Ring Buffer**

   * How `sendx`, `recvx`, `qcount`, and `dataqsiz` Work Together

   * Why `chanrecv` Zeros Out Buffer Slots (`typedmemclr`)

3. **Chapter 3: Blocking & Waking Goroutines (`sudog`, `waitq`, `gopark` & `goready`)**

   * What `sudog` Is (And Why a Goroutine Needs a Wrapper Struct)

   * Step-by-Step Trace of a Blocked Send & Receiver Wakeup

   * Integration with the GMP Scheduler (Why Channels Never Block OS Threads)

4. **Chapter 4: Unbuffered Channels & The Direct Stack-to-Stack Optimization**

   * Bypassing the Heap Buffer (`sendDirect`)

   * The One Place Goroutines Touch Another Goroutine's Stack (And GC Write Barriers)

5. **Chapter 5: `close(ch)` & `select {}` Internals**

   * How `close(ch)` Broadcasts to All Waiting Receivers and Senders

   * `selectgo`: Random Poll Order (Anti-Starvation) vs. Address Lock Order (Anti-Deadlock)

6. **Chapter 6: Modern Go Corrections & Runtime Updates (Go 1.22 – 1.26+)**

   * `time.After` Memory Leak Fixed in Go 1.23+

   * Loop Variable Capture Fixed in Go 1.22+

   * Fast-Path Lockless Checks & `-race` Mode Nuances

   * Channels vs. Lock-Free Ring Buffers in High-Throughput Systems

## Chapter 1: What a Channel Actually Is (`runtime.hchan`)

Under the hood, a Go channel is **not** magic kernel plumbing—it is a standard heap-allocated Go struct (`runtime.hchan`) containing a **circular ring buffer**, **two linked-list wait queues**, and a **mutex lock**:

```
// Simplified representation of src/runtime/chan.go
type hchan struct {
	qcount   uint           // Current number of items in the buffer
	dataqsiz uint           // Total capacity of the circular buffer (N in make(chan T, N))
	buf      unsafe.Pointer // Pointer to contiguous array of N elements on the heap
	elemsize uint16         // Size in bytes of a single element T
	closed   uint32         // 0 = open, 1 = closed
	elemtype *_type         // Runtime type metadata (used for copying & GC pointer bitmaps)
	sendx    uint           // Next write index in circular buffer
	recvx    uint           // Next read index in circular buffer
	recvq    waitq          // Doubly-linked list of blocked receivers (*sudog)
	sendq    waitq          // Doubly-linked list of blocked senders (*sudog)
	lock     mutex          // Runtime futex/spin lock protecting all fields above
}

```
### Simple Analogy: The Bank Teller Window with a Pass-Through Tray
Think of a Go channel (`ch := make(chan Task, 3)`) like a **secure bank teller window** with a **3-slot revolving pass-through tray** (`buf`) and a **single latch lock** (`lock`):
* Only **one person** (goroutine) can touch the tray latch at a time.
* A sender puts a copy of their item into an empty tray slot and latches it.
* A receiver unlatches the tray, takes the item out, and wipes the slot clean.
* If the tray is full, senders wait in a **Sender Waiting Line** (`sendq`). If the tray is empty, receivers wait in a **Receiver Waiting Line** (`recvq`).

### Memory Layout Diagram: What `make(chan Task, 3)` Allocates on the Heap
A channel is **not** magic kernel plumbing—it is just a normal Go struct (`hchan`) allocated on the **Heap**, and `ch` is simply an **8-byte pointer** (`*hchan`) to it:

```
  Goroutine Stack                        Go Heap Memory
+-------------------+          +------------------------------------+
| ch (*hchan: 0xc0..)| -------> | struct hchan                       |
+-------------------+          |  qcount:   2  (items currently in) |
                               |  dataqsiz: 3  (total tray slots)   |
                               |  sendx:    2  (next write index)   |
                               |  recvx:    0  (next read index)    |
                               |  closed:   0  (0=open, 1=closed)   |
                               |  elemsize: 8  (bytes per Task)     |
                               |  lock:     mutex                   |
                               |  buf:      0xc00010a000 -----------+--> [ Slot 0 | Slot 1 | Slot 2 ]
                               |  recvq:    {first, last} ----------+--> (Linked list of *sudog)
                               |  sendq:    {first, last} ----------+--> (Linked list of *sudog)
                               +------------------------------------+
```

* **Why Passing Channels by Value Works:** When you pass `ch` to `go worker(ch)`, Go copies the **8-byte `*hchan` pointer**, so both goroutines point to the exact same `hchan` struct on the heap.
* **GC Allocation Optimization:** If `T` contains **no pointers** (e.g., `make(chan int, 100)`), Go allocates `hchan` and `buf` in **one contiguous heap block** marked `noscan`—so the Garbage Collector never wastes CPU scanning the buffer!

### Key Takeaways from `hchan`:

1. **Channels Are Just Pointers (`*hchan`):** When `make(chan Task, 10)` runs, Go allocates an `hchan` struct on the **Heap** and returns a pointer (`*hchan`). Passing `ch` to another function or goroutine copies only an **8-byte pointer**, so all goroutines share the exact same underlying `hchan`.

2. **Single-Allocation `noscan` Optimization:**

   * If `T` contains **no pointers** (e.g., `make(chan int64, 1000)`), Go allocates `hchan` and its `buf` array in **one single contiguous heap block** marked `noscan`—so the Garbage Collector skips scanning the buffer completely!

   * If `T` contains pointers (e.g., `string`, `*User`, `[]byte`), `hchan` and `buf` are allocated separately so the GC can trace pointers inside `buf`.

## Chapter 2: Buffered Channel Mechanics — The Circular Ring Buffer

When you create `ch := make(chan int, 3)`, `buf` is a 3-element array with two wrap-around cursors (`sendx` and `recvx`):

```
Initial: make(chan int, 3)
buf: [ _ | _ | _ ]   qcount=0, sendx=0, recvx=0

1. ch <- 10:  buf[0] = 10, sendx = 1, qcount = 1
2. ch <- 20:  buf[1] = 20, sendx = 2, qcount = 2
3. ch <- 30:  buf[2] = 30, sendx = 0 (wrapped!), qcount = 3 (FULL)
4. x := <-ch: x = buf[0] (10), buf[0] = 0 (zeroed!), recvx = 1, qcount = 2

```

### Critical Internal Details:

* **Always Copies Data:** Sending `ch <- val` copies `val` into `buf[sendx]` (`typedmemmove`); receiving `x := <-ch` copies from `buf[recvx]` into `x`. Channels adhere strictly to Go's *"share memory by communicating"* rule—no shared mutable memory unless you explicitly send a pointer.

* **Zeroing Out on Receive (`typedmemclr`):** When `chanrecv` reads an element out of `buf[recvx]`, the runtime **immediately zeros out that slot** in `buf`. Why? If `T` holds a pointer (like a 10 MB `[]byte` slice), leaving a stale pointer sitting in an unused ring-buffer slot would prevent the Garbage Collector from freeing that 10 MB until `sendx` wraps all the way around!

### Visual Step-by-Step Ring Buffer (`ch := make(chan string, 3)`)

```
1. Initial: make(chan string, 3)
   buf: [   _   |   _   |   _   ]   qcount=0, sendx=0, recvx=0

2. ch <- "A"  (Locks hchan -> copies "A" to buf[0] -> sendx=1 -> unlocks)
   buf: [  "A"  |   _   |   _   ]   qcount=1, sendx=1, recvx=0

3. ch <- "B", then ch <- "C"  (sendx wraps around 2 -> 0 using modulo!)
   buf: [  "A"  |  "B"  |  "C"  ]   qcount=3, sendx=0, recvx=0  (FULL!)

4. x := <-ch  (Locks hchan -> copies "A" to x -> ZEROS buf[0] -> recvx=1 -> unlocks)
   buf: [  nil  |  "B"  |  "C"  ]   qcount=2, sendx=0, recvx=1
           ^
           +-- Zeroed via typedmemclr() so GC can immediately free "A"'s string backing data!
```

### Simple Example: Observing Buffered Non-Blocking Behavior
```go
package main

import "fmt"

func main() {
	// Allocates hchan on heap with a 2-slot circular ring buffer
	ch := make(chan string, 2)

	// Neither send blocks because qcount < dataqsiz (2)
	ch <- "task-1" // copied into buf[0], sendx becomes 1
	ch <- "task-2" // copied into buf[1], sendx becomes 0 (wrapped!)

	// Receives copy out of buf[recvx] in strict FIFO order
	fmt.Println(<-ch) // "task-1" (recvx becomes 1, buf[0] zeroed)
	fmt.Println(<-ch) // "task-2" (recvx becomes 0, buf[1] zeroed)
}
```

## Chapter 3: Blocking & Waking Goroutines (`sudog`, `gopark` & `goready`)

### 3.1 What Is `sudog`?

A single goroutine (`G`) can wait on *multiple* channels simultaneously inside a `select` block. Therefore, a goroutine cannot simply link itself directly into `hchan.sendq` or `hchan.recvq`. Instead, the runtime wraps the goroutine in a lightweight queue node called **`struct sudog`** (*"sudo-goroutine"*):

* `g *g`: Pointer to the waiting goroutine.

* `elem unsafe.Pointer`: Pointer to the stack/heap memory location holding the value to send (for a sender) or where the received value should be written (for a receiver).

* `next, prev *sudog`: Doubly-linked list pointers inside `waitq`.

* *(Note: `sudog` structs are cached in per-P pools (`sched.sudogcache`) so blocking on a channel does not trigger heap allocations!)*

```go
// Simplified representation of src/runtime/runtime2.go
type sudog struct {
	g     *g             // Which goroutine is waiting in line (e.g., G1)
	elem  unsafe.Pointer // Pointer to G1's stack variable (value to send OR destination to fill)
	next  *sudog         // Next waiter in hchan.sendq or hchan.recvq
	prev  *sudog         // Previous waiter in hchan.sendq or hchan.recvq
	c     *hchan         // Which channel this ticket belongs to
}
```
* **Analogy:** Think of `sudog` as a **deli counter ticket** holding your pager (`g`) and your shopping basket (`elem`). While you sit down (`gopark`), the clerk can still drop groceries directly into your basket (`elem`) without waking you up first!

### 3.2 How Blocking & Waking Cooperate with the GMP Scheduler

Suppose `ch` is **full** (`qcount == dataqsiz`), and Goroutine **`G1`** calls `ch <- 42`:

1. `G1` acquires `hchan.lock`, sees the buffer is full, acquires a `sudog` pointing to `G1` and `&42`, and appends it to `ch.sendq`.

2. `G1` calls **`gopark()`** (which atomically unlocks `hchan.lock` and changes `G1`'s state from `_Grunning` to `_Gwaiting`).

3. **OS Thread (`M`) Never Blocks:** The Go scheduler immediately detaches `G1` from `M` and schedules another runnable goroutine (`G2`) onto `M`.

4. **Smart Receiver Hand-Off:** Later, Goroutine **`G3`** calls `v := <-ch`:

   * `G3` acquires `hchan.lock`, reads the oldest item from `buf[recvx]`, and spots `G1` waiting at the head of `ch.sendq`!

   * Rather than leaving the slot empty and forcing `G1` to wake up and re-acquire `hchan.lock`, **`G3` copies `42` directly from `G1`'s `sudog.elem` into `buf[recvx]` itself**, pops `G1`'s `sudog`, unlocks `hchan.lock`, and calls **`goready(G1)`** (placing `G1` back onto a P's local run queue as `_Grunnable`).

### Visual Diagram: How `gopark` and `goready` Work with the Go Scheduler (GMP)

Suppose `ch := make(chan int, 2)` is **full**, and Goroutine `G1` executes `ch <- 99`:

```
STEP 1: G1 tries `ch <- 99` (Buffer is FULL!)
  [ OS Thread M1 ] ---> running [ G1 ]
  G1 locks hchan -> creates sudog{g: G1, elem: &99} -> appends to ch.sendq:
  ch.sendq: [ sudog(G1, &99) ]

STEP 2: G1 calls gopark() — G1 sleeps, OS Thread M1 stays busy!
  [ OS Thread M1 ] ---> immediately switches to run [ G2 ]!  (Zero OS thread blocking!)
  [ G1 ] is detached in `_Gwaiting` state, holding its sudog ticket.

STEP 3: Later, G3 calls `v := <-ch` (Reads oldest item `10` from buf[0])
  While holding hchan.lock, G3 spots G1 waiting in ch.sendq!
  G3 pops sudog(G1), copies `99` from G1's `elem` directly into buf[0],
  and calls goready(G1):
  [ G1 ] transitions `_Gwaiting` -> `_Grunnable` and enters the P run queue!
```

* **Key Optimization:** Notice that `G3` copied `99` into the ring buffer **for `G1`** while already holding `hchan.lock`. When `G1` wakes up, its send is already complete—it doesn't even need to re-acquire the lock!


## Chapter 4: Unbuffered Channels & The Direct Stack-to-Stack Optimization

When `ch := make(chan int)` is **unbuffered** (`dataqsiz == 0`), there is **no `buf` array**.

Suppose Receiver **`G2`** calls `v := <-ch` first and parks in `ch.recvq` (with `sudog.elem = &v` pointing straight to `v` on **`G2`'s goroutine stack**). Next, Sender **`G1`** calls `ch <- 99`:

1. `G1` acquires `hchan.lock`, pops `G2` from `ch.recvq`, and calls **`sendDirect()`**.

2. `sendDirect()` copies `99` **directly from `G1`'s stack into `G2`'s stack** (`*sudog.elem = 99`)—performing **only 1 memory copy** instead of 2!

3. **Why This Is Safe (and How GC Write Barriers Apply):**

   * Normally in Go, one goroutine **never** touches another goroutine's stack (because stacks can move/grow). Here it is safe because `G2` is parked in `_Gwaiting` while `G1` holds `hchan.lock`, guaranteeing `G2`'s stack cannot move during the copy.

   * **GC Write Barrier:** Because the Garbage Collector's stack-scanning assumptions expect writes to another goroutine's stack to be tracked if concurrent marking is active, `sendDirect` explicitly executes the **Hybrid Write Barrier** before copying pointers into `G2`'s stack!

### Visual Diagram: Direct Stack-to-Stack Copy (`sendDirect`)
Suppose Receiver `G2` runs `v := <-ch` first and parks in `ch.recvq`. Next, Sender `G1` runs `ch <- 42`:

```
  G1 Stack (Sender)                          G2 Stack (Parked Receiver in recvq)
+--------------------+                     +-----------------------------------+
| val := 42          |                     | var v int  <-- sudog.elem points  |
+--------------------+                     +----------------^------------------+
          |                                                 |
          +------- 1. G1 calls sendDirect() ----------------+
                   Copies 42 STRAIGHT from G1's stack into G2's stack!
                   (Only 1 memory copy total — bypasses hchan.buf completely!)
```

### Why This Breaks Go's Normal Rules (And How the GC Keeps It Safe)
* **Normal Rule:** Goroutines **never** read or write another goroutine's stack (because stacks can move when they grow).
* **Why `sendDirect` Is Safe:** `G2` is parked in `_Gwaiting` while `G1` holds `hchan.lock`, guaranteeing `G2`'s stack cannot move or shrink during the copy.
* **GC Write Barrier:** If the data contains pointers and the Garbage Collector is currently marking memory, `sendDirect` runs the **GC Hybrid Write Barrier** before writing to `G2`'s stack so the GC never loses track of a live pointer.

### Simple Example: Unbuffered Synchronization Handshake
```go
package main

import "fmt"

func main() {
	done := make(chan struct{}) // dataqsiz = 0, elemsize = 0 (0-byte payload!)

	go func() {
		fmt.Println("worker: processing task...")
		// Unbuffered send: either wakes parked main goroutine or parks until main receives
		done <- struct{}{}
	}()

	// Parks main goroutine (_Gwaiting) until worker sends signal
	<-done
	fmt.Println("main: synchronized!")
}
```


## Chapter 5: `close(ch)` & `select {}` Internals

### 5.1 What `close(ch)` Does Internally

1. Acquires `hchan.lock` (panics if `ch == nil` or `ch.closed == 1`).

2. Sets `ch.closed = 1`.

3. Drains **every `sudog` in `recvq`**, setting each receiver's destination to the zero value and scheduling all of them via `goready()` (they return `(zero, false)`).

4. Drains **every `sudog` in `sendq`** and schedules all of them via `goready()`—each waking sender checks `ch.closed == 1` and immediately **panics (`send on closed channel`)**.

5. *(If a buffered channel still has unread elements when closed, subsequent `<-ch` calls drain the remaining elements first, returning `(zero, false)` only after `qcount == 0`.)*

### 5.2 How `select {}` Prevents Starvation and Deadlocks (`selectgo`)

When a goroutine executes a `select` across multiple channels (`chA`, `chB`, `chC`), `src/runtime/select.go` builds **two distinct orderings**:

```go
select {
case v := <-chA:
case chB <- x:
}
```
Channels in select: [ chA (addr: 0xc000090000), chB (addr: 0xc000040000) ]

1. **`pollorder` (Randomized Shuffle via `fastrandn`):** [ 1, 0 ]

   * Shuffles the `case` indices randomly before checking readiness. This guarantees **fairness**—if `chA` and `chB` are both ready simultaneously, neither starves the other.
   (Checks chB first, then chA. Prevents Case 0 from starving Case 1!)

2. **`lockorder` (Sorted by `*hchan` Heap Memory Address):** [ chB (0xc000040000), chA (0xc000090000) ]

   * Before parking in multiple `waitq`s simultaneously, `selectgo` must lock **all** channels involved in the `select`.

   * If Goroutine 1 locked `(chA, chB)` while Goroutine 2 locked `(chB, chA)`, they would deadlock!

   * Sorting `lockorder` strictly by `*hchan` pointer address (`uintptr(unsafe.Pointer(c))`) ensures **every goroutine locks channels in the exact same global order**, making circular deadlocks mathematically impossible!
   (
      -> Always locks lowest memory address first!
      -> Even if Goroutine 2 runs `select` with (chB, chA) in reverse order,
      both goroutines lock chB first, making circular deadlocks IMPOSSIBLE!
   )

## Chapter 6: Modern Go Corrections & Runtime Updates (Go 1.22 – 1.26+)

| Concept / Rule | Legacy Go Behavior (2017) | Modern Go Behavior (`1.22`–`1.26+`) | 
| ----- | ----- | ----- | 
| **`time.After` Inside `select` Loops** | **Leaked memory** until the timer fired because unreferenced timers remained pinned in the runtime timer heap. | **Fixed in Go 1.23+:** Unreferenced `time.Timer` and `time.Ticker` objects are **immediately eligible for Garbage Collection** as soon as they become unreachable—`time.After` inside loops no longer leaks! | 
| **Loop Variable Capture in Goroutines** | `for _, v := range items { go func() { ch <- v }() }` captured a single shared `v` address, causing classic race bugs. | **Fixed in Go 1.22+:** Loop variables are scoped per-iteration automatically, eliminating accidental loop-variable capture across goroutines. | 
| **Fast-Path Lockless Checks** | Early versions acquired `hchan.lock` more eagerly on non-blocking operations. | Modern `chansend` / `chanrecv` perform atomic fast-path checks (`closed`, `qcount`, `recvq`/`sendq` empty) **before acquiring `hchan.lock`** on non-blocking `select`/`default` calls *(disabled when `-race` is active so ThreadSanitizer can observe synchronization edges)*. | 
| **Performance Ceiling (`hchan.lock`)** | Channels are sometimes mistakenly assumed to be lock-free. | **`hchan` uses a runtime mutex.** For coordination, worker pools, and `select` timeouts (<1M ops/s), channels are idiomatic and fast. For ultra-high-frequency single-purpose queues (>2M–10M ops/s across many cores), `hchan.lock` contention becomes measurable—use a bounded lock-free ring buffer (`SPSC`/`MPMC`) instead. | 