# Kafka
**Complete Guide to Apache Kafka Internals & Go Implementation: From Simple Demo to Production**

## Table of Contents

1. **Part I: How Kafka Actually Works Under the Hood (Simple Mental Models + Deep Internals)**
   * **Chapter 1: Core Architecture — Brokers, Topics, Partitions & Append-Only Logs**
   * **Chapter 2: Replication, ISR (In-Sync Replicas), `acks` & Durability Guarantees**
   * **Chapter 3: Consumer Groups, Offsets, Rebalancing & Cooperative Sticky Assignors**
   * **Chapter 4: Why Kafka Is So Fast — Zero-Copy (`sendfile`), Page Cache & Sequential Disk I/O**

2. **Part II: Go Kafka Implementation — From Simple Demo to Production (`franz-go`)**
   * **Chapter 5: Choosing a Go Kafka Client (`franz-go` vs. `sarama` vs. `kafka-go`)**
   * **Chapter 6: Level 1 — Simple Producer & Consumer Demo (Getting Started)**
   * **Chapter 7: Level 2 — Production Producer (Batching, Compression, Idempotency & Ordering)**
   * **Chapter 8: Level 3 — Production Consumer (Manual Offset Commits, Rebalance Hooks & Worker Pools)**

3. **Part III: Advanced Distributed Patterns in Production**
   * **Chapter 9: Dead Letter Queues (DLQ), Non-Blocking Retries & Poison Pill Handling**
   * **Chapter 10: The Transactional Outbox Pattern & Exactly-Once Semantics (EOS)**

---

# Part I: How Kafka Actually Works Under the Hood

## Chapter 1: Core Architecture — Brokers, Topics, Partitions & Append-Only Logs

Unlike traditional message queues (such as RabbitMQ) that delete a message as soon as a consumer reads it, **Apache Kafka is a distributed, append-only commit log**.

### 1.1 Topics and Partitions (How Kafka Scales)

* **Topic:** A logical category or feed name where events are published (e.g., `orders.events`).
* **Partition:** A topic is split into multiple numbered **Partitions** (`Partition 0`, `Partition 1`, `Partition 2`).
  * Each partition is an **ordered, immutable sequence of records** saved on disk as log segment files (`.log`, `.index`, `.timeindex`).
  * **Ordering Guarantee:** Kafka **only** guarantees message ordering **within a single partition**, never across the whole topic.
  * **Partition Key Routing:** When a producer sends a message with a key (e.g., `Key: "customer_42"`), Kafka hashes the key (`murmur2(key) % num_partitions`). Every event for `"customer_42"` always lands in the exact same partition, preserving strict chronological order per customer while scaling horizontally across partitions.

```text
Topic: "orders.events" (3 Partitions)
Partition 0: [Offset 0] -> [Offset 1] -> [Offset 2] -> (new writes append here)
Partition 1: [Offset 0] -> [Offset 1] -> [Offset 2] -> [Offset 3]
Partition 2: [Offset 0] -> [Offset 1]
```

### 1.2 Brokers & KRaft (Metadata Without ZooKeeper)

* **Broker:** A single Kafka server node that stores partition data on disk and serves read/write requests.
* **KRaft Mode:** Modern Kafka (3.3+ and Kafka 4.x) completely eliminated Apache ZooKeeper. Instead, a subset of Kafka brokers run an internal Raft consensus quorum (**KRaft Controllers**) to manage cluster metadata, partition leadership, and topic configurations with sub-second failover.

---

## Chapter 2: Replication, ISR (In-Sync Replicas), `acks` & Durability Guarantees

Servers crash and disks fail. Kafka protects your data by replicating each partition across multiple brokers (typically `Replication Factor = 3`).

### 2.1 Leader, Followers, and the ISR

* **Partition Leader:** Every partition has **one Leader broker** and **$N-1$ Follower brokers**. All producer writes and consumer reads go through the Leader (unless Follower Fetching is explicitly enabled for cross-AZ cost savings).
* **ISR (In-Sync Replicas):** The set of follower replicas that are completely caught up with the Leader (within `replica.lag.time.max.ms`).
* **High Watermark (HW):** The offset of the last message that has been safely replicated to **all** replicas in the ISR. Consumers are **never allowed** to read messages past the High Watermark—preventing consumers from seeing uncommitted data that might vanish if the Leader crashes.

