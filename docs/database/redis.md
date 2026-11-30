# Redis
**Complete Deep Dive: Redis Internals, High-Scale Architecture & Go Patterns**

## Table of Contents

1. **Part I: How Redis Works Under the Hood (Architecture & Data Structures)**

   * **Chapter 1: The Single-Threaded Event Loop (`epoll`/`kqueue`), I/O Threads & Why Redis Is So Fast**

   * **Chapter 2: Internal Data Structure Encodings (`SDS`, `ziplist`/`listpack`, `skiplist`, `HyperLogLog`, `Bitmaps`)**

   * **Chapter 3: Persistence Internals — RDB Snapshots (`fork()` Copy-on-Write) vs. AOF (`fsync` Policies) & Hybrid Mode**

2. **Part II: Go Implementation (`go-redis/v9`) — From Basic Operations to High-Throughput Pipelines**

   * **Chapter 4: Level 1 — Production Client Setup, Connection Pooling & Core Data Types in Go**

   * **Chapter 5: Level 2 — Pipelining, Transactions (`MULTI`/`EXEC`) & Optimistic Locking (`WATCH`)**

   * **Chapter 6: Level 3 — Atomic Server-Side Lua Scripting & Sliding-Window Rate Limiting**

3. **Part III: Distributed Patterns & Caching Architecture**

   * **Chapter 7: Caching Strategies — Cache-Aside, Read/Write-Through, Write-Behind & Negative Caching**

   * **Chapter 8: Preventing Production Caching Disasters — Stampedes (`singleflight`), Penetration (Bloom Filters) & Hot Keys**

   * **Chapter 9: Distributed Locks (`SET NX PX`), Fencing Tokens & Why `Redlock` Is Controversial**

   * **Chapter 10: Redis Streams (`XADD` / `XREADGROUP`) vs. Pub/Sub — Consumer Groups & PEL Recovery**

4. **Part IV: High Availability, Redis Cluster & Memory Tuning**

   * **Chapter 11: Replication, Partial Resync (`PSYNC2` Backlog) & Redis Sentinel Failover**

   * **Chapter 12: Redis Cluster Internals — 16,384 Hash Slots, `MOVED`/`ASK` Redirections & Hash Tags (`{user_123}`)**

   * **Chapter 13: Memory Eviction (`allkeys-lru` vs. `allkeys-lfu`), Active Expiration & `O(N)` Command Outage Playbook**

# Part I: How Redis Works Under the Hood

## Chapter 1: The Single-Threaded Event Loop & I/O Threads

A classic question in systems engineering is: *"How can Redis serve 100,000+ operations per second on a single CPU core when databases with 64 threads struggle?"*

1. **Pure In-Memory RAM Execution:** Redis stores its entire dataset in RAM hash tables and skip lists—nanosecond memory access with zero disk seeks on reads.

2. **Zero Lock Contention & Zero Context Switches:** Because **one single main thread** executes every command sequentially from start to finish, Redis never acquires mutexes, never suffers thread lock contention, and never burns CPU cycles on OS thread context switches.

3. **Multiplexed Non-Blocking Event Loop (`ae` Event Loop):** Redis uses `epoll` (Linux) or `kqueue` (macOS/BSD) to watch tens of thousands of client TCP sockets simultaneously in a single event loop.

4. **Threaded Network I/O (Redis 6+):** While **command execution remains strictly single-threaded** (preserving atomicity), Redis 6+ offloads **reading raw bytes from sockets** and **writing response bytes back to sockets** across configurable background **I/O Threads** (`io-threads 4`), boosting throughput by 2x–3x on multi-core servers.

> **The #1 Operational Consequence of Single-Threaded Execution:**
> Because one main thread executes all commands sequentially, **running a single slow `O(N)` command (like `KEYS *` or `SMEMBERS` on a 1-million-item set) freezes the entire Redis server for every other client** until that command finishes!

