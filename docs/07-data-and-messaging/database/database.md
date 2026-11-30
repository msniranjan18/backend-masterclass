# Database
**Complete Deep Dive: Databases — From Core Fundamentals to Distributed Internals**

## Table of Contents

1. **Part I: Core Foundations & Relational Modeling**

   * **Chapter 1: SQL vs. NoSQL — How Data Models Actually Differ (Document, Key-Value, Columnar, Graph)**

   * **Chapter 2: Schema Design, Normalization (1NF–3NF) & When to Denormalize**

   * **Chapter 3: Query Execution Lifecycle — How a Database Turns SQL Into Disk Reads**

2. **Part II: Storage Engines & Indexing Internals (How Data Lives on Disk)**

   * **Chapter 4: B+Trees vs. LSM-Trees (Write-Optimized vs. Read-Optimized Storage Engines)**

   * **Chapter 5: Write-Ahead Logging (WAL) — How Databases Survive Sudden Power Loss**

   * **Chapter 6: Indexing Mastery — Clustered vs. Non-Clustered, Composite Indexes & Covering Indexes**

3. **Part III: Transactions, Concurrency Control & Isolation Levels**

   * **Chapter 7: ACID Properties Demystified with Real Banking Examples**

   * **Chapter 8: Concurrency Anomalies (Dirty Reads, Non-Repeatable Reads, Phantoms & Write Skew)**

   * **Chapter 9: The 4 SQL Isolation Levels & How MVCC (Multi-Version Concurrency Control) Works**

   * **Chapter 10: Locking Internals — Row Locks, Gap Locks, Deadlocks & `SELECT FOR UPDATE SKIP LOCKED`**

4. **Part IV: Scaling, Replication & Distributed Databases**

   * **Chapter 11: Replication Topologies — Single-Leader, Multi-Leader & Leaderless (Quorum `R + W > N`)**

   * **Chapter 12: Partitioning & Sharding — Range vs. Hash Sharding, Consistent Hashing & Hotspots**

   * **Chapter 13: CAP Theorem, PACELC & Distributed Consensus (Raft / Paxos) Explained Simply**

5. **Part V: Production Optimization, Caching & Failure Scenarios**

   * **Chapter 14: Connection Pooling (`PgBouncer`), Read/Write Splitting & Cache Stampede Prevention**

   * **Chapter 15: Production Troubleshooting Playbook (Slow Queries, Index Bloat, Replication Lag & Lock Contention)**

# Part I: Core Foundations & Relational Modeling

## Chapter 1: SQL vs. NoSQL — Choosing the Right Engine

Every database makes trade-offs between **schema flexibility**, **query power**, **write speed**, and **consistency**.

| Database Family | Data Structure | Best Use Case | Trade-Off | Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Relational (SQL)** | Tables, rows, foreign keys, strict schemas | Financial ledgers, orders, users, complex joins & transactions | Vertical scaling limits unless sharded | PostgreSQL, MySQL, CockroachDB |
| **Key-Value** | In-memory / SSD hash map (`Key -> Blob`) | Session caches, rate limiters, leaderboards, feature flags | No rich querying by value fields | Redis, Valkey, DynamoDB |
| **Document** | JSON / BSON trees | Catalogs, user profiles, CMS content with varying attributes | Joins across collections are slow/awkward | MongoDB, Firestore |
| **Wide-Column** | Partition Key + Sorted Clustering Columns | Time-series logs, IoT sensor data, massive write throughput | Must design tables strictly around query patterns | Apache Cassandra, ScyllaDB |
| **Graph** | Nodes & directed Edges | Social networks, fraud rings, recommendation engines | Poor fit for bulk analytical scans | Neo4j, Amazon Neptune |

## Chapter 2: Normalization (1NF–3NF) & Strategic Denormalization

### 2.1 Normalization (Eliminating Duplicate Data & Update Anomalies)

1. **1NF (First Normal Form):** Every column holds a single atomic value (no comma-separated lists like `"shoes,hat"` inside one cell), and every row has a Primary Key.
2. **2NF (Second Normal Form):** Must be in 1NF, and every non-key column depends on the **entire** primary key (eliminates partial dependencies in composite keys).
3. **3NF (Third Normal Form):** Must be in 2NF, and non-key columns depend **only** on the primary key—not on another non-key column (*"The key, the whole key, and nothing but the key"*).