### 2.2 Producer `acks` & `min.insync.replicas` (Preventing Data Loss)

When your Go producer sends a batch of records, `acks` controls when the broker replies "Success":

1. **`acks=0` (Fire and Forget):** Producer doesn't wait for any broker acknowledgment. Maximum speed, **high risk of data loss**.
2. **`acks=1` (Leader Only):** Leader writes to its local OS page cache and replies immediately before followers copy the data. If the Leader crashes 1 millisecond later, **those messages are permanently lost**.
3. **`acks=all` (`-1`) (Full ISR Durability):** The Leader waits until **every replica in the ISR** confirms it has written the batch before acknowledging the producer.

> **Production Golden Rule for Zero Data Loss:**
> Set `Replication Factor = 3`, `min.insync.replicas = 2` on the topic, and `acks = all` on the producer. Even if 1 broker dies mid-write, 2 copies are safely persisted. If 2 brokers die simultaneously, Kafka rejects writes with `NotEnoughReplicasException` rather than risking silent data loss.

---

## Chapter 3: Consumer Groups, Offsets, Rebalancing & Cooperative Sticky Assignors

### 3.1 How Consumer Groups Parallelize Work

* **Consumer Group (`group.id`):** Multiple instances of your Go service share the same `group.id`. Kafka divides the topic's partitions evenly among the active instances in that group.
* **Scaling Rule:** Each partition can be read by **at most one consumer** inside the same Consumer Group at any moment.
  * If a topic has **6 partitions** and you run **3 Go pods**, each pod reads **2 partitions**.
  * If you scale to **8 Go pods**, 6 pods read 1 partition each, and **2 pods sit completely idle**. Therefore, **Partition Count = Maximum Consumer Concurrency**.

### 3.2 Offsets: Consumer Position Tracking

An **Offset** is simply a sequential integer (`0, 1, 2, ...`) uniquely identifying each record in a partition. Consumers periodically save ("commit") their latest processed offset to an internal compacted Kafka topic named `__consumer_offsets`. If a pod restarts, it reads its last committed offset from `__consumer_offsets` and resumes right where it left off.

### 3.3 Rebalancing: Eager ("Stop-The-World") vs. Cooperative Sticky

Whenever a pod joins, crashes, or deploys, Kafka triggers a **Rebalance** to reassign partitions:

1. **Eager Rebalance (`Range` / `RoundRobin`):** Every consumer in the group **stops reading all partitions**, revokes everything, waits for the coordinator to redistribute partitions, and starts over. On large clusters, this causes painful "stop-the-world" consumer lag spikes.
2. **Cooperative Sticky Rebalance (`CooperativeStickyAssignor`):** Consumers keep reading their existing partitions while the coordinator incrementally moves *only* the few partitions that need to shift to the new/remaining pods. **Always use Cooperative Sticky assignment in production.**

---

## Chapter 4: Why Kafka Is So Fast — Zero-Copy (`sendfile`), Page Cache & Sequential Disk I/O

Traditional databases avoid disk whenever possible because random disk seeks are slow. Kafka embraces disk and still achieves millions of messages/second using three OS-level tricks:

1. **Sequential Disk Writes:** Appending to the end of a file avoids physical disk seek overhead. On modern SSDs and NVMe drives, sequential writes operate near memory bus speeds.
2. **OS Page Cache (Bypassing Heap GC):** Kafka does **not** cache messages in application memory. Instead, it writes directly to the Linux **OS Page Cache** (RAM managed by the kernel). When consumers read recent events, Linux serves them straight out of RAM Page Cache without touching the physical disk—and without creating any Garbage Collector pressure in the broker!
3. **Zero-Copy (`sendfile` System Call):**
   * *Normal file transfer:* Disk $\rightarrow$ Kernel Buffer $\rightarrow$ Application User Space $\rightarrow$ Kernel Socket Buffer $\rightarrow$ Network Card (4 data copies + 4 context switches).
   * *Kafka Zero-Copy:* Kafka calls Linux `sendfile()`, instructing the kernel to copy bytes **directly from the OS Page Cache to the Network Card (NIC)** via DMA. The data never enters application user space at all.