## Chapter 2: Internal Data Structure Encodings (Memory Efficiency Secrets)

Redis exposes high-level types (`String`, `Hash`, `List`, `Set`, `Sorted Set`, `Stream`), but under the hood it dynamically switches between compact memory encodings depending on size (`OBJECT ENCODING <key>`):

* **SDS (Simple Dynamic String):** Unlike C strings (`\0`-terminated), Redis wraps strings in an SDS header storing exact `len` and `alloc` capacity—giving $O(1)$ length lookups, binary safety (can store raw Protobuf/images), and pre-allocated growth headroom.

* **`listpack` (Compact Contiguous Array):** Small Hashes (`<= 512` fields, each `<= 64` bytes), small Lists, and small Sorted Sets are stored inside a single contiguous byte array (`listpack`) rather than pointer-heavy hash tables—cutting RAM usage by **5x–10x** and maximizing CPU L1 cache hits.

* **Skip List + Hash Table (`ZSET` / Sorted Set):** For large leaderboards or delayed job queues, a Sorted Set maintains *both* a Hash Table ($O(1)$ score lookup by member: `ZSCORE`) and a probabilistic **Skip List** ($O(\log N)$ range queries by score/rank: `ZRANGEBYSCORE`).

* **HyperLogLog (`PFADD` / `PFCOUNT`):** Counts unique visitors across billions of events with `0.81%` standard error using a fixed **12 KB** of RAM per key!

* **Bitmaps (`SETBIT` / `BITCOUNT`):** Tracks daily active flags for 100 million users in just **12.5 MB** of RAM ($100,000,000 / 8$ bytes).

## Chapter 3: Persistence Internals — RDB vs. AOF & Hybrid Mode

Even though Redis runs in RAM, production deployments persist data to disk using two mechanisms:

1. **RDB (Point-in-Time Binary Snapshots):**

   * Redis calls the Linux **`fork()`** syscall to spawn a background child process.

   * Thanks to Linux kernel **Copy-on-Write (CoW)** virtual memory pages, `fork()` finishes in milliseconds without copying RAM—the child writes the frozen memory snapshot to `dump.rdb` while the parent continues serving traffic.

   * **Production Warning:** If your Redis instance uses 32 GB of RAM and handles heavy writes *while* an RDB `fork()` is running, the kernel duplicates modified 4 KB memory pages, potentially spiking RAM usage up to **64 GB** and triggering an OS `OOMKill`! Always leave 50% RAM headroom or disable swaps/overcommit carefully (`vm.overcommit_memory = 1`).

2. **AOF (Append-Only File):**

   * Logs every write command sequentially (`SET`, `HSET`, `ZADD`) to disk.

   * **`appendfsync everysec` (Production Sweet Spot):** Buffers writes in OS page cache and flushes to disk once per second—delivering near-memory write speed with at most **1 second** of data loss on sudden power failure. (`appendfsync always` guarantees zero loss, but caps throughput to disk `fsync` IOPS).

3. **Hybrid Persistence (`aof-use-rdb-preamble yes` — Modern Default):**

   * During AOF compaction (`BGREWRITEAOF`), Redis writes a fast binary **RDB snapshot** at the start of the AOF file followed by incremental **AOF commands**—combining compact file size, rapid restarts, and 1-second durability.

# Part II: Go Implementation (`go-redis/v9`) — Basic to Production

## Chapter 4: Level 1 — Production Client Setup & Connection Pooling

Always use **`github.com/redis/go-redis/v9`**, share **one single `*redis.Client` instance** across your entire Go application (it manages a thread-safe connection pool internally), and always pass `context.Context` with timeouts.