### 2.2 When to Denormalize in Production

Normalized schemas keep writes clean and consistent, but joining 8 tables on a hot endpoint serving 50,000 requests/sec can overload CPU.

* **Production Pattern:** Store normalized source-of-truth tables (`orders`, `order_items`, `products`), and **denormalize** read-heavy summary columns (e.g., storing `item_count` and `total_cents` directly on `orders`, or maintaining a materialized view / Redis read model) updated transactionally or via Change Data Capture (CDC).

## Chapter 3: Query Execution Lifecycle

When you send `SELECT name FROM users WHERE email = 'a@b.com';`, the database executes 5 steps:

```
SQL String --> [ 1. Parser ] --> AST --> [ 2. Rewriter/Analyzer ] --> [ 3. Query Optimizer (Planner) ]
                                                                                  |
         Result Rows <-- [ 5. Executor ] <-- Execution Plan (Index Scan vs Seq Scan)
```

1. **Parser:** Checks SQL syntax and builds an Abstract Syntax Tree (AST).
2. **Analyzer:** Verifies table/column names exist and checks user permissions.
3. **Query Optimizer (The Brain):** Estimates costs using table statistics (`pg_statistic` histograms, row counts, null fractions) to choose the fastest **Execution Plan** (e.g., *Index Scan* vs. *Sequential Table Scan*, *Hash Join* vs. *Nested Loop Join*).
4. **Executor:** Runs the chosen plan, reading pages from the **Buffer Pool (RAM)** or disk.

# Part II: Storage Engines & Indexing Internals

## Chapter 4: B+Trees vs. LSM-Trees

All modern database storage engines fall into two families: **Update-in-Place (B+Trees)** or **Append-Only (LSM-Trees)**.

### 4.1 B+Trees (Used by PostgreSQL, MySQL InnoDB) — Read-Optimized

A **B+Tree** is a balanced, shallow tree (usually just 3–4 levels deep even for 100 million rows!) divided into fixed-size **Pages** (8 KB in PostgreSQL, 16 KB in InnoDB):

```
                    [ Root Page: 50 | 100 ]
                    /          |          \
                   v           v           v
      [ 10 | 30 ]        [ 60 | 80 ]         [ 120 | 150 ]   <-- Internal Branch Pages
       /    |    \        /    |    \         /     |     \
      v     v     v      v     v     v       v      v      v
   [1..9]<->[10..29]<->[50..59]<->[60..79]<->[100..119]<->[120..160]  <-- Leaf Pages (Doubly Linked!)
```

* **Why Leaf Pages Are Linked:** Because leaf pages hold sorted keys connected by doubly linked pointers, range queries (`WHERE created_at BETWEEN '2026-01-01' AND '2026-01-31'`) jump to the start key in $O(\log N)$ and scan sequentially across leaf pages!
* **Trade-Off:** Updating a random key (`UUIDv4`) requires finding the exact page on disk, modifying it in RAM, and writing the entire 8 KB/16 KB page back (**random disk I/O** + **page splits** when full).

### 4.2 LSM-Trees (Log-Structured Merge-Trees — RocksDB, Cassandra, ScyllaDB) — Write-Optimized

LSM-Trees turn random writes into blazing-fast **sequential appends**:

```
Incoming Writes ---> [ 1. WAL on Disk ] (Crash safety)
                 \-> [ 2. MemTable (Sorted SkipList / Red-Black Tree in RAM) ]
                             |
                             v  (When MemTable reaches e.g. 64 MB, flush sequentially!)
                     [ 3. SSTable L0 (Immutable Sorted String Table on Disk) ]
                             |
                             v  (Background Compaction merges & deduplicates files)
                     [ 4. SSTable L1 ] ---> [ 5. SSTable L2 ]
```

1. **Writes:** Appended to the WAL and inserted into an in-memory sorted **MemTable**. Writes run at memory speed!
2. **Flushes:** When the MemTable fills up, it is flushed sequentially to disk as an immutable **SSTable** (Sorted String Table). Deletes write a special **Tombstone** marker rather than seeking on disk.
3. **Compaction:** Background threads merge SSTables across levels (`L0` $\rightarrow$ `L1` $\rightarrow$ `L2`), discarding overwritten values and tombstones.
4. **Bloom Filters (Speeding Up Reads):** Because a key might exist in any of several SSTables, LSM engines attach an in-memory **Bloom Filter** to each SSTable. A Bloom Filter answers *"Is key X definitely NOT in this file?"* in nanoseconds—avoiding wasted disk reads!