---

# Part II: Go Kafka Implementation — From Simple Demo to Production

## Chapter 5: Choosing a Go Kafka Client

In the Go ecosystem, three libraries dominate:

1. **`github.com/twmb/franz-go` (Recommended for Modern Production):** Pure Go (no CGo/librdkafka dependency, trivial cross-compilation), supports full KIP compliance (Transactions/EOS, Cooperative Sticky Rebalancing, Rack Awareness, Auto-Topic Creation, KRaft), and delivers the highest throughput and lowest memory allocations in Go.
2. **`github.com/IBM/sarama`:** Mature and widely used in legacy codebases, though its API is verbose, configuration-heavy, and relies heavily on channels that require careful lifecycle management.
3. **`github.com/segmentio/kafka-go`:** Clean API for simple use cases, but lacks full support for advanced protocol features like transactions and cooperative sticky rebalancing.

All code examples below use **`franz-go`** (`go get github.com/twmb/franz-go/pkg/kgo`).

---

## Chapter 6: Level 1 — Simple Producer & Consumer Demo

Let's start with a minimal, self-contained demo showing how to produce and consume messages in Go.

```go
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	"github.com/twmb/franz-go/pkg/kgo"
)

func main() {
	seeds := []string{"localhost:9092"}
	topic := "demo-orders"

	// 1. Create a basic client
	client, err := kgo.NewClient(
		kgo.SeedBrokers(seeds...),
		kgo.ConsumerGroup("demo-group"),
		kgo.ConsumeTopics(topic),
		kgo.AllowAutoTopicCreation(), // Handy for local dev; disable in prod!
	)
	if err != nil {
		log.Fatalf("failed to create kafka client: %v", err)
	}
	defer client.Close()

	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
	defer cancel()

	// 2. Produce a single message synchronously
	record := &kgo.Record{
		Topic: topic,
		Key:   []byte("user-101"),
		Value: []byte(`{"order_id": "ord_1", "amount": 2500}`),
	}

	if err := client.ProduceSync(ctx, record).FirstErr(); err != nil {
		log.Fatalf("produce error: %v", err)
	}
	fmt.Println("Produced message successfully!")

	// 3. Poll and consume the message
	fetches := client.PollFetches(ctx)
	if errs := fetches.Errors(); len(errs) > 0 {
		log.Fatalf("fetch errors: %v", errs)
	}

	fetches.EachRecord(func(r *kgo.Record) {
		fmt.Printf("Consumed message | Partition: %d | Offset: %d | Key: %s | Value: %s\n",
			r.Partition, r.Offset, string(r.Key), string(r.Value))
	})
}
```

### Why This Simple Demo Isn't Ready for Production Yet:
1. **`ProduceSync` sends 1 message per network round-trip:** Calling `ProduceSync` in a loop limits throughput to a few hundred messages/sec instead of hundreds of thousands.
2. **Auto-Commit Data Loss Risk:** By default, auto-commit commits offsets on a timer *even if your handler crashed before saving the message to PostgreSQL*.
3. **Single-Threaded Processing:** Processing messages one by one inside `EachRecord` means a slow 50ms database call caps consumer throughput at 20 messages/sec.

---

## Chapter 7: Level 2 — Production Producer (Batching, Compression, Idempotency & Ordering)

A production producer maximizes throughput while guaranteeing zero data loss and strict per-key ordering:

