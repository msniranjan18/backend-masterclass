# PostgreSQL
**Complete Deep Dive: PostgreSQL Internals, High-Scale Architecture & Go Patterns**

## Table of Contents

1. **Part I: PostgreSQL Architecture & Process/Memory Model**

   * **Chapter 1: Process-Per-Connection Architecture, Postmaster & Background Workers**

   * **Chapter 2: Memory Architecture (`shared_buffers`, `work_mem`, `wal_buffers` & OS Page Cache)**

   * **Chapter 3: Production Schema Design (`BIGINT`/`UUIDv7`, `JSONB`, Partial & Expression Indexes)**

2. **Part II: Storage Engine, MVCC, WAL & `VACUUM` Internals**

   * **Chapter 4: Physical Page Layout (8 KB Pages, Line Pointers, Heap-Only Tuples `HOT` & `TOAST`)**

   * **Chapter 5: MVCC Under the Hood (`xmin`/`xmax`, Snapshot Isolation & `SSI`)**

   * **Chapter 6: Write-Ahead Logging (WAL), Checkpoints & Crash Recovery**

   * **Chapter 7: `AUTOVACUUM` Mastery, Index Bloat & Transaction ID (`XID`) Wraparound Prevention**

3. **Part III: Query Planner, Indexing Mastery & Execution Tuning**

   * **Chapter 8: Index Internals (`B-Tree`, `GIN`, `GiST`, `BRIN` & `INCLUDE` Covering Indexes)**

   * **Chapter 9: Reading `EXPLAIN (ANALYZE, BUFFERS)` Like a Pro (Scans, Joins & Memory Spills)**

   * **Chapter 10: Table Partitioning (`Range` / `Hash` Declarative Partitioning & Partition Pruning)**

4. **Part IV: Go Implementation (`pgx/v5`) — Basic to Production**

   * **Chapter 11: Level 1 — Production `pgxpool` Setup, Health Checks & Timeouts**

   * **Chapter 12: Level 2 — High-Throughput Bulk Ingestion (`CopyFrom`) & Batching (`pgx.Batch`)**

   * **Chapter 13: Level 3 — Transactional Job Queues (`SKIP LOCKED`), Serializable Retries & Keyset Pagination**

5. **Part V: High Availability, Connection Pooling & Production Outage Playbook**

   * **Chapter 14: Connection Pooling (`PgBouncer` Transaction Mode & Prepared Statement Traps)**

   * **Chapter 15: Streaming Replication, Logical Replication, `Patroni` Failover & Zero-Downtime DDL**

   * **Chapter 16: Production PostgreSQL Incident Playbook (Lock Queues, Replication Slot Disk Full & Slow Plans)**

# Part I: PostgreSQL Architecture & Process/Memory Model

## Chapter 1: Process-Per-Connection Architecture & Background Workers

Unlike MySQL or Go servers (which spawn lightweight threads/goroutines per connection), **PostgreSQL uses a multi-process architecture**:

```
                     [ Client Applications / PgBouncer ]
                                      |
                                (TCP / TLS)
                                      v
                        +---------------------------+
                        |   postmaster (PID 1000)   |  <-- Master Supervisor
                        +---------------------------+
                         /            |            \
                        v             v             v
              [ Backend 1001 ] [ Backend 1002 ] [ Backend 1003 ]  <-- 1 OS Process per Client!
                        \             |             /
                         +------------+------------+
                                      |
                                      v
              +-----------------------------------------------+
              |           Shared Memory (IPC)                 |
              |  [ shared_buffers ]  [ WAL Buffers ] [ Locks ]|
              +-----------------------------------------------+
               ^        ^             ^             ^
               |        |             |             |
        [ Checkpointer ] [ BGWriter ] [ WAL Writer ] [ Autovacuum Launcher ]

```

1. **`postmaster`:** The parent supervisor process listening on port `5432`. Whenever a new TCP connection arrives and authenticates, `postmaster` `fork()`s a dedicated **Backend Process** exclusively for that connection.

2. **Why Connection Pooling Is Mandatory:** Each Backend Process consumes **\~5–10 MB of private RAM** plus OS process table and snapshot-scanning overhead. At `5,000` direct connections, PostgreSQL wastes gigabytes of RAM and burns CPU scanning `PGPROC` arrays to compute MVCC snapshots. Always place **`PgBouncer`** in front of PostgreSQL so thousands of app connections multiplex onto **50–100 backend processes**.