## Chapter 5: Write-Ahead Logging (WAL)

How does PostgreSQL or MySQL guarantee that a committed transaction is **never lost**, even if the server loses power 1 millisecond after returning `COMMIT OK`?

* **The WAL Rule:** Before modifying any B+Tree data page on disk, the database first appends a compact description of the change to an sequential **Write-Ahead Log (WAL)** file and flushes it to durable storage via `fsync()`.
* **Why Sequential WAL Beats Immediate Page Writes:** Flushing a tiny sequential WAL record takes **< 1ms**, whereas flushing 50 scattered 8 KB B+Tree data pages to random disk locations would take **50ms+**. Dirty data pages are flushed lazily in the background by the **Checkpointer** process.
* **Crash Recovery:** On restart after a crash, the database replays the WAL from the last Checkpoint forward (**REDO**) to restore all committed changes, and rolls back any uncommitted transactions (**UNDO**).

## Chapter 6: Indexing Mastery

### 6.1 Clustered vs. Non-Clustered (Secondary) Indexes

* **Clustered Index (e.g., MySQL InnoDB Primary Key):** The table rows themselves are stored **inside the leaf pages of the Primary Key B+Tree**. Looking up by Primary Key requires only **1 B+Tree traversal**. *(Tip: Always use monotonically increasing keys like `BIGINT` or time-ordered **`UUIDv7`** as Primary Keys—random `UUIDv4` inserts into random B+Tree pages, causing constant page splits and fragmentation!)*
* **Non-Clustered / Secondary Index (All PostgreSQL Indexes & Secondary MySQL Indexes):** The index leaf page stores `(indexed_column, row_pointer)`—pointing either to the physical disk tuple (`ctid` in Postgres) or to the Primary Key (in InnoDB). Fetching columns not in the index requires an extra lookup hop (**Heap Fetch**).

### 6.2 Composite Indexes & The Leftmost Prefix Rule

Suppose you create a composite index:

```sql
CREATE INDEX idx_orders_customer_status_date
ON orders (customer_id, status, created_at);
```

Think of a composite index like a phone book sorted by `(LastName, FirstName)`:

* `WHERE customer_id = 42` $\rightarrow$ **Uses Index** (matches leftmost prefix).
* `WHERE customer_id = 42 AND status = 'PAID'` $\rightarrow$ **Uses Index** (matches first 2 columns).
* `WHERE customer_id = 42 AND status = 'PAID' AND created_at > '2026-01-01'` $\rightarrow$ **Uses Index** (all 3 columns).
* `WHERE status = 'PAID'` $\rightarrow$ **CANNOT Use Index** (skips `customer_id`, the leftmost column!).
* **Column Ordering Rule:** Put **Equality (`=`) columns first**, **Sort (`ORDER BY`) columns second**, and **Range (`>`, `<`, `BETWEEN`) columns last**! Once the index hits a range condition, subsequent columns in the index cannot be used for binary search.

### 6.3 Covering Indexes (`INCLUDE`) — Index-Only Scans

If a query only needs columns already stored inside the index, the database never touches the main table heap at all (**Index-Only Scan**):

```sql
-- Include extra payload columns in the leaf pages so common queries never hit the table heap
CREATE INDEX idx_orders_customer_covering
ON orders (customer_id, created_at DESC)
INCLUDE (status, total_cents);
```

# Part III: Transactions, Concurrency Control & Isolation Levels

## Chapter 7: ACID Properties Demystified

Consider transferring `$100` from Alice (`Account 1`) to Bob (`Account 2`):

1. **Atomicity (All-or-Nothing):** Either *both* `Alice - $100` and `Bob + $100` succeed, or *neither* happens. If the database crashes mid-transaction, Alice never loses `$100` into thin air.
2. **Consistency (Invariants Preserved):** Database rules (`CHECK (balance >= 0)`, foreign keys, unique constraints) are valid both before and after the transaction.
3. **Isolation (Concurrent Safety):** Two concurrent transfers running at the exact same millisecond produce the same valid result as if they ran one after another.
4. **Durability (Permanent Persistence):** Once `COMMIT` succeeds, the data survives crashes and power outages via the WAL.