1. **Asynchronous Batching (`client.Produce`):** Instead of waiting for a network round-trip per message, `Produce()` places records into an internal memory buffer per partition. Once either `ProducerBatchMaxBytes` (e.g., 1 MB) is reached or `ProducerLinger` (e.g., 10ms) expires, `franz-go` compresses and transmits the entire batch in one network call.
2. **Idempotent Producer (`RequiredAcks(kgo.AllISRAcks())`):** Enabled by default in `franz-go`. Each producer gets a `ProducerID` and increments a sequence number per partition. If a network glitch causes a retry, the broker detects the duplicate sequence number and discards it—preventing duplicate writes while preserving strict order.
3. **Compression (`Snappy` or `Zstd`):** Compressing batches of JSON/Protobuf events shrinks network bandwidth and disk footprint by 60%–80%. (`Zstd` gives the best compression ratio; `Snappy`/`LZ4` uses the least CPU).
4. **Graceful Flush on Shutdown:** Always call `client.Flush(ctx)` before exiting so buffered records in memory are transmitted before the pod terminates.

```go
package producer

import (
	"context"
	"encoding/json"
	"fmt"
	"log/slog"
	"time"

	"github.com/twmb/franz-go/pkg/kgo"
)

type OrderEvent struct {
	OrderID    string    `json:"order_id"`
	CustomerID string    `json:"customer_id"`
	Status     string    `json:"status"`
	Amount     int64     `json:"amount"`
	OccurredAt time.Time `json:"occurred_at"`
}

type OrderProducer struct {
	client *kgo.Client
	topic  string
	logger *slog.Logger
}

func NewOrderProducer(brokers []string, topic string, logger *slog.Logger) (*OrderProducer, error) {
	opts := []kgo.Opt{
		kgo.SeedBrokers(brokers...),
		kgo.DefaultProduceTopic(topic),

		// 1. Durability: Wait for all In-Sync Replicas (ISR) to persist the batch
		kgo.RequiredAcks(kgo.AllISRAcks()),

		// 2. Batching & Compression for high throughput
		kgo.ProducerBatchCompression(kgo.ZstdCompression()),
		kgo.ProducerBatchMaxBytes(1 << 20),       // 1 MB max batch size
		kgo.ProducerLinger(10 * time.Millisecond), // Wait up to 10ms to fill a batch

		// 3. Backpressure & Retries
		kgo.MaxBufferedRecords(100_000), // Bound memory usage if brokers slow down
		kgo.RecordRetries(10),
		kgo.RequestTimeoutOverhead(10 * time.Second),
	}

	client, err := kgo.NewClient(opts...)
	if err != nil {
		return nil, fmt.Errorf("init kafka producer: %w", err)
	}

	return &OrderProducer{
		client: client,
		topic:  topic,
		logger: logger,
	}, nil
}

// PublishAsync enqueues an event into the producer batch buffer without blocking
// the caller on network I/O, handling delivery confirmation asynchronously.
func (p *OrderProducer) PublishAsync(ctx context.Context, evt OrderEvent) error {
	payload, err := json.Marshal(evt)
	if err != nil {
		return fmt.Errorf("marshal order event: %w", err)
	}

	record := &kgo.Record{
		// Partition by CustomerID so all events for the same customer
		// stay in strict chronological order in the exact same partition!
		Key:   []byte(evt.CustomerID),
		Value: payload,
		Headers: []kgo.RecordHeader{
			{Key: "event_type", Value: []byte("order." + evt.Status)},
			{Key: "schema_version", Value: []byte("v1")},
		},
	}

	p.client.Produce(ctx, record, func(r *kgo.Record, err error) {
		if err != nil {
			p.logger.Error("failed to deliver kafka message after retries",
				slog.String("order_id", evt.OrderID),
				slog.Any("err", err),
			)
			// Production hook: increment Prometheus failure counter or write to fallback store
			return
		}
		p.logger.Debug("message delivered",
			slog.String("order_id", evt.OrderID),
			slog.Int("partition", int(r.Partition)),
			slog.Int64("offset", r.Offset),
		)
	})

	return nil
}

// Close flushes all buffered messages in memory before closing broker connections.
func (p *OrderProducer) Close(ctx context.Context) error {
	if err := p.client.Flush(ctx); err != nil {
		p.logger.Error("failed to flush remaining records on shutdown", slog.Any("err", err))
	}
	p.client.Close()
	return nil
}
```