3. **Core Background Processes:**

   * **`WAL Writer`:** Periodically flushes Write-Ahead Log records from `wal_buffers` to durable disk.

   * **`Background Writer (bgwriter)`:** Smoothly writes dirty pages from `shared_buffers` to disk in small batches so backends always find clean free buffers.

   * **`Checkpointer`:** Periodically creates recovery checkpoints by flushing all dirty buffers up to a specific WAL position (`LSN`).

   * **`Autovacuum Worker`:** Cleans up dead MVCC row versions, updates planner statistics (`ANALYZE`), and freezes old transaction IDs.

## Chapter 2: Memory Architecture (`shared_buffers`, `work_mem`, `wal_buffers`)

PostgreSQL splits memory into **Shared Memory** (allocated once at startup) and **Per-Backend Local Memory** (allocated dynamically per query):

| Parameter | Scope | Recommended Production Sizing | What Happens If Sized Wrong | 
| ----- | ----- | ----- | ----- | 
| **`shared_buffers`** | Global Shared RAM | **25% of total system RAM** (e.g., `16 GB` on a `64 GB` server). | Too small $\rightarrow$ excessive disk reads; too large (`>40%`) $\rightarrow$ double-buffering with Linux OS Page Cache and heavy checkpoint stalls. | 
| **`effective_cache_size`** | Planner Hint Only (allocates 0 RAM) | **75% of total system RAM** (`shared_buffers` + Linux OS Page Cache). | Tells the Query Planner how likely index/table pages are to already sit in RAM; too low causes planner to avoid Index Scans. | 
| **`work_mem`** | **Per-Sort / Per-Hash Operation** (NOT per connection!) | **`16 MB – 64 MB`** (set higher per-session for analytics). | Too small $\rightarrow$ sorts/hashes spill to slow disk (`external merge Disk`); **too large** (`1 GB`) $\rightarrow$ 100 concurrent queries running 4 sorts each allocate `400 GB` and trigger OS `OOMKill`! | 
| **`maintenance_work_mem`** | Global Maintenance (`VACUUM`, `CREATE INDEX`) | **`1 GB – 2 GB`** | Dramatically speeds up `CREATE INDEX CONCURRENTLY` and `VACUUM` dead-tuple cleanup. | 
| **`wal_buffers`** | Global Shared WAL Ring | **`64 MB`** (auto-tuned up to `16 MB` by default). | Prevents high-concurrency write bursts from waiting on WAL buffer space. | 

## Chapter 3: Production Schema Design Best Practices

### 3.1 Primary Keys: `BIGINT` & Time-Ordered `UUIDv7` vs. Random `UUIDv4`

* **Never use `INT` / `SERIAL` (32-bit):** Max value is `2.14 billion`—high-volume tables hit `integer out of range` outages unexpectedly. Always use **`BIGINT GENERATED ALWAYS AS IDENTITY`**.

* **Why Random `UUIDv4` Hurts B-Tree Indexes:** Random UUIDs insert keys into random leaf pages across the entire B-Tree index, causing **50% page fragmentation**, constant random disk I/O, and massive WAL write amplification (Full Page Writes).

* **Best of Both Worlds (`UUIDv7`):** Embeds a 48-bit millisecond Unix timestamp in the most significant bits followed by random bits—giving globally unique, unguessable IDs that insert **sequentially at the right edge of the B-Tree** just like `BIGINT`!

### 3.2 `JSONB` with `GIN` Indexes (Hybrid Relational + Document)

Use strict relational columns for core entities and constraints, and `JSONB` (binary decomposed JSON) for dynamic attributes:

```
CREATE TABLE events (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id   BIGINT NOT NULL,
    event_type  TEXT NOT NULL,
    payload     JSONB NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- jsonb_path_ops indexes containment (@>) queries using 3x less disk space than default GIN
CREATE INDEX idx_events_payload_gin ON events USING GIN (payload jsonb_path_ops);

-- Query uses the GIN index automatically:
SELECT id, created_at FROM events WHERE payload @> '{"status": "failed", "region": "ap-south-1"}';

```

# Part II: Storage Engine, MVCC, WAL & `VACUUM` Internals

## Chapter 4: Physical Page Layout (8 KB Pages, `HOT` Updates & `TOAST`)

Every PostgreSQL table and index is stored as an array of **8 KB (`8192-byte`) pages**:

```
+-------------------------------------------------------------------+
| PageHeader (24B): pd_lsn (last WAL write), pd_lower, pd_upper     |
+-------------------------------------------------------------------+
| Line Pointers (4B each): [lp1 -> offset 8100] [lp2 -> offset 7980]|
+-------------------------------------------------------------------+
|                     <--- Free Space --->                          |
+-------------------------------------------------------------------+
|                                   [ Tuple 2 ] [ Tuple 1 (Row) ]   |
+-------------------------------------------------------------------+

```