```go
package rediskit

import (
	"context"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

func NewProductionRedisClient(addr, password string) (*redis.Client, error) {
	rdb := redis.NewClient(&redis.Options{
		Addr:     addr,
		Password: password,
		DB:       0,

		// 1. Strict Network Timeouts (never allow infinite hangs!)
		DialTimeout:  3 * time.Second,
		ReadTimeout:  2 * time.Second,
		WriteTimeout: 2 * time.Second,

		// 2. Connection Pool Sizing
		PoolSize:        100,              // Max active socket connections per app instance
		MinIdleConns:    20,               // Keep 20 warm connections ready to avoid handshake spikes
		ConnMaxIdleTime: 5 * time.Minute,  // Close stale connections before cloud LB/NAT drops them
		PoolTimeout:     3 * time.Second,  // Max wait time for a free connection from the pool

		// 3. Built-in Exponential Backoff Retries for transient network blips
		MaxRetries:      3,
		MinRetryBackoff: 20 * time.Millisecond,
		MaxRetryBackoff: 250 * time.Millisecond,
	})

	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()

	if err := rdb.Ping(ctx).Err(); err != nil {
		return nil, fmt.Errorf("redis initial ping failed: %w", err)
	}

	return rdb, nil
}
```

## Chapter 5: Level 2 — Pipelining, Transactions & Optimistic Locking (`WATCH`)

### 5.1 Pipelining (Eliminating Network RTT Bottlenecks)

If a Redis server sits `1ms` away across the network and you run 500 `GET` commands sequentially in a loop, your code spends **`500ms` just waiting on network round-trips**!

**Pipelining** packs all 500 commands into a single TCP write buffer and reads all 500 responses back in **one network round-trip (`~1.5ms` total — 300x faster!)**.

```go
package rediskit

import (
	"context"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

// BatchGetUserBalances fetches hundreds of keys in ONE network round-trip using Pipelining.
func BatchGetUserBalances(ctx context.Context, rdb *redis.Client, userIDs []string) (map[string]int64, error) {
	pipe := rdb.Pipeline()

	cmds := make(map[string]*redis.StringCmd, len(userIDs))
	for _, id := range userIDs {
		cmds[id] = pipe.Get(ctx, "balance:"+id)
	}

	// Sends all queued commands over the wire in one batch
	if _, err := pipe.Exec(ctx); err != nil && err != redis.Nil {
		return nil, fmt.Errorf("pipeline exec failed: %w", err)
	}

	balances := make(map[string]int64, len(userIDs))
	for id, cmd := range cmds {
		val, err := cmd.Int64()
		if err == redis.Nil {
			balances[id] = 0 // Key missing -> default 0
			continue
		}
		if err != nil {
			return nil, fmt.Errorf("parse balance for %s: %w", id, err)
		}
		balances[id] = val
	}
	return balances, nil
}
```

### 5.2 Optimistic Concurrency Control (`WATCH` + `TxPipeline`)

Unlike SQL transactions, Redis `MULTI`/`EXEC` **does not roll back** if one command fails mid-way—it simply executes a queued list of commands atomically without interruption. To implement safe Read-Modify-Write transactions (like deducting inventory or wallet balance), use **`WATCH`** (Compare-And-Swap):

```go
// DeductBalanceCAS atomically subtracts amount using Redis WATCH optimistic locking.
// If another client modifies balanceKey between Get() and Exec(), Redis aborts with
// redis.TxFailedErr and we cleanly retry.
func DeductBalanceCAS(ctx context.Context, rdb *redis.Client, userID string, amount int64) error {
	key := "balance:" + userID
	const maxRetries = 5

	for attempt := 1; attempt <= maxRetries; attempt++ {
		err := rdb.Watch(ctx, func(tx *redis.Tx) error {
			current, err := tx.Get(ctx, key).Int64()
			if err != nil && err != redis.Nil {
				return err
			}
			if current < amount {
				return fmt.Errorf("insufficient funds: have %d, need %d", current, amount)
			}

			// Queue atomic update; fails with redis.TxFailedErr if `key` changed since Watch()
			_, err = tx.TxPipelined(ctx, func(pipe redis.Pipeliner) error {
				pipe.Set(ctx, key, current-amount, 24*time.Hour)
				return nil
			})
			return err
		}, key)

		if err == nil {
			return nil // Committed cleanly!
		}
		if err == redis.TxFailedErr {
			continue // Concurrent modification detected; retry!
		}
		return err
	}

	return fmt.Errorf("deduct balance failed after %d CAS retries", maxRetries)
}
```