---

## Chapter 8: Level 3 — Production Consumer (Manual Commits, Rebalance Hooks & Per-Partition Workers)

Building a high-throughput consumer requires solving a tricky concurrency puzzle:
* If you spawn a random goroutine per message (`go process(r)`), **messages in the same partition finish out of order**, and committing offset `105` before offset `102` finishes causes **permanent data loss** if the pod crashes!
* **The Production Solution (Partition-Scoped Workers + Manual Offset Commits):**
  1. Disable auto-commit (`kgo.DisableAutoCommit()`).
  2. Use **Cooperative Sticky Rebalancing** (`kgo.Balancers(kgo.CooperativeStickyBalancer())`).
  3. Spawn **one dedicated worker goroutine per assigned partition** using `kgo.OnPartitionsAssigned` and tear it down cleanly in `kgo.OnPartitionsRevoked`.
  4. Each partition worker processes its records **in strict sequential order**, marks each processed record with `client.MarkCommitRecords(r)`, and commits offsets cleanly! Because each assigned partition runs in its own goroutine, 32 partitions execute across 32 concurrent workers with **100% strict per-partition ordering and zero offset gaps**.

```go
package consumer

import (
	"context"
	"fmt"
	"log/slog"
	"sync"
	"time"

	"github.com/twmb/franz-go/pkg/kgo"
)

type topicPartition struct {
	topic     string
	partition int32
}

type partitionWorker struct {
	ch   chan *kgo.Record
	done chan struct{}
}

type OrderConsumer struct {
	client  *kgo.Client
	logger  *slog.Logger
	handler func(ctx context.Context, r *kgo.Record) error

	mu      sync.Mutex
	workers map[topicPartition]*partitionWorker
}

func NewOrderConsumer(
	brokers []string,
	groupID string,
	topics []string,
	handler func(ctx context.Context, r *kgo.Record) error,
	logger *slog.Logger,
) (*OrderConsumer, error) {
	oc := &OrderConsumer{
		logger:  logger,
		handler: handler,
		workers: make(map[topicPartition]*partitionWorker),
	}

	opts := []kgo.Opt{
		kgo.SeedBrokers(brokers...),
		kgo.ConsumerGroup(groupID),
		kgo.ConsumeTopics(topics...),

		// 1. Use Cooperative Sticky rebalancing to avoid stop-the-world pauses
		kgo.Balancers(kgo.CooperativeStickyBalancer()),

		// 2. Disable auto-commit so we ONLY commit after business logic succeeds (At-Least-Once)
		kgo.DisableAutoCommit(),

		// 3. Rebalance lifecycle hooks: spin up/down one worker per assigned partition
		kgo.OnPartitionsAssigned(oc.onAssigned),
		kgo.OnPartitionsRevoked(oc.onRevoked),
		kgo.OnPartitionsLost(oc.onRevoked),

		// 4. Tune fetch sizes for high throughput
		kgo.FetchMaxBytes(5 << 20), // 5 MB per fetch
		kgo.SessionTimeout(30 * time.Second),
		kgo.HeartbeatInterval(3 * time.Second),
	}

	client, err := kgo.NewClient(opts...)
	if err != nil {
		return nil, fmt.Errorf("init kafka consumer: %w", err)
	}
	oc.client = client
	return oc, nil
}

// onAssigned starts a dedicated ordered worker goroutine for each newly assigned partition.
func (oc *OrderConsumer) onAssigned(ctx context.Context, cl *kgo.Client, assigned map[string][]int32) {
	oc.mu.Lock()
	defer oc.mu.Unlock()

	for topic, partitions := range assigned {
		for _, p := range partitions {
			tp := topicPartition{topic: topic, partition: p}
			w := &partitionWorker{
				ch:   make(chan *kgo.Record, 256), // Bounded buffer provides automatic backpressure
				done: make(chan struct{}),
			}
			oc.workers[tp] = w
			go oc.runPartitionWorker(tp, w)
			oc.logger.Info("partition assigned, worker started", slog.String("topic", topic), slog.Int("partition", int(p)))
		}
	}
}

// onRevoked drains in-flight partition workers and commits their final processed offsets
// before handing the partitions over to another consumer pod.
func (oc *OrderConsumer) onRevoked(ctx context.Context, cl *kgo.Client, revoked map[string][]int32) {
	oc.mu.Lock()
	var stopping []*partitionWorker
	for topic, partitions := range revoked {
		for _, p := range partitions {
			tp := topicPartition{topic: topic, partition: p}
			if w, ok := oc.workers[tp]; ok {
				close(w.ch)
				stopping = append(stopping, w)
				delete(oc.workers, tp)
			}
		}
	}
	oc.mu.Unlock()

	// Wait for all revoked partition workers to finish their queued records
	for _, w := range stopping {
		<-w.done
	}

	// Commit marked offsets synchronously before rebalance completes
	commitCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := cl.CommitMarkedOffsets(commitCtx); err != nil {
		oc.logger.Error("failed to commit marked offsets on revoke", slog.Any("err", err))
	}
}

func (oc *OrderConsumer) runPartitionWorker(tp topicPartition, w *partitionWorker) {
	defer close(w.done)

	for record := range w.ch {
		// Process each record strictly in order within this partition
		if err := oc.handler(context.Background(), record); err != nil {
			oc.logger.Error("record processing failed",
				slog.String("topic", tp.topic),
				slog.Int("partition", int(tp.partition)),
				slog.Int64("offset", record.Offset),
				slog.Any("err", err),
			)
			continue
		}

		// Safely mark this offset as ready to commit
		oc.client.MarkCommitRecords(record)
	}
}

// Run polls Kafka continuously and routes fetched records to their partition workers.
func (oc *OrderConsumer) Run(ctx context.Context) error {
	// Background ticker commits marked offsets every 2 seconds
	commitTicker := time.NewTicker(2 * time.Second)
	defer commitTicker.Stop()

	go func() {
		for {
			select {
			case <-ctx.Done():
				return
			case <-commitTicker.C:
				cCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
				_ = oc.client.CommitMarkedOffsets(cCtx)
				cancel()
			}
		}
	}()

	for {
		fetches := oc.client.PollFetches(ctx)
		if ctx.Err() != nil {
			break
		}
		if errs := fetches.Errors(); len(errs) > 0 {
			for _, e := range errs {
				oc.logger.Error("kafka fetch error", slog.String("topic", e.Topic), slog.Any("err", e.Err))
			}
		}

		fetches.EachRecord(func(r *kgo.Record) {
			oc.mu.Lock()
			w, exists := oc.workers[topicPartition{topic: r.Topic, partition: r.Partition}]
			oc.mu.Unlock()

			if exists {
				select {
				case w.ch <- r:
				case <-ctx.Done():
				}
			}
		})
	}

	// Clean shutdown: leave group cleanly and flush final offset commits
	oc.client.Close()
	return nil
}
```