## Chapter 8: Concurrency Anomalies

When multiple transactions read and write concurrently without strict isolation, four classic bugs occur:

1. **Dirty Read:** Transaction A reads uncommitted changes written by Transaction B. If Transaction B later rolls back, Transaction A acted on phantom data that never existed.
2. **Non-Repeatable Read:** Transaction A reads `balance = 500`. Transaction B updates `balance = 400` and commits. Transaction A reads `balance` again inside the same transaction and sees `400` (its value changed mid-transaction!).
3. **Phantom Read:** Transaction A runs `SELECT COUNT(*) FROM orders WHERE status = 'NEW'` (gets `10`). Transaction B inserts a new `'NEW'` order and commits. Transaction A re-runs the exact same query and gets `11`!
4. **Write Skew (Subtle & Dangerous!):**
   * *Example:* Hospital rule requires at least **1 doctor on call** at all times. Currently Alice and Bob are both on call (`count = 2`).
   * At the exact same moment, Alice's transaction checks `COUNT(*) WHERE on_call = true` (sees `2`), and Bob's transaction checks `COUNT(*) WHERE on_call = true` (also sees `2`).
   * Both transactions update their *own* row (`on_call = false`) and commit! Because they modified **different rows**, row-level locks didn't stop them—leaving **0 doctors on call**!

## Chapter 9: Isolation Levels & MVCC

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Write Skew | How Databases Implement It |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Read Uncommitted** | Possible | Possible | Possible | Possible | Reads raw uncommitted pages (rarely used). |
| **Read Committed** *(Postgres Default)* | Prevented | Possible | Possible | Possible | Every statement sees a fresh snapshot of data committed before that statement started. |
| **Repeatable Read** *(MySQL InnoDB Default)* | Prevented | Prevented | Prevented *(in Postgres & InnoDB)* | Possible | Entire transaction reads from a single frozen **MVCC Snapshot** taken at transaction start. |
| **Serializable** | Prevented | Prevented | Prevented | **Prevented** | **SSI (Serializable Snapshot Isolation)** tracks read/write dependency graphs and aborts conflicting transactions (`40001 serialization_failure` $\rightarrow$ app must retry!). |

### How MVCC (Multi-Version Concurrency Control) Works

In MVCC databases (PostgreSQL, InnoDB), **readers never block writers, and writers never block readers**:

* Every row carries hidden system transaction IDs (`xmin` = transaction that created this row version; `xmax` = transaction that deleted/updated it).
* When Transaction 105 updates a row, Postgres creates a **new tuple version** with `xmin = 105` and stamps the old tuple with `xmax = 105`.
* Any concurrent reader running at snapshot `102` simply ignores versions with `xmin > 102` and reads the older version cleanly with **zero read locks**!
* *(PostgreSQL Maintenance Note: Old dead row versions left behind by MVCC updates/deletes are cleaned up by the background **`AUTOVACUUM`** daemon. If `AUTOVACUUM` falls behind on write-heavy tables, table/index bloat slows down queries.)*

## Chapter 10: Locking Internals & Queue Patterns

### 10.1 Row Locks vs. Gap Locks

* **Row-Level Locks (`FOR UPDATE`):** Locks specific existing rows so concurrent writers wait until the lock holder commits.
* **Gap Locks & Next-Key Locks (MySQL InnoDB):** Locks the *empty index space between rows* (e.g., locking IDs `10` through `20`) so no concurrent transaction can insert `ID = 15` and create a Phantom Read.

### 10.2 Deadlocks & How to Prevent Them

* **How a Deadlock Happens:** Transaction 1 locks `Account A` and waits for `Account B`. Simultaneously, Transaction 2 locks `Account B` and waits for `Account A`. Neither can ever finish! The database's deadlock detector wakes up after \~1 second, kills one transaction (`ERROR: deadlock detected`), and lets the other proceed.
* **Permanent Prevention:** Always acquire locks in a **consistent deterministic order** (e.g., always lock the lower account ID first: `MIN(from_id, to_id)` then `MAX(from_id, to_id)`).