## Chapter 6: Level 3 — Atomic Lua Scripting & Sliding-Window Rate Limiting

When an operation requires **conditional logic** (e.g., *"Check a sorted set timestamp window, remove expired entries, count remaining requests, and add the new request only if under the limit"*), `WATCH` suffers heavy contention under high concurrency.

**Lua Scripts (`EVALSHA`)** execute **100% atomically inside Redis's main thread** in microseconds—no other client command can interleave mid-script! `go-redis`'s `redis.NewScript()` automatically caches the SHA-1 hash via `EVALSHA` so the script text is sent over the network only once.

```go
package rediskit

import (
	"context"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

// slidingWindowScript implements an exact, race-free Sliding Window Log rate limiter
// using a Redis Sorted Set (ZSET) where scores are timestamps in milliseconds.
var slidingWindowScript = redis.NewScript(`
local key = KEYS[1]
local now_ms = tonumber(ARGV[1])
local window_ms = tonumber(ARGV[2])
local max_requests = tonumber(ARGV[3])
local member_id = ARGV[4]

-- 1. Evict all timestamps older than (now - window)
local cutoff = now_ms - window_ms
redis.call('ZREMRANGEBYSCORE', key, '-inf', cutoff)

-- 2. Count active requests inside the current sliding window
local current_count = redis.call('ZCARD', key)

if current_count >= max_requests then
    -- Return {allowed = 0, remaining = 0}
    return {0, 0}
end

-- 3. Record this request and refresh key TTL so idle keys auto-expire
redis.call('ZADD', key, now_ms, member_id)
redis.call('PEXPIRE', key, window_ms)

return {1, max_requests - current_count - 1}
`)

type RateLimitResult struct {
	Allowed   bool
	Remaining int64
}

func CheckRateLimit(
	ctx context.Context,
	rdb *redis.Client,
	tenantID string,
	limit int64,
	window time.Duration,
) (RateLimitResult, error) {
	nowMs := time.Now().UnixMilli()
	// Unique member ID ensures two requests in the exact same millisecond aren't deduplicated by ZADD
	memberID := fmt.Sprintf("%d-%d", nowMs, time.Now().Nanosecond())
	key := "ratelimit:" + tenantID

	res, err := slidingWindowScript.Run(ctx, rdb, []string{key}, nowMs, window.Milliseconds(), limit, memberID).Int64Slice()
	if err != nil {
		return RateLimitResult{}, fmt.Errorf("run rate limit lua script: %w", err)
	}

	return RateLimitResult{
		Allowed:   res[0] == 1,
		Remaining: res[1],
	}, nil
}
```

# Part III: Distributed Patterns & Caching Architecture

## Chapter 7: Caching Strategies Compared

1. **Cache-Aside (Lazy Loading — Most Common):**

   * *Read:* Check Redis $\rightarrow$ on hit, return immediately; on miss, query SQL DB, store in Redis with TTL, and return.

   * *Write:* Update SQL DB first, then **`DEL` (invalidate)** the Redis key. *(Why `DEL` instead of `SET`? Because if two concurrent writers update the DB, updating the cache can write stale out-of-order values; deleting forces the next reader to load the latest consistent DB state!)*

2. **Read-Through / Write-Through:** The application talks only to a caching layer/library, which synchronously loads from or writes to the backing DB on every operation.

3. **Write-Behind (Write-Back):** Writes hit Redis immediately (sub-millisecond) and are flushed asynchronously in batches to PostgreSQL/ClickHouse via Redis Streams or workers. Ideal for high-frequency counters (video views, likes), accepting slight data loss risk on crash.