---

# Part III: Advanced Distributed Patterns in Production

## Chapter 9: Dead Letter Queues (DLQ), Non-Blocking Retries & Poison Pill Handling

### 9.1 The "Poison Pill" Problem

Suppose a producer accidentally publishes malformed JSON (`{broken-json`) to `orders.events`.
If your consumer simply returns an error and refuses to commit the offset, **your consumer will retry that exact same broken message in an infinite loop forever**, blocking every healthy message behind it in that partition!

### 9.2 Production Solution: Tiered Retry Topics + Dead Letter Queue (DLQ)

1. **Transient Errors (e.g., downstream DB timeout):** Retry in-memory 2–3 times with short backoff (`100ms`, `500ms`). If it still fails, publish the message to a delayed retry topic (`orders.events.retry.1m`), commit the main offset so healthy traffic keeps flowing, and let a retry consumer reprocess it 1 minute later.
2. **Permanent / Poison Pill Errors (e.g., invalid JSON or schema validation failure):** Do **not** retry. Immediately publish the raw payload—along with diagnostic headers (`x-error-reason`, `x-original-topic`, `x-original-offset`, `x-failed-at`)—to a **Dead Letter Queue (`orders.events.dlq`)**, commit the offset, and trigger an alert for engineering inspection.

```go
package dlq

import (
	"context"
	"errors"
	"fmt"
	"strconv"
	"time"

	"github.com/twmb/franz-go/pkg/kgo"
)

// ErrPermanent indicates a non-retryable poison pill (e.g., corrupt JSON, invalid business rule).
var ErrPermanent = errors.New("permanent processing failure")

type ResilientProcessor struct {
	dlqProducer *kgo.Client
	dlqTopic    string
	maxRetries  int
}

func (p *ResilientProcessor) HandleWithDLQ(
	ctx context.Context,
	r *kgo.Record,
	processFn func(context.Context, *kgo.Record) error,
) error {
	var lastErr error

	for attempt := 1; attempt <= p.maxRetries; attempt++ {
		lastErr = processFn(ctx, r)
		if lastErr == nil {
			return nil // Processed cleanly!
		}

		// Poison pill detected: skip retries and route immediately to DLQ
		if errors.Is(lastErr, ErrPermanent) {
			break
		}

		// Exponential backoff for transient failures
		backoff := time.Duration(attempt*attempt) * 100 * time.Millisecond
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-time.After(backoff):
		}
	}

	// Route failed record to DLQ with rich debugging metadata headers
	dlqRecord := &kgo.Record{
		Topic: p.dlqTopic,
		Key:   r.Key,
		Value: r.Value,
		Headers: append(r.Headers,
			kgo.RecordHeader{Key: "x-original-topic", Value: []byte(r.Topic)},
			kgo.RecordHeader{Key: "x-original-partition", Value: []byte(strconv.Itoa(int(r.Partition)))},
			kgo.RecordHeader{Key: "x-original-offset", Value: []byte(strconv.FormatInt(r.Offset, 10))},
			kgo.RecordHeader{Key: "x-error-reason", Value: []byte(lastErr.Error())},
			kgo.RecordHeader{Key: "x-failed-at", Value: []byte(time.Now().UTC().Format(time.RFC3339))},
		),
	}

	if err := p.dlqProducer.ProduceSync(ctx, dlqRecord).FirstErr(); err != nil {
		// If even the DLQ is down, return error so we do NOT commit the offset (prevents data loss)
		return fmt.Errorf("failed to publish to DLQ: %w", err)
	}

	// Returning nil signals the consumer it is now safe to commit the offset and move on
	return nil
}
```