### 10.3 Building a High-Concurrency Job Queue in SQL (`SKIP LOCKED`)

Using `SELECT ... FOR UPDATE SKIP LOCKED` turns PostgreSQL/MySQL into a rock-solid transactional job queue where 50 workers pull distinct jobs concurrently with zero lock contention:

```sql
-- Atomically claim the next available pending job without blocking other workers
WITH next_job AS (
    SELECT id
    FROM background_jobs
    WHERE status = 'PENDING'
      AND run_at <= NOW()
    ORDER BY priority DESC, created_at ASC
    LIMIT 1
    FOR UPDATE SKIP LOCKED
)
UPDATE background_jobs
SET status = 'RUNNING',
    started_at = NOW(),
    attempts = attempts + 1
FROM next_job
WHERE background_jobs.id = next_job.id
RETURNING background_jobs.*;
```

# Part IV: Scaling, Replication & Distributed Databases

## Chapter 11: Replication Topologies

```
Single-Leader Replication:
[ Client Writes ] ---> [ Primary (Leader) ] === WAL Stream ===> [ Read Replica 1 ]
                                           \== WAL Stream ===> [ Read Replica 2 ] <--- [ Client Reads ]
```

1. **Single-Leader (Primary-Replica):**
   * All writes go to 1 Primary; reads scale horizontally across Read Replicas.
   * **Asynchronous vs. Synchronous Replication:**
     * *Async (Default):* Primary commits immediately without waiting for replicas. Fast, but if Primary crashes, the last few milliseconds of writes may be lost (**RPO > 0**), and replicas experience **Replication Lag** (*Read-Your-Own-Writes* anomaly: user updates profile, refreshes page, hits lagging replica, and sees old profile!).
     * *Sync:* Primary waits for at least 1 replica to flush the WAL before returning `COMMIT OK`. Zero data loss (**RPO = 0**), at the cost of extra network round-trip latency.
2. **Multi-Leader (Active-Active Multi-Region):**
   * Accepts writes in both `US-East` and `EU-West` locally.
   * **Hard Problem:** Write conflicts (two users edit the same wiki title simultaneously in different regions). Resolved via **Last-Write-Wins (LWW)** (prone to silent data loss due to clock skew) or **CRDTs (Conflict-Free Replicated Data Types)**.
3. **Leaderless (Dynamo-Style: Cassandra, DynamoDB):**
   * Clients send writes and reads to $N$ replicas simultaneously. Strict consistency is achieved when **`R + W > N`** (e.g., $N = 3, W = 2, R = 2 \rightarrow 2 + 2 > 3$, guaranteeing at least one overlapping node holds the newest write).

## Chapter 12: Partitioning & Sharding

When a single database node exceeds vertical hardware limits (e.g., >5–10 TB of hot data or >100k writes/sec), split data horizontally across multiple independent nodes (**Shards**):

* **Range Sharding (`user_id 1–10M -> Shard 1`, `10M–20M -> Shard 2`):**
  * *Pro:* Efficient range scans.
  * *Con:* **Write Hotspots**—if sharded by `timestamp` or auto-increment ID, 100% of new traffic hits the single newest shard while older shards sit idle!
* **Hash Sharding (`hash(tenant_id) % num_shards`):**
  * *Pro:* Evenly distributes writes across all shards.
  * *Con:* Cross-shard queries (`SELECT * FROM orders WHERE status = 'FAILED'`) require expensive **Scatter-Gather** queries across every shard, and adding shards requires **Consistent Hashing** (virtual nodes) to avoid reshuffling 90% of existing keys.

## Chapter 13: CAP Theorem, PACELC & Distributed Consensus

* **CAP Theorem:** During a **Network Partition (`P`)** (when two datacenter racks cannot communicate), a distributed database must choose between:
  * **CP (Consistency over Availability):** Reject writes on the minority side of the partition so stale/divergent data is never served (e.g., `etcd`, Spanner, CockroachDB, HBase).
  * **AP (Availability over Consistency):** Keep accepting reads and writes on both sides and reconcile conflicts later (e.g., Cassandra, DynamoDB).
* **PACELC Theorem (More Realistic for Normal Operations):** Even when there is **no** partition (**E**lse), a system still trades off **Latency (`L`)** vs. **Consistency (`C`)** (e.g., waiting for cross-region Raft quorum adds 60ms latency to guarantee strong consistency).