1. **HOT (Heap-Only Tuple) Updates:**

   * Secondary indexes point to `(PageNumber, LinePointer)` rather than physical byte offsets.

   * When an `UPDATE` modifies **only non-indexed columns** AND the new row version fits inside the **same 8 KB page**, PostgreSQL chains `lp1 -> Tuple 1 -> Tuple 2` inside that page and **skips updating every secondary index on the table**!

   * **Tuning Trick:** On frequently updated tables, set `ALTER TABLE user_sessions SET (fillfactor = 70);` so 30% of every 8 KB page stays reserved for fast in-page HOT updates.

2. **TOAST (Oversized Columns):**

   * Rows cannot span across 8 KB pages. Columns larger than **\~2 KB** (`TEXT`, `BYTEA`, `JSONB`) are automatically compressed (`LZ4`) and chunked into a hidden `pg_toast` table, leaving an 18-byte pointer in the main row—keeping `SELECT` scans on metadata columns tiny and fast.

## Chapter 5: MVCC Under the Hood (`xmin`/`xmax` & Snapshot Isolation)

In PostgreSQL, **readers never block writers, and writers never block readers**:

* Every physical row tuple carries hidden system header fields:

  * **`xmin`:** Transaction ID (`XID`) that inserted this row version.

  * **`xmax`:** Transaction ID (`XID`) that deleted or updated this row version (`0` if still live).

* When Transaction `502` updates a row created by Transaction `410`:

  1. PostgreSQL stamps the existing row with `xmax = 502` (marking it dead for transactions after `502`).

  2. PostgreSQL appends a new row version with `xmin = 502, xmax = 0`.

* Any concurrent `SELECT` running with snapshot `500` simply checks `xmin <= 500` and `(xmax == 0 OR xmax > 500)`—seeing the older version cleanly with **zero read locks**.

## Chapter 6: Write-Ahead Logging (WAL), Checkpoints & Crash Recovery

1. **WAL Durability:** Every change is first appended to sequential 16 MB WAL segment files (`pg_wal/`) and flushed via `fsync()` before `COMMIT` returns.

2. **Full Page Writes (`full_page_writes = on`):** The first time an 8 KB data page is modified after a Checkpoint, PostgreSQL writes the **entire 8 KB page image** into the WAL. Why? Because OS writes are 4 KB blocks while Postgres pages are 8 KB—if power fails mid-write, a "torn page" on disk is repaired cleanly from the full 8 KB image in the WAL!

3. **Tuning Checkpoints to Prevent I/O Spikes:**

   * Set `max_wal_size = '16GB'` and `checkpoint_completion_target = 0.9` so PostgreSQL spreads dirty-page disk flushes smoothly across 90% of the time between checkpoints rather than saturating NVMe bandwidth in sudden bursts.

## Chapter 7: `AUTOVACUUM` Mastery & XID Wraparound Prevention

Because MVCC leaves dead row versions behind on updates/deletes, **`AUTOVACUUM`** is essential for three jobs:

1. **Reclaiming Dead Tuples:** Marks dead space inside 8 KB pages as reusable in the **Free Space Map (FSM)** (note: `VACUUM` returns space for reuse by future inserts/updates on that table; it does not shrink file size back to the OS unless `VACUUM FULL` or `pg_repack` is run).

2. **Updating the Visibility Map (`VM`):** Marks pages where 100% of rows are visible to all transactions as **All-Visible**—allowing Index-Only Scans to skip heap page checks completely!

3. **Freezing Old Transaction IDs (`VACUUM FREEZE`):** Marks rows older than `vacuum_freeze_min_age` with a permanent `FrozenXID` bit so 32-bit transaction counters (`~4.2 billion` max) never wrap around into the future and hide committed data.

### Production Tuning for Large Tables (100M+ Rows):

By default, `AUTOVACUUM` triggers when **20% of a table** (`autovacuum_vacuum_scale_factor = 0.2`) has changed. On a 500-million-row table, 20% means waiting for **100 million dead rows** before vacuuming! Override per large table:

```
ALTER TABLE high_churn_orders SET (
    autovacuum_vacuum_scale_factor = 0.01,   -- Trigger at 1% dead rows instead of 20%
    autovacuum_analyze_scale_factor = 0.005, -- Refresh planner stats at 0.5% change
    autovacuum_vacuum_cost_limit = 2000      -- Allow faster I/O throughput during cleanup
);

```

# Part III: Query Planner, Indexing Mastery & Execution Tuning

## Chapter 8: Choosing the Right PostgreSQL Index Type