---

## Chapter 10: The Transactional Outbox Pattern & Exactly-Once Semantics (EOS)

### 10.1 Solving the Dual-Write Problem (Database + Kafka)

Consider what happens when an API handler needs to **save an Order to PostgreSQL** AND **publish an `OrderCreated` event to Kafka**:
* If you commit to PostgreSQL first and your pod crashes before `kafka.Produce()` finishes, the database has the order, **but downstream services never receive the Kafka event**.
* If you publish to Kafka first and the PostgreSQL transaction fails, downstream services receive an event for **an order that doesn't exist**.

**The Production Fix — Transactional Outbox Pattern:**
1. Inside a **single local PostgreSQL transaction (`BEGIN ... COMMIT`)**, insert the row into the `orders` table **AND** insert the event payload into an `outbox_events` table. Either both commit atomically or both roll back.
2. A lightweight background relay worker (or Debezium CDC connector) polls unpublished rows from `outbox_events` (`FOR UPDATE SKIP LOCKED`), publishes them to Kafka, and marks them `published_at = NOW()`.
3. **Consumer Idempotency:** Because the outbox relay delivers **At-Least-Once**, consumers store processed `event_id`s in a `processed_events` table (`INSERT INTO processed_events (event_id) VALUES ($1) ON CONFLICT DO NOTHING`) inside their own DB transaction—achieving **end-to-end Exactly-Once business side effects** without fragile distributed 2-Phase Commit locks.

### 10.2 Kafka-to-Kafka Exactly-Once Semantics (EOS) with `franz-go`