# Part V: Production Optimization & Troubleshooting Playbook

## Chapter 14: Connection Pooling & Cache Stampede Prevention

### 14.1 Why Databases Hate Thousands of Direct App Connections

In PostgreSQL, **every client connection spawns a dedicated OS backend process** consuming \~5–10 MB of RAM plus context-switching overhead. If 200 microservice pods each open 50 connections (`10,000` connections total), PostgreSQL CPU collapses into lock/process thrashing.

* **The Fix (`PgBouncer` / `RDS Proxy` in Transaction Pooling Mode):** Thousands of app connections multiplex onto a small, fixed pool of **50–100 persistent physical database connections** (sized roughly to $2 \times \text{CPU Cores} + \text{Disk Spindles}$).

### 14.2 Preventing Cache Stampedes ("Thundering Herd")

Suppose a popular Redis cache key (`homepage:featured`) expires at `12:00:00`. At `12:00:01`, **5,000 concurrent requests** miss Redis simultaneously and hammer the primary SQL database with the exact same heavy query, crashing the DB!

* **Three Production Defenses:**
  1. **Request Coalescing (`singleflight` in Go):** Ensures only **1 goroutine** per pod executes the DB query while the other 499 waiting goroutines share its result.
  2. **Distributed Mutex Lock:** First worker acquires a short Redis lock (`SET lock:featured 1 NX PX 3000`) to recompute the cache while others serve slightly stale data.
  3. **Probabilistic Early Expiration (Jittered TTLs):** Add random jitter (`TTL = 300s + rand(0..60s)`) so keys never expire in synchronized waves.

## Chapter 15: Production Troubleshooting Playbook

### Scenario 1: Diagnosing a Sudden Slow Query (`EXPLAIN (ANALYZE, BUFFERS)`)

Never run `EXPLAIN` alone—always run **`EXPLAIN (ANALYZE, BUFFERS)`** (in a rolled-back transaction if testing writes!) to see *actual* row counts, execution times, and disk vs. RAM hits:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, total_cents
FROM orders
WHERE customer_id = 98123
ORDER BY created_at DESC
LIMIT 20;
```

* **Red Flags to Look For:**
  * `Seq Scan on orders` (scanning millions of rows instead of `Index Scan`).
  * `Rows Removed by Filter: 4,820,100` (missing a composite index column).
  * `Buffers: shared read=85000` vs. `shared hit=120` (cold cache / working set exceeds RAM Buffer Pool, causing heavy disk reads).
  * `Sort Method: external merge Disk: 420MB` (`work_mem` is too small, forcing sorts to spill onto slow temporary disk files!).

### Scenario 2: Database CPU 100% Due to Lock Contention (`pg_stat_activity`)

```sql
-- Find blocked queries AND the exact blocking session PID holding the lock in PostgreSQL
SELECT
    blocked.pid AS blocked_pid,
    blocked.query AS blocked_query,
    now() - blocked.query_start AS wait_duration,
    blocking.pid AS blocking_pid,
    blocking.state AS blocking_state,
    blocking.query AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking
  ON blocking.pid = ANY(pg_blocking_pids(blocked.pid));
```

* **Classic Culprit (`idle in transaction`):** An application opened `BEGIN;`, updated a hot row, and then made an external HTTP call to Stripe/AWS without committing—holding the row lock open for 30 seconds and blocking hundreds of other queries!
* **Fix:** Never make network calls inside an open SQL transaction, and set `idle_in_transaction_session_timeout = '10s'` globally on the database.

### Scenario 3: Integer Primary Key Exhaustion (`INT4` Overflow Outage)

* **Symptom:** Inserts suddenly fail across production with `ERROR: integer out of range`.
* **Root Cause:** Table Primary Key was defined as `SERIAL` (`int32`, max `2,147,483,647`) instead of `BIGSERIAL` (`int64`, max `9.22 × 10^18`). High-throughput tables hit 2.1 billion inserts surprisingly fast (especially with failed/rolled-back inserts still incrementing sequences!).
* **Fix:** **Always** use `BIGINT` / `BIGSERIAL` or time-ordered `UUIDv7` for Primary Keys from day one.