## Chapter 8: Preventing the 3 Production Caching Disasters

### 8.1 Cache Stampede (Thundering Herd)

* **Problem:** A hot key (`config:global`) expires at `00:00:00`. Instantly, 10,000 concurrent requests miss Redis simultaneously and slam PostgreSQL with the exact same query, crashing the DB.

* **Production Defenses:**

  1. **Process-Local Request Coalescing (`golang.org/x/sync/singleflight`):** Ensures only **1 goroutine** per Go instance queries the database while 999 concurrent goroutines wait on the channel and share the result.

  2. **TTL Jitter (`baseTTL + rand(0, 60s)`):** Prevents keys loaded together at startup from expiring at the exact same second.

### 8.2 Cache Penetration (Malicious Queries for Non-Existent Keys)

* **Problem:** An attacker floods `GET /users/nonexistent-uuid-99999`. Because the user doesn't exist in Redis *or* PostgreSQL, every single request bypasses Redis and hits PostgreSQL!

* **Production Defenses:**

  1. **Negative Caching:** Cache `"NOT_FOUND"` sentinel values in Redis with a short TTL (`30–60 seconds`).

  2. **Bloom Filter (`BF.EXISTS` via RedisBloom):** Check an in-memory Bloom Filter before hitting the DB—if it returns `0`, the key is guaranteed not to exist.

### 8.3 Cache Avalanche

* **Problem:** An entire Redis node crashes (or `FLUSHALL` runs), routing 100% of read traffic directly to SQL databases simultaneously.

* **Production Defenses:** Deploy Redis Sentinel/Cluster for automatic failover, wrap DB calls in a **Circuit Breaker / Semaphore**, and serve degraded fallback defaults when DB load spikes.

```go
package rediskit

import (
	"context"
	"encoding/json"
	"fmt"
	"math/rand/v2"
	"time"

	"github.com/redis/go-redis/v9"
	"golang.org/x/sync/singleflight"
)

type ProductCache struct {
	rdb   *redis.Client
	group singleflight.Group
}

// GetProductWithStampedeProtection combines Redis Cache-Aside, singleflight deduplication,
// negative caching, and randomized TTL jitter.
func (c *ProductCache) GetProductWithStampedeProtection(
	ctx context.Context,
	productID string,
	fetchFromDB func(context.Context, string) ([]byte, bool, error),
) ([]byte, bool, error) {
	cacheKey := "product:" + productID

	// 1. Fast Path: Check Redis directly
	val, err := c.rdb.Get(ctx, cacheKey).Bytes()
	if err == nil {
		if string(val) == "__NULL__" {
			return nil, false, nil // Negative cache hit!
		}
		return val, true, nil
	}
	if err != redis.Nil {
		// Graceful degradation: log Redis error and fall back to DB instead of failing request
	}

	// 2. Cache Miss: Deduplicate concurrent DB lookups within this process using singleflight
	rawRes, err, _ := c.group.Do(cacheKey, func() (any, error) {
		// Re-check Redis inside singleflight in case another goroutine just populated it
		if retryVal, rErr := c.rdb.Get(ctx, cacheKey).Bytes(); rErr == nil {
			return retryVal, nil
		}

		dbBytes, exists, dbErr := fetchFromDB(ctx, productID)
		if dbErr != nil {
			return nil, dbErr
		}

		if !exists {
			// Negative caching (30s TTL) blocks cache penetration attacks
			_ = c.rdb.Set(ctx, cacheKey, "__NULL__", 30*time.Second).Err()
			return []byte("__NULL__"), nil
		}

		// Add random jitter (0-60s) on top of 5m TTL to prevent synchronized expiration waves
		jitter := time.Duration(rand.N(60)) * time.Second
		_ = c.rdb.Set(ctx, cacheKey, dbBytes, 5*time.Minute+jitter).Err()
		return dbBytes, nil
	})
	if err != nil {
		return nil, false, fmt.Errorf("fetch product %s: %w", productID, err)
	}

	resultBytes := rawRes.([]byte)
	if string(resultBytes) == "__NULL__" {
		return nil, false, nil
	}
	_ = json.Valid(resultBytes)
	return resultBytes, true, nil
}
```