When your Go service acts as a **stream processor**—reading from an input Kafka topic, transforming data, and writing to an output Kafka topic—Kafka natively supports **atomic read-process-write transactions**:

* `franz-go` wraps `Produce()` and `CommitRecords()` into a single atomic Kafka transaction (`BeginTransaction` $\rightarrow$ `EndTransaction`).
* Downstream consumers configured with `kgo.FetchIsolationLevel(kgo.ReadCommitted())` will **only** see messages from committed transactions and will never read uncommitted or aborted data.

```go
package eos

import (
	"context"
	"fmt"

	"github.com/twmb/franz-go/pkg/kgo"
)

// RunTransactionalStreamProcessor reads from inputTopic, transforms records, and
// atomically commits both the output records AND the input offsets in one Kafka transaction.
func RunTransactionalStreamProcessor(
	ctx context.Context,
	brokers []string,
	groupID string,
	transactionalID string, // Must be unique and stable per pod (e.g., StatefulSet pod name)
	inputTopic string,
	outputTopic string,
) error {
	// kgo.NewGroupTransactSession automatically handles fencing zombie producers
	// and tying consumer offset commits to the active producer transaction!
	session, err := kgo.NewGroupTransactSession(
		kgo.SeedBrokers(brokers...),
		kgo.ConsumerGroup(groupID),
		kgo.ConsumeTopics(inputTopic),
		kgo.TransactionalID(transactionalID),
		kgo.FetchIsolationLevel(kgo.ReadCommitted()), // Ignore uncommitted upstream data
	)
	if err != nil {
		return fmt.Errorf("create transactional session: %w", err)
	}
	defer session.Close()

	for {
		fetches := session.PollFetches(ctx)
		if ctx.Err() != nil {
			return ctx.Err()
		}
		if errs := fetches.Errors(); len(errs) > 0 {
			return fmt.Errorf("fetch error: %v", errs[0].Err)
		}
		if fetches.Empty() {
			continue
		}

		// 1. Begin an atomic Kafka transaction
		if err := session.Begin(); err != nil {
			return fmt.Errorf("begin transaction: %w", err)
		}

		// 2. Transform and produce output records inside the transaction
		fetches.EachRecord(func(r *kgo.Record) {
			transformed := &kgo.Record{
				Topic: outputTopic,
				Key:   r.Key,
				Value: append([]byte("PROCESSED: "), r.Value...),
			}
			session.Produce(ctx, transformed, nil)
		})

		// 3. Commit BOTH the produced records AND the consumed input offsets atomically!
		// If anything fails before End(), Kafka automatically rolls back both.
		committed, err := session.End(ctx, kgo.TryCommit)
		if err != nil {
			return fmt.Errorf("end transaction: %w", err)
		}
		if !committed {
			// Transaction was aborted (e.g., due to a rebalance); offsets were not committed,
			// so the batch will be cleanly re-consumed without duplicates.
			continue
		}
	}
}
```

### Summary Checklist: Simple Demo vs. Production Kafka in Go

| Concern | Simple Demo | Production-Grade Architecture |
| :--- | :--- | :--- |
| **Durability (`acks`)** | Default / `acks=1` (data loss on leader crash) | `RequiredAcks(kgo.AllISRAcks())` + `min.insync.replicas=2` |
| **Producer Throughput** | `ProduceSync` 1-by-1 | Async `Produce` + `ZstdCompression()` + `ProducerLinger(10ms)` |
| **Partition Ordering** | Random / nil keys | Consistent business entity key (e.g., `CustomerID`) |
| **Rebalancing** | Eager stop-the-world | `kgo.CooperativeStickyBalancer()` + `OnPartitionsRevoked` drain |
| **Consumer Concurrency** | Single loop or unordered `go fn()` | Dedicated worker goroutine per assigned partition + `MarkCommitRecords` |
| **Poison Pills** | Infinite retry loop blocking partition | Bounded transient retries $\rightarrow$ DLQ topic with diagnostic headers |
| **DB + Kafka Consistency** | Dual-write (race condition) | Transactional Outbox + Idempotent Consumer (`ON CONFLICT DO NOTHING`) |