| Index Type | Internal Structure | Best Use Case | 
| ----- | ----- | ----- | 
| **`B-Tree` (Default)** | Balanced sorted tree | Equality (`=`), ranges (`<`, `>`, `BETWEEN`), sorting (`ORDER BY`), prefix `LIKE 'abc%'`. | 
| **`GIN` (Generalized Inverted Index)** | Posting lists / trees per element | `JSONB` containment (`@>`), array overlap (`&&`), Full-Text Search (`tsvector`). *(Slower writes; uses `fastupdate` pending list).* | 
| **`GiST` (Generalized Search Tree)** | Balanced R-Tree / predicate tree | Geospatial PostGIS queries, IP ranges (`inet`), Exclusion Constraints (`EXCLUDE USING gist` to prevent overlapping bookings!). | 
| **`BRIN` (Block Range Index)** | Stores only `(min, max)` per 128-page (1 MB) block range | **Massive append-only time-series / log tables** correlated with physical disk order (`created_at`). **1000x smaller** than a B-Tree! | 

### Partial Indexes & Covering Indexes (`INCLUDE`)

```
-- 1. Partial Index: Only indexes the 0.5% of rows that are 'PENDING' or 'FAILED'!
-- Tiny index size, stays 100% in RAM, zero index overhead on 'COMPLETED' rows.
CREATE INDEX idx_jobs_active_queue
ON background_jobs (priority DESC, created_at ASC)
WHERE status IN ('PENDING', 'RETRYING');

-- 2. Covering Index (INCLUDE): Enables Index-Only Scans without touching table heap pages
CREATE INDEX idx_orders_user_covering
ON orders (user_id, created_at DESC)
INCLUDE (status, total_cents);

```

## Chapter 9: Reading `EXPLAIN (ANALYZE, BUFFERS)` Like a Pro

Always inspect queries with **`EXPLAIN (ANALYZE, BUFFERS)`** to compare planner estimates against reality:

```
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.id, o.total_cents
FROM orders o
WHERE o.user_id = 42 AND o.status = 'PAID'
ORDER BY o.created_at DESC
LIMIT 20;

```

### Key Diagnostic Signals in Execution Plans:

1. **Row Estimate Mismatch (`rows=1` estimated vs. `rows=450000` actual):** Table statistics are stale or columns are correlated. Run `ANALYZE orders;` or create extended statistics (`CREATE STATISTICS s1 (dependencies) ON city, zip_code FROM addresses;`).

2. **`Buffers: shared hit=120 read=94500`:** `hit` = served from `shared_buffers` RAM; `read` = fetched from OS/disk. High `read` count indicates missing indexes or working set exceeding RAM.

3. **`Rows Removed by Filter: 1,240,000`:** PostgreSQL fetched 1.24 million rows from an index/table only to throw them away in CPU! Add the filtered column into a composite index.

4. **`Sort Method: external merge Disk: 312400kB`:** Sort spilled to temporary disk files because `work_mem` was too small.

## Chapter 10: Declarative Table Partitioning

When a table exceeds **100–200 GB** or requires dropping historical retention data (`DROP TABLE` instead of expensive `DELETE` + `VACUUM`), use **Declarative Range Partitioning**:

```
CREATE TABLE audit_logs (
    id          BIGINT GENERATED ALWAYS AS IDENTITY,
    tenant_id   BIGINT NOT NULL,
    action      TEXT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE (created_at);

CREATE TABLE audit_logs_2026_01 PARTITION OF audit_logs
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

CREATE TABLE audit_logs_2026_02 PARTITION OF audit_logs
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

```

* **Partition Pruning:** Queries with `WHERE created_at >= '2026-02-10'` automatically skip scanning `audit_logs_2026_01` completely.

* **Instant Retention Cleanup:** `DROP TABLE audit_logs_2025_01;` drops 50 GB of expired logs in **< 10ms** with zero `VACUUM` bloat!

# Part IV: Go Implementation (`pgx/v5`) — Basic to Production

In Go, always prefer **`github.com/jackc/pgx/v5`** (`pgxpool`) over `database/sql`—`pgx` speaks PostgreSQL's native binary wire protocol directly, avoids `interface{}` boxing allocations, supports PostgreSQL-specific types (`JSONB`, arrays, `COPY`), and exposes lifecycle hooks.

## Chapter 11: Level 1 — Production `pgxpool` Configuration