## Chapter 9: Distributed Locks (`SET NX PX`), Fencing Tokens & `Redlock` Nuances

### 9.1 Safe Single-Instance Lock Release (Owner Token + Lua)

Never release a Redis lock using plain `DEL lock:resource`! If Worker A's lock expires after 10 seconds because of a GC pause, and Worker B acquires the lock at `t = 11s`, Worker A finishing at `t = 12s` and calling `DEL` would **delete Worker B's active lock**!

Always store a unique random `ownerToken` and release it atomically via Lua:

```go
var unlockScript = redis.NewScript(`
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
`)
```

### 9.2 Why `Redlock` Is Controversial (Martin Kleppmann's Critique)

For **efficiency locks** (preventing two cron workers from sending duplicate emails), Redis locks work great. However, for **strict correctness locks** (preventing two nodes from corrupting shared storage), **never rely on wall-clock TTL locks alone**:

* If Worker 1 acquires a lock, freezes for 15 seconds (OS swap, VM live migration, or long GC pause), its Redis TTL expires, and Worker 2 acquires the lock. When Worker 1 unfreezes, it still believes it holds the lock and overwrites Worker 2's data!

* **The True Fix — Monotonic Fencing Tokens:** Whenever a lock is granted, the lock service (such as `etcd` revision numbers or a Redis `INCR` counter) issues a strictly increasing **Fencing Token** (`token = 33`, then `token = 34`). Downstream storage checks the token and rejects writes carrying stale tokens (`33 < 34`).

## Chapter 10: Redis Streams (`XADD` / `XREADGROUP`) vs. Pub/Sub

* **Redis Pub/Sub (`PUBLISH` / `SUBSCRIBE`):** **Fire-and-forget only.** If a subscriber disconnects for 1 second, every message published during that second is permanently lost. No persistence, no acknowledgments, no consumer groups.

* **Redis Streams (`XADD` / `XREADGROUP` / `XACK`):** A persistent, append-only log data structure (inspired by Kafka) inside Redis:

  * **Consumer Groups (`XGROUP CREATE`):** Distributes messages across multiple worker pods so each message is processed by one worker.

  * **PEL (Pending Entries List) & Crash Recovery (`XAUTOCLAIM`):** When a worker reads a message via `XREADGROUP`, Redis places that message ID into the worker's **PEL** until the worker calls `XACK`. If a worker pod crashes mid-processing, another healthy worker runs `XAUTOCLAIM` to claim idle unacknowledged messages older than e.g. `30s` and reprocess them—guaranteeing **At-Least-Once delivery**!

# Part IV: High Availability, Redis Cluster & Memory Tuning

## Chapter 11: Replication, `PSYNC2` Backlog & Redis Sentinel

1. **Asynchronous Replication & `repl-backlog-size`:**

   * Primary streams write commands to Replicas asynchronously.

   * If a Replica briefly loses network connectivity for 5 seconds, it reconnects and sends `PSYNC <replid> <offset>`. As long as `<offset>` still exists inside the Primary's circular memory buffer (**`repl-backlog-size`**, default only 1 MB—**raise to `256MB–1GB` in production!**), Redis performs a fast **Partial Resync**. If the offset fell out of the backlog, Redis triggers a heavy **Full RDB Disk/Network Resync**.

2. **Redis Sentinel (High Availability Without Sharding):**

   * A quorum of Sentinel processes (run 3 or 5 Sentinels) monitors Primary/Replica health. When a majority (`quorum`) agrees the Primary is unreachable (`ODOWN`), Sentinel promotes the most up-to-date Replica to Primary and reconfigures clients automatically.

## Chapter 12: Redis Cluster Internals (16,384 Hash Slots & Hash Tags)