```
package pgkit

import (
	"context"
	"fmt"
	"time"

	"github.com/jackc/pgx/v5"
	"github.com/jackc/pgx/v5/pgxpool"
)

func NewProductionPool(ctx context.Context, connString string) (*pgxpool.Pool, error) {
	cfg, err := pgxpool.ParseConfig(connString)
	if err != nil {
		return nil, fmt.Errorf("parse pgx config: %w", err)
	}

	// 1. Pool Sizing (keep total connections across all pods within PgBouncer/DB limits)
	cfg.MaxConns = 25
	cfg.MinConns = 5
	cfg.MaxConnLifetime = 30 * time.Minute
	cfg.MaxConnIdleTime = 5 * time.Minute
	cfg.HealthCheckPeriod = 30 * time.Second

	// 2. Network & Session Safeguards set on every new connection
	cfg.ConnConfig.ConnectTimeout = 5 * time.Second
	cfg.ConnConfig.RuntimeParams["statement_timeout"] = "15000"                  // 15s max query runtime
	cfg.ConnConfig.RuntimeParams["idle_in_transaction_session_timeout"] = "10000" // 10s max open tx idle time
	cfg.ConnConfig.RuntimeParams["lock_timeout"] = "3000"                        // 3s max wait for row/table locks

	// Note: If routing through PgBouncer in Transaction Pooling mode, set:
	// cfg.ConnConfig.DefaultQueryExecMode = pgx.QueryExecModeSimpleProtocol

	cfg.AfterConnect = func(ctx context.Context, conn *pgx.Conn) error {
		// Optional: register custom types or verify session settings
		return nil
	}

	pool, err := pgxpool.NewWithConfig(ctx, cfg)
	if err != nil {
		return nil, fmt.Errorf("create pgx pool: %w", err)
	}

	pingCtx, cancel := context.WithTimeout(ctx, 3*time.Second)
	defer cancel()
	if err := pool.Ping(pingCtx); err != nil {
		pool.Close()
		return nil, fmt.Errorf("initial database ping failed: %w", err)
	}

	return pool, nil
}

```

## Chapter 12: Level 2 — Bulk Ingestion (`CopyFrom`) & Network Batching (`pgx.Batch`)

* **`pgx.Batch`:** Pipelines multiple distinct SQL queries in **one single network round-trip** (eliminating network RTT overhead).

* **`pool.CopyFrom`:** Uses PostgreSQL's binary `COPY` streaming protocol to ingest **100,000+ rows/second**—10x–20x faster than multi-row `INSERT` statements!

```
package pgkit

import (
	"context"
	"fmt"
	"time"

	"github.com/jackc/pgx/v5"
	"github.com/jackc/pgx/v5/pgxpool"
)

type MetricRow struct {
	ServiceName string
	Endpoint    string
	LatencyMs   int32
	RecordedAt  time.Time
}

// BulkIngestMetrics uses PostgreSQL's native binary COPY protocol for maximum write throughput.
func BulkIngestMetrics(ctx context.Context, pool *pgxpool.Pool, rows []MetricRow) (int64, error) {
	copyCount, err := pool.CopyFrom(
		ctx,
		pgx.Identifier{"service_metrics"},
		[]string{"service_name", "endpoint", "latency_ms", "recorded_at"},
		pgx.CopyFromSlice(len(rows), func(i int) ([]any, error) {
			return []any{
				rows[i].ServiceName,
				rows[i].Endpoint,
				rows[i].LatencyMs,
				rows[i].RecordedAt,
			}, nil
		}),
	)
	if err != nil {
		return 0, fmt.Errorf("bulk copy metrics failed: %w", err)
	}
	return copyCount, nil
}

```

## Chapter 13: Level 3 — Keyset Pagination & Transactional Worker Queue (`SKIP LOCKED`)

### 13.1 $O(\log N)$ Keyset (Cursor) Pagination vs. Slow `OFFSET`

`LIMIT 20 OFFSET 500000` forces PostgreSQL to fetch and discard 500,020 rows on every request. **Keyset pagination** uses a composite index `(created_at DESC, id DESC)` to jump directly to the cursor in $O(\log N)$ time:

```
package pgkit

import (
	"context"
	"fmt"
	"time"

	"github.com/jackc/pgx/v5/pgxpool"
)

type OrderSummary struct {
	ID          int64
	CustomerID  int64
	TotalCents  int64
	CreatedAt   time.Time
}

// ListCustomerOrdersKeyset fetches a page of orders in O(log N) time regardless of page depth.
func ListCustomerOrdersKeyset(
	ctx context.Context,
	pool *pgxpool.Pool,
	customerID int64,
	cursorCreatedAt *time.Time,
	cursorID *int64,
	limit int,
) ([]OrderSummary, error) {
	var (
		query string
		args  []any
	)

	if cursorCreatedAt == nil || cursorID == nil {
		query = `
			SELECT id, customer_id, total_cents, created_at
			FROM orders
			WHERE customer_id = $1
			ORDER BY created_at DESC, id DESC
			LIMIT $2`
		args = []any{customerID, limit}
	} else {
		// Tuple comparison uses composite index (customer_id, created_at DESC, id DESC) directly!
		query = `
			SELECT id, customer_id, total_cents, created_at
			FROM orders
			WHERE customer_id = $1
			  AND (created_at, id) < ($2, $3)
			ORDER BY created_at DESC, id DESC
			LIMIT $4`
		args = []any{customerID, *cursorCreatedAt, *cursorID, limit}
	}

	rows, err := pool.Query(ctx, query, args...)
	if err != nil {
		return nil, fmt.Errorf("query orders keyset: %w", err)
	}
	defer rows.Close()

	var results []OrderSummary
	for rows.Next() {
		var o OrderSummary
		if err := rows.Scan(&o.ID, &o.CustomerID, &o.TotalCents, &o.CreatedAt); err != nil {
			return nil, err
		}
		results = append(results, o)
	}
	return results, rows.Err()
}

```

# Part V: High Availability, Connection Pooling & Outage Playbook

## Chapter 14: `PgBouncer` Transaction Pooling & Prepared Statement Traps

In **`PgBouncer` Transaction Pooling mode** (`pool_mode = transaction`), a backend PostgreSQL connection is assigned to a client only for the duration of a single `BEGIN ... COMMIT` transaction and immediately returned to the pool for other clients:

* **Critical Trap (`Prepared Statements`):** Because PostgreSQL prepared statements are scoped to a *specific physical backend process*, executing a named prepared statement on Connection #1 and later executing it on Connection #2 fails with `ERROR: prepared statement "stmt_1" does not exist`!

* **The Fix:** Either configure `max_prepared_statements` in modern `PgBouncer` (1.21+ natively tracks and maps prepared statements across backend connections!), or use `pgx.QueryExecModeSimpleProtocol` / `QueryExecModeExec` in `pgx`.

## Chapter 15: Streaming Replication, `Patroni` HA & Zero-Downtime DDL

1. **High Availability (`Patroni` + `etcd` + `HAProxy`):**

   * PostgreSQL does not include built-in automatic failover out of the box. Production clusters run **Patroni** agents alongside every PostgreSQL node, coordinating a distributed Leader Lease inside **`etcd`** (or Consul/K8s API).

   * If the Primary crashes, Patroni promotes the replica with the highest WAL `LSN` within **\~10 seconds**, fences the old primary to prevent split-brain, and `HAProxy` routes writes to the new primary automatically.

2. **Zero-Downtime DDL Checklist:**

   * Always set `SET lock_timeout = '2s';` before running any `ALTER TABLE` so a DDL statement waiting behind a slow query never blocks incoming traffic in PostgreSQL's FIFO lock queue.

   * Always use `CREATE INDEX CONCURRENTLY` and `ALTER TABLE ... ADD CONSTRAINT ... NOT VALID` followed by `VALIDATE CONSTRAINT`.

## Chapter 16: Production PostgreSQL Outage Playbook