When your dataset exceeds single-node RAM (e.g., > 50–100 GB) or exceeds single-core write throughput, **Redis Cluster** shards data horizontally across multiple Primary nodes:

* **16,384 Hash Slots:** Every key is mapped to a slot using `CRC16(key) % 16384`. Each Primary node owns a subset of slots (e.g., Node 1 owns `0–5460`, Node 2 owns `5461–10922`, Node 3 owns `10923–16383`). *(Why 16,384 instead of 65,536? Because cluster nodes exchange gossip heartbeats every second containing a bitmap of their owned slots—a 16,384-bit bitmap is only **2 KB**, keeping gossip bandwidth tiny!)*

* **`MOVED` vs. `ASK` Redirections:**

  * **`MOVED`:** Permanent slot ownership change—the client updates its cached slot map and retries on the target node.

  * **`ASK`:** Temporary redirection *during live slot resharding* between two nodes—client sends `ASKING` followed by the command to the target node without updating its permanent slot map yet.

* **Multi-Key Operations & Hash Tags (`{...}`):**

  * In Redis Cluster, multi-key commands (`MGET`, pipelines, `EVAL` Lua scripts) **fail with `CROSSSLOT Keys in request don't hash to the same slot`** if keys live on different nodes!

  * **Fix — Hash Tags:** Wrap the shared entity ID in curly braces `{}`: `user:{42}:profile` and `user:{42}:orders`. Redis hashes **only the substring inside `{...}`**, guaranteeing both keys always land in the exact same hash slot on the exact same node!

## Chapter 13: Memory Eviction & Production Outage Playbook

### 13.1 Choosing the Right `maxmemory-policy`

* **`noeviction` (Default — Use When Redis Is a Primary Store / Queue):** Returns `OOM command not allowed when used memory > 'maxmemory'` on writes rather than silently deleting data.

* **`allkeys-lfu` (Least Frequently Used — Best for General Caches):** Uses a probabilistic Morris counter to keep genuinely hot keys in RAM even if a sudden batch scan touches millions of cold keys once (which would pollute `LRU` caches!).

* **`volatile-ttl`:** Evicts only keys with an explicit `EXPIRE` set, prioritizing keys closest to expiration.

### 13.2 Production Redis Outage Playbook

| Outage Symptom | Root Cause | Immediate Diagnosis & Fix | 
| ----- | ----- | ----- | 
| **All endpoints time out simultaneously (`latency spike 2s+`)** | Someone ran an `O(N)` command (`KEYS *`, `SMEMBERS`, `HGETALL` on huge key) blocking the single main thread. | Run `SLOWLOG GET 10` to catch the offending command; replace `KEYS` with cursor-based `SCAN`; rename/block `KEYS` & `FLUSHALL` via ACLs (`ACL SETUSER default -keys -flushall`). | 
| **CPU 100% + Network Bandwidth Saturated on 1 Node** | **Hot Key** (e.g., viral flash-sale item receiving 200k RPS on a single shard). | Run `redis-cli --hotkeys` (requires `LFU` policy). Fix by adding a short **L1 local in-memory cache (1–5s TTL)** inside Go pods or splitting the key with random suffixes (`hot:item:1..10`). | 
| **Memory leaks slowly until OOM despite TTLs** | Redis **lazy + probabilistic active expiration** leaves unaccessed expired keys in RAM when >25% of keys aren't expiring fast enough, OR unbounded `Hash`/`List` keys without TTLs. | Run `redis-cli --bigkeys` and `MEMORY USAGE <key>` to find oversized collections; enforce explicit TTLs on every cache key. | 
| **Replica disconnects repeatedly (`Client closed connection`)** | Output buffer overflow during `PSYNC` or slow `Pub/Sub` subscriber exceeding `client-output-buffer-limit`. | Increase `repl-backlog-size 512mb` and tune `client-output-buffer-limit replica 2gb 1gb 120`. | 