| Production Outage Symptom | Root Cause | Immediate Diagnosis & Fix | 
| ----- | ----- | ----- | 
| **All queries stall (`waiting on Lock`), traffic piles up** | Long `idle in transaction` session holding a row/table lock, OR a DDL migration stuck in the FIFO lock queue. | Query `pg_stat_activity` + `pg_blocking_pids(pid)` to find the root blocker PID and run `SELECT pg_terminate_backend(<pid>);`. Enforce `idle_in_transaction_session_timeout = '10s'`. | 
| **Primary disk fills to 100% in `pg_wal/`** | Abandoned/crashed Logical Replication Slot or offline Standby replica preventing WAL segment recycling. | Query `pg_replication_slots` for large `pg_wal_lsn_diff`; drop dead slots via `pg_drop_replication_slot(...)` and set `max_slot_wal_keep_size = '50GB'`. | 
| **Sudden 10x query slowdown after bulk load/delete** | Stale planner statistics (`ANALYZE` hasn't run) or heavy table/index bloat from delayed `AUTOVACUUM`. | Run `ANALYZE <table_name>;` immediately; rebuild bloated indexes online using `REINDEX INDEX CONCURRENTLY <idx>;`. | 
| **Read Replica fails queries with `canceling statement due to conflict with recovery`** | Long analytical `SELECT` running on a Read Replica while Primary `VACUUM` removes row versions the replica query still needs. | Enable `hot_standby_feedback = on` on the replica (tells Primary's `VACUUM` not to prune tuples still visible to active replica snapshots). | 



### creating a PostgreSQL DB 
#### 1. Create a New Database (Optional)

If you want a dedicated database instead of using the default `postgres` database:

{% code title="" overflow="wrap" lineNumbers="true" expandable="true" %}
```plsql
CREATE DATABASE bookstore;
\c bookstore
```
{% endcode %}

#### 2. Schema Definition (PostgreSQL Syntax)

Key conversions from MySQL to PostgreSQL:

* `AUTO_INCREMENT` $$ $\rightarrow$ $$ `SERIAL` (or `GENERATED ALWAYS AS IDENTITY`)
*   `DROP TABLE ... CASCADE` to cleanly remove dependent foreign keys<br>

    <pre class="language-plsql" data-title="" data-overflow="wrap" data-line-numbers data-expandable="true"><code class="lang-plsql">DROP TABLE IF EXISTS books CASCADE;
    DROP TABLE IF EXISTS authors CASCADE;
    DROP TABLE IF EXISTS categories CASCADE;

    CREATE TABLE authors (
        id SERIAL PRIMARY KEY,
        name VARCHAR(100) NOT NULL,
        country VARCHAR(50) NOT NULL
    );

    CREATE TABLE categories (
        id SERIAL PRIMARY KEY,
        name VARCHAR(50) NOT NULL
    );

    CREATE TABLE books (
        id SERIAL PRIMARY KEY,
        title VARCHAR(255) NOT NULL,
        price NUMERIC(6,2) NOT NULL,
        author_id INT REFERENCES authors(id) ON DELETE SET NULL,
        category_id INT REFERENCES categories(id) ON DELETE SET NULL,
        published_year INT
    );
    </code></pre>

#### 3. Seed Data Script

Run this block directly in `psql`:

{% code title="" overflow="wrap" lineNumbers="true" expandable="true" %}
```plsql
-- 1. Seed Categories (10 records)
INSERT INTO categories (name) VALUES 
('Programming'), ('Science Fiction'), ('Databases'), ('DevOps'), 
('Design'), ('History'), ('Philosophy'), ('Business'), ('Networking'), ('Security');

-- 2. Seed 100 Authors
-- Uses generate_series and array subscripting to simulate ELT(RAND())
INSERT INTO authors (name, country)
SELECT 
    'Author_' || i,
    (ARRAY['USA', 'India', 'UK', 'Germany'])[floor(random() * 4 + 1)::int]
FROM generate_series(1, 100) AS i;

-- 3. Seed 10,000 Books
-- Fast bulk set-generation
INSERT INTO books (title, price, author_id, category_id, published_year)
SELECT 
    'Book Title #' || i,
    round((10 + (random() * 90))::numeric, 2),
    floor(random() * 100 + 1)::int,   -- Random author_id from 1 to 100
    floor(random() * 10 + 1)::int,    -- Random category_id from 1 to 10
    floor(2000 + (random() * 26))::int -- Random year between 2000 and 2025
FROM generate_series(1, 10000) AS i;
```
{% endcode %}

<figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

#### 4. Verification Queries:

{% code title="" overflow="wrap" lineNumbers="true" expandable="true" %}
```plsql
SELECT count(*) FROM categories;  -- Output: 10
SELECT count(*) FROM authors;     -- Output: 100
SELECT count(*) FROM books;       -- Output: 10000

-- Sample check
SELECT 
    b.id, 
    b.title, 
    b.price, 
    a.name AS author, 
    a.country, 
    c.name AS category, 
    b.published_year
FROM books b
JOIN authors a ON b.author_id = a.id
JOIN categories c ON b.category_id = c.id
LIMIT 5;
```
{% endcode %}

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

### Indexes:

#### Baseline Query Analysis (Without Indexes)

Foreign keys in PostgreSQL do not automatically create indexes on referencing columns. Running filter, sort, or join queries on `books` defaults to a Sequential Scan (scanning every row).

Run `EXPLAIN ANALYZE` on an unindexed query:

SQL

```plsql
EXPLAIN ANALYZE
SELECT b.title, b.price, a.name AS author, c.name AS category
FROM books b
JOIN authors a ON b.author_id = a.id
JOIN categories c ON b.category_id = c.id
WHERE b.author_id = 42 
  AND b.price > 50.00
ORDER BY b.price DESC;
```

Output:<br>

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

#### Creating Relevant Indexes

{% code title="" overflow="wrap" lineNumbers="true" expandable="true" %}
```plsql
-- 1. Index on Foreign Keys (Crucial for JOINs and WHERE clauses on relations)
CREATE INDEX idx_books_author_id ON books(author_id);
CREATE INDEX idx_books_category_id ON books(category_id);

-- 2. Composite Index (For multi-column filter + sort queries: author_id and price)
CREATE INDEX idx_books_author_price ON books(author_id, price DESC);

-- 3. Partial Index (Useful if querying a specific frequent subset, e.g., recent books)
CREATE INDEX idx_books_recent ON books(published_year) WHERE published_year >= 2020;
```
{% endcode %}

<figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

#### Evaluating Performance with EXPLAIN ANALYZE

Re-run the previous query to observe the index plan:

{% code title="" overflow="wrap" lineNumbers="true" expandable="true" %}
```plsql
EXPLAIN (ANALYZE, BUFFERS)
SELECT b.title, b.price, a.name AS author, c.name AS category
FROM books b
JOIN authors a ON b.author_id = a.id
JOIN categories c ON b.category_id = c.id
WHERE b.author_id = 42 
  AND b.price > 50.00
ORDER BY b.price DESC;
```
{% endcode %}

output:

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

**Key Metrics to Check in EXPLAIN ANALYZE:**

| **Metric**             | **Target / Good Indicator**                            | **Description**                                                                 |
| ---------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------- |
| Scan Type              | `Index Scan` / `Index Only Scan` / `Bitmap Index Scan` | Avoids costly `Seq Scan` (full table read).                                     |
| Actual Time            | Lower total runtime (`execution time: < 1ms`)          | Real elapsed execution time measured during the run.                            |
| Buffers                | High `shared hit`, zero/low `shared read`              | Data served from shared memory cache rather than disk/flash storage.            |
| Rows Removed by Filter | As close to `0` as possible                            | Indicates the index filtered rows directly instead of filtering them post-read. |

#### **Inspecting Index Sizes**

{% code title="" overflow="wrap" lineNumbers="true" expandable="true" %}
```plsql
SELECT
    indexname,
    pg_size_pretty(pg_relation_size(indexname::regclass)) AS index_size
FROM pg_indexes
WHERE tablename = 'books';
```
{% endcode %}

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

#### Terminal & Connection Commands

* `psql -U <username> -d <database>`: Connect to a specific database as a specific user.
* `psql -h <host> -p <port> -U <username> -d <database>`: Connect to a remote or custom-port database.
* `pg_ctl -D <data_dir> start|stop|restart|status`: Control the background server process from the she

**Essential `psql` Meta-Commands (Interactive Shell)**

Run these directly inside the `psql` prompt (prefixed with `\`):

| **Command**             | **Action**                                                                  |
| ----------------------- | --------------------------------------------------------------------------- |
| `\l` or `\l+`           | List all databases (with sizes and access permissions)                      |
| `\c <database>`         | Connect / switch to another database                                        |
| `\dt` or `\dt+`         | List all tables in current database                                         |
| `\d <table_name>`       | Describe table schema, columns, types, and constraints                      |
| `\d+ <table_name>`      | Describe table with extra details (indexes, foreign keys, storage)          |
| `\di`                   | List all indexes                                                            |
| `\df`                   | List all stored functions / procedures                                      |
| `\du`                   | List all users and their assigned roles                                     |
| `\dn`                   | List all schemas                                                            |
| `\x`                    | Toggle expanded table view (rotates columns to rows, great for wide tables) |
| `\timing`               | Toggle query execution time display                                         |
| `\i <path/to/file.sql>` | Execute a local `.sql` script file                                          |
| `\q`                    | Quit / exit `psql`                                                          |

{% code title="" overflow="wrap" lineNumbers="true" expandable="true" %}
```plsql
-- Database, User & Permission Management (SQL)
-- Create & Drop Databases
CREATE DATABASE dev_db;
DROP DATABASE IF EXISTS dev_db;

-- User Management
CREATE USER app_user WITH ENCRYPTED PASSWORD 'secret_password';
ALTER USER app_user WITH SUPERUSER;
DROP USER IF EXISTS app_user;

-- Grants & Permissions
GRANT ALL PRIVILEGES ON DATABASE dev_db TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;

-- Schema Inspection & Table Diagnostics (SQL)
-- Check active connections & running queries
SELECT pid, usename, client_addr, state, query, age(clock_timestamp(), query_start) 
FROM pg_stat_activity 
WHERE state != 'idle';

-- Terminate / kill a stuck query by PID
SELECT pg_terminate_backend(<pid>);

-- Check table and index disk usage
SELECT 
    relname AS object_name,
    pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
    pg_size_pretty(pg_relation_size(relid)) AS table_size,
    pg_size_pretty(pg_indexes_size(relid)) AS index_size
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC;
```
{% endcode %}

{% code title="" overflow="wrap" lineNumbers="true" expandable="true" %}
```bash
# Backup & Restore (Shell Commands)
# Export single database to plain SQL text
pg_dump -U <username> -d <database> > backup.sql

# Export in custom compressed format (faster, supports parallel restore)
pg_dump -U <username> -Fc <database> > backup.dump

# Restore from plain SQL file
psql -U <username> -d <target_db> < backup.sql

# Restore from compressed format
pg_restore -U <username> -d <target_db> -v backup.dump
```
{% endcode %}
