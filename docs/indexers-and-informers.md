# Indexers & Informers
**Complete Guide to Kubernetes Informers, Indexers & Controllers in Go: From Simple Demo to Production**

## Table of Contents

1. **Part I: How Kubernetes Watches & Caches Data Under the Hood**

   * **Chapter 1: Why Polling the Kubernetes API Server Fails (And How Informers Fix It)**

   * **Chapter 2: The Internal Machinery of an Informer (`Reflector`, `DeltaFIFO`, `Indexer`, and `Handlers`)**

   * **Chapter 3: Deep Dive into `Indexer` — Thread-Safe Local Caching & Custom Secondary Indexes**

   * **Chapter 4: `ResourceVersion`, Bookmarks, Resyncs & Level-Triggered Reconciliation**

2. **Part II: Go Implementation (`client-go`) — From Simple Demo to Production Controller**

   * **Chapter 5: Level 1 — Simple SharedInformer Demo (Watching Pods in 40 Lines)**

   * **Chapter 6: Level 2 — Custom `Indexer` Functions (`IndexFunc`) for Fast O(1) Lookups**

   * **Chapter 7: Level 3 — Production Controller Pattern (Informer + `workqueue.RateLimitingInterface` + Multi-Worker Loop)**

3. **Part III: Advanced Production Scenarios & Hardening**

   * **Chapter 8: Memory Optimization in Large Clusters (`TransformFunc` & Label/Field Selectors)**

   * **Chapter 9: Dynamic & Unstructured Informers (Watching Custom Resources / CRDs Without Generated Types)**

   * **Chapter 10: Handling Edge Cases (`DeletedFinalStateUnknown`, Cache Sync Deadlocks & Leader Election)**

# Part I: How Kubernetes Watches & Caches Data Under the Hood

## Chapter 1: Why Polling the Kubernetes API Server Fails

Imagine you are writing a Go service or Kubernetes Operator that needs to react whenever a Pod is created, updated, or deleted.

* **The Naive Approach (Polling):** You write a `for` loop that calls `clientset.CoreV1().Pods("").List(ctx, ...)` every 2 seconds.

  * **Why this breaks:** Every `List()` call forces the Kubernetes API Server (`kube-apiserver`) to query `etcd`, deserialize thousands of Pod objects into JSON/Protobuf, send megabytes over the network, and allocate massive heap memory in your Go app—even when **nothing changed**. In a cluster with 5,000 Pods, 10 controllers polling like this will bring down `kube-apiserver`.

* **The Kubernetes Solution (List-and-Watch + Local In-Memory Cache):**

  1. On startup, your controller performs **one single `LIST` call** to fetch the current snapshot of resources and receives a `ResourceVersion` (e.g., `"10450"`).

  2. Immediately afterward, it opens a long-lived HTTP/2 **`WATCH` stream** starting at `ResourceVersion="10450"`. The API server pushes lightweight delta events (`ADDED`, `MODIFIED`, `DELETED`) in real time as changes happen.

  3. Your Go process stores these objects in a blazing-fast, thread-safe **local in-memory cache (`Indexer`)**. All `Get()` and `List()` calls in your business logic read directly from local RAM in **nanoseconds**—making **zero network calls** to the API server!

**`client-go` packages this entire machinery into a single abstraction called a `SharedInformer`.**

## Chapter 2: The Internal Machinery of an Informer

Inside `k8s.io/client-go/tools/cache`, an Informer is actually an assembly line made of **four distinct components** passing data from right to left:

```
+-------------------+      (1) List & Watch      +-------------------+
|   kube-apiserver  | -------------------------> |     Reflector     |
+-------------------+                            +-------------------+
                                                           |
                                              (2) Add/Update/Delete Deltas
                                                           v
+-------------------+   (4) Notify Callbacks     +-------------------+
| ResourceEvent     | <------------------------- |     DeltaFIFO     |
| Handlers          |                            |   (Queue)         |
+-------------------+                            +-------------------+
                                                           |
                                              (3) Pop & Save Latest State
                                                           v
                                                 +-------------------+
                                                 |  Indexer (Store)  |
                                                 |  [In-Memory RAM]  |
                                                 +-------------------+

```

Let's walk through what each piece does in plain English:

### 2.1 Component 1: The `Reflector` (The Network Listener)

* The `Reflector` talks directly to `kube-apiserver`.

* It runs the initial `List()`, extracts `metadata.resourceVersion`, and starts a `Watch()`.

* If the network connection drops or times out (which happens regularly in cloud load balancers), the `Reflector` automatically reconnects and resumes watching from the last known `ResourceVersion`—completely invisible to your code.

* Whenever an object changes, the `Reflector` pushes a **Delta** (an action like `Added`, `Updated`, or `Deleted` paired with the object) into `DeltaFIFO`.

### 2.2 Component 2: `DeltaFIFO` (The Deduplicating Event Queue)

Why doesn't the `Reflector` update the cache directly? Because your event handlers might temporarily pause or run slower than incoming API events. `DeltaFIFO` acts as a smart buffer:

* **FIFO Queue of Deltas:** Every item in `DeltaFIFO` is a list of changes (`Deltas`) for a specific object key (e.g., `default/nginx-pod-1`).

* **Automatic Deduplication:** Suppose a Pod updates 5 times in 10 milliseconds while your handler is busy. `DeltaFIFO` merges those updates under the single key `default/nginx-pod-1` so your queue never blows up with stale duplicate work.

* **Pop Loop (`processLoop`):** A background goroutine inside the Informer continuously pops items from `DeltaFIFO` and performs two actions in strict order:

  1. **First**, it updates the **`Indexer`** (your local cache) so the cache always holds the newest state.

  2. **Second**, it triggers your registered **`ResourceEventHandler`** callbacks (`OnAdd`, `OnUpdate`, `OnDelete`).

> **Crucial Guarantee:** Because step 1 always happens *before* step 2, by the time your `OnAdd` or `OnUpdate` callback executes, **the local `Indexer` cache is already guaranteed to contain that exact latest object!**

### 2.3 Component 3: `Indexer` (The Thread-Safe Indexed Cache)

* The `Indexer` is an in-memory key-value store (`ThreadSafeStore`) plus **secondary lookup indexes** (similar to SQL database indexes).

* By default, it indexes objects by `<namespace>/<name>` (or `<name>` for cluster-scoped resources like `Node`).

* With custom `IndexFunc`s, you can query questions like *"Give me all Pods running on Node `worker-3`"* or *"Give me all Secrets referenced by Ingress `my-app`"* in **$O(1)$ time** without scanning every object in memory.

### 2.4 Component 4: `SharedInformer` (Sharing One Watch Across Multiple Controllers)

Suppose your application has 3 different modules that all need to watch `Pods`. If each module created its own separate Informer, your process would open **3 separate watches** and store **3 duplicate copies** of every Pod in RAM.

**`SharedInformer` (and `SharedInformerFactory`)** solves this:

* It maintains **one single `Reflector`**, **one `DeltaFIFO`**, and **one `Indexer` cache** per resource type (`Pods`, `Deployments`, etc.).

* Multiple controllers can attach their own `ResourceEventHandler` callbacks to the same `SharedInformer`, sharing both the network connection and the memory footprint safely.

## Chapter 3: Deep Dive into `Indexer` — How Secondary Indexes Work

To understand `Indexer`, think of a relational database table:

* **Primary Key (`MetaNamespaceKeyFunc`):** Every Kubernetes object has a canonical primary key string: `"namespace/name"` (e.g., `"payments/api-pod-7f9b"`).

* **Secondary Index (`IndexFunc`):** A pure function you write that inspects an object and returns `[]string` of index keys (for example, returning `[]string{pod.Spec.NodeName}` to index Pods by which Node they run on).

### How `Indexer` Stores Data Internally

Inside `client-go`'s `threadSafeMap`, there are three maps protected by a `sync.RWMutex`:

1. **`items` (`map[string]any`):**

   * Maps `"namespace/name"` $\rightarrow$ `*v1.Pod` (the actual object pointer).

2. **`indexers` (`map[string]IndexFunc`):**

   * Maps `"byNodeName"` $\rightarrow$ `func(obj any) ([]string, error)` (your indexing function).

3. **`indices` (`map[string]Index`):**

   * Maps `"byNodeName"` $\rightarrow$ `map["worker-node-1"]` $\rightarrow$ `Set{"payments/api-pod-7f9b", "default/redis-0"}`.

**What happens when a Pod moves or updates?**
When `Indexer.Update(newPod)` is called:

1. It looks up the *old* Pod in `items`, runs your `IndexFunc` on the old Pod, and removes `"payments/api-pod-7f9b"` from the old index bucket.

2. It runs your `IndexFunc` on the *new* Pod, adds `"payments/api-pod-7f9b"` to the new index bucket, and overwrites `items["payments/api-pod-7f9b"]`.

3. All of this happens atomically under a single write lock!

## Chapter 4: `ResourceVersion`, Resyncs & Level-Triggered Reconciliation

Understanding three subtle behaviors separates basic Kubernetes scripts from rock-solid production operators:

### 4.1 `ResourceVersion` and `410 Gone` ("Too Old Resource Version")

* Every object in Kubernetes has a monotonically increasing `metadata.resourceVersion` string backed by `etcd`'s revision counter.

* When your Informer watches from `resourceVersion="5000"`, `etcd` keeps a compaction history window (typically 5 minutes). If your controller loses network connectivity for 15 minutes and tries to resume watching from `"5000"`, `kube-apiserver` replies **`410 Gone` (Too old resource version)**.

* **How `Reflector` handles this automatically:** When `Reflector` sees `410 Gone`, it clears its stale bookmark, runs a fresh `List()` to rebuild the latest snapshot, emits `Replace` events into `DeltaFIFO`, and resumes watching seamlessly.

### 4.2 What is `ResyncPeriod`? (And What It Does *Not* Do!)

When creating an Informer, you pass a `resyncPeriod` (e.g., `10 * time.Minute` or `0` to disable):

* **Common Misconception:** Many developers think `resyncPeriod` re-fetches all objects from `kube-apiserver` over the network. **It does NOT!**

* **What it actually does:** Every `resyncPeriod`, the Informer walks through its *existing local `Indexer` cache* and re-fires `OnUpdate(oldObj, oldObj)` for every cached object.

* **Why it exists:** If your controller previously failed to sync a resource due to a transient external error (like an AWS API timeout) and accidentally dropped the key, a periodic resync re-triggers reconciliation so self-healing still occurs. *(If you use a proper `workqueue` that retries failed keys until they succeed, you can safely set `resyncPeriod = 0`.)*

### 4.3 Edge-Triggered vs. Level-Triggered Design (The Golden Rule of Controllers)

* **Edge-Triggered (Fragile):** *"Pod changed from Pending to Running — do X."* If your pod restarts during that exact transition, you miss the edge event forever.

* **Level-Triggered (Production Standard):** Your event handlers (`OnAdd`, `OnUpdate`, `OnDelete`) **do NOT execute business logic**. Instead, they simply extract the object's `"namespace/name"` key and push that string onto a **`workqueue`**.

* A worker goroutine pops `"namespace/name"`, fetches the **current live state** from the local `Indexer` cache, compares **Desired State (`spec`)** vs. **Actual State (`status` / external world)**, and converges them. Even if 20 events arrived while your controller was down, reconciling the current state fixes everything cleanly.

# Part II: Go Implementation (`client-go`) — From Simple Demo to Production

## Chapter 5: Level 1 — Simple `SharedInformer` Demo

Let's start with a clean, self-contained program that watches all Pods in a cluster using `SharedInformerFactory`, waits for the initial cache sync, and reacts to events.

```
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"os/signal"
	"path/filepath"
	"syscall"
	"time"

	corev1 "k8s.io/api/core/v1"
	"k8s.io/client-go/informers"
	"k8s.io/client-go/kubernetes"
	"k8s.io/client-go/rest"
	"k8s.io/client-go/tools/cache"
	"k8s.io/client-go/tools/clientcmd"
)

func buildKubeConfig() (*rest.Config, error) {
	// 1. Try in-cluster config first (when running inside a Kubernetes Pod)
	if cfg, err := rest.InClusterConfig(); err == nil {
		return cfg, nil
	}
	// 2. Fallback to local ~/.kube/config for local development
	kubeconfig := filepath.Join(os.Getenv("HOME"), ".kube", "config")
	return clientcmd.BuildConfigFromFlags("", kubeconfig)
}

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	cfg, err := buildKubeConfig()
	if err != nil {
		log.Fatalf("failed to load kubeconfig: %v", err)
	}

	clientset, err := kubernetes.NewForConfig(cfg)
	if err != nil {
		log.Fatalf("failed to create clientset: %v", err)
	}

	// Create a SharedInformerFactory with 0 resync period (rely on watch + queue retries)
	factory := informers.NewSharedInformerFactory(clientset, 0)

	// Obtain the typed Pod informer and its Lister (read-only wrapper around Indexer)
	podInformer := factory.Core().V1().Pods().Informer()
	podLister := factory.Core().V1().Pods().Lister()

	// Register event callbacks
	_, err = podInformer.AddEventHandler(cache.ResourceEventHandlerFuncs{
		AddFunc: func(obj any) {
			pod := obj.(*corev1.Pod)
			fmt.Printf("[ADDED]   %s/%s (Phase: %s)\n", pod.Namespace, pod.Name, pod.Status.Phase)
		},
		UpdateFunc: func(oldObj, newObj any) {
			oldPod := oldObj.(*corev1.Pod)
			newPod := newObj.(*corev1.Pod)
			// ResourceVersion is identical during periodic resyncs; skip if unchanged
			if oldPod.ResourceVersion == newPod.ResourceVersion {
				return
			}
			fmt.Printf("[UPDATED] %s/%s (%s -> %s)\n",
				newPod.Namespace, newPod.Name, oldPod.Status.Phase, newPod.Status.Phase)
		},
		DeleteFunc: func(obj any) {
			// Handle tombstone edge case safely (explained in Chapter 10)
			pod, ok := obj.(*corev1.Pod)
			if !ok {
				tombstone, ok := obj.(cache.DeletedFinalStateUnknown)
				if !ok {
					return
				}
				pod, ok = tombstone.Obj.(*corev1.Pod)
				if !ok {
					return
				}
			}
			fmt.Printf("[DELETED] %s/%s\n", pod.Namespace, pod.Name)
		},
	})
	if err != nil {
		log.Fatalf("failed to add event handler: %v", err)
	}

	// Start all registered informers in background goroutines
	factory.Start(ctx.Done())

	// CRITICAL: Wait until the initial LIST has populated the local Indexer cache
	// before executing any business logic!
	if !cache.WaitForCacheSync(ctx.Done(), podInformer.HasSynced) {
		log.Fatalf("timed out waiting for Pod cache to sync")
	}

	// Now we can query the local in-memory cache with ZERO API server calls!
	pods, err := podLister.Pods("default").List(nil)
	if err == nil {
		fmt.Printf("Cache synced! Currently %d pods in 'default' namespace.\n", len(pods))
	}

	<-ctx.Done()
	fmt.Println("Shutting down cleanly...")
	time.Sleep(100 * time.Millisecond)
}

```

### Why Level 1 Needs Upgrading for Production:

1. **Slow Callbacks Block `DeltaFIFO`:** Notice that `AddFunc`, `UpdateFunc`, and `DeleteFunc` run **synchronously** inside the Informer's single `processLoop` goroutine! If you make a 2-second HTTP or database call inside `AddFunc`, you block the entire Informer from updating its cache for all other Pods.

2. **No Retry Mechanism:** If processing a Pod fails temporarily inside `AddFunc`, that event is gone forever.

3. **Full-Cluster Memory Footprint:** Watching all Pods across all namespaces stores full Pod specs (including giant environment variables and managedFields) in RAM.

## Chapter 6: Level 2 — Custom `Indexer` Functions (`IndexFunc`) for $O(1)$ Lookups

Suppose your controller frequently needs to answer:

* *"Find all Pods scheduled onto Node `ip-10-0-1-42`"*

* *"Find all Pods matching ServiceAccount `payments-worker`"*

Without a secondary index, you would have to call `podLister.List(labels.Everything())` and loop through 10,000 Pods on every lookup ($O(N)$ CPU + slice allocations).

By adding a custom **`cache.IndexFunc`** to the Informer's `Indexer`, Kubernetes maintains an $O(1)$ hash map lookup automatically as Pods are added, updated, and deleted:

```
package main

import (
	"fmt"

	corev1 "k8s.io/api/core/v1"
	"k8s.io/client-go/tools/cache"
)

const (
	IndexByNodeName       = "byNodeName"
	IndexByServiceAccount = "byServiceAccount"
)

// nodeNameIndexFunc extracts the NodeName from a Pod so the Indexer can
// group all Pods running on the same Node in O(1) time.
func nodeNameIndexFunc(obj any) ([]string, error) {
	pod, ok := obj.(*corev1.Pod)
	if !ok {
		return nil, fmt.Errorf("expected *corev1.Pod, got %T", obj)
	}
	if pod.Spec.NodeName == "" {
		// Returning nil/empty slice means this Pod isn't scheduled to a node yet
		return nil, nil
	}
	return []string{pod.Spec.NodeName}, nil
}

// serviceAccountIndexFunc indexes Pods by "namespace/serviceAccountName".
func serviceAccountIndexFunc(obj any) ([]string, error) {
	pod, ok := obj.(*corev1.Pod)
	if !ok {
		return nil, fmt.Errorf("expected *corev1.Pod, got %T", obj)
	}
	sa := pod.Spec.ServiceAccountName
	if sa == "" {
		sa = "default"
	}
	return []string{pod.Namespace + "/" + sa}, nil
}

// RegisterPodIndexers attaches custom secondary indexes to a Pod SharedIndexInformer.
// MUST be called BEFORE factory.Start()!
func RegisterPodIndexers(podInformer cache.SharedIndexInformer) error {
	return podInformer.AddIndexers(cache.Indexers{
		IndexByNodeName:       nodeNameIndexFunc,
		IndexByServiceAccount: serviceAccountIndexFunc,
	})
}

// GetPodsOnNode queries the local Indexer in O(1) time with zero API server calls.
func GetPodsOnNode(indexer cache.Indexer, nodeName string) ([]*corev1.Pod, error) {
	objs, err := indexer.ByIndex(IndexByNodeName, nodeName)
	if err != nil {
		return nil, err
	}

	pods := make([]*corev1.Pod, 0, len(objs))
	for _, obj := range objs {
		if pod, ok := obj.(*corev1.Pod); ok {
			pods = append(pods, pod)
		}
	}
	return pods, nil
}

```

## Chapter 7: Level 3 — Production Controller Pattern (Informer + Rate-Limiting `workqueue` + Worker Pool)

This is the **canonical architecture used by every official Kubernetes controller** (`DeploymentController`, `ReplicaSetController`, `cert-manager`, `ArgoCD`).

### How the Production Pipeline Works:

1. **Event Handlers Only Enqueue Keys:** `OnAdd`, `OnUpdate`, and `OnDelete` finish in **microseconds**—they simply compute `key := cache.MetaNamespaceKeyFunc(obj)` (`"namespace/name"`) and call `queue.Add(key)`.

2. **Smart `workqueue.TypedRateLimitingInterface` Guarantees:**

   * **Deduplication:** If `"default/pod-1"` is updated 10 times before a worker picks it up, `"default/pod-1"` appears **only once** in the queue.

   * **Concurrency Safety:** While Worker #1 is actively reconciling `"default/pod-1"`, if another event arrives for `"default/pod-1"`, the queue marks it "dirty" and **refuses to hand it to Worker #2 simultaneously**. Two workers will **never** race on the same resource! Once Worker #1 calls `queue.Done(key)`, the queue immediately re-queues `"default/pod-1"` so Worker #1 (or another worker) reconciles the newest state.

   * **Exponential Backoff Retries:** If your `reconcile(ctx, key)` function returns an error, calling `queue.AddRateLimited(key)` automatically re-queues the key with exponential backoff (`5ms` $\rightarrow$ `10ms` $\rightarrow$ `20ms` ... up to `1000s`). When `reconcile` succeeds, `queue.Forget(key)` resets its backoff counter.

```
package controller

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"sync"
	"time"

	corev1 "k8s.io/api/core/v1"
	apierrors "k8s.io/apimachinery/pkg/api/errors"
	"k8s.io/client-go/informers"
	"k8s.io/client-go/kubernetes"
	corelisters "k8s.io/client-go/listers/core/v1"
	"k8s.io/client-go/tools/cache"
	"k8s.io/client-go/util/workqueue"
)

const maxRetries = 10

type PodController struct {
	clientset kubernetes.Interface
	podLister corelisters.PodLister
	podSynced cache.InformerSynced
	indexer   cache.Indexer
	queue     workqueue.TypedRateLimitingInterface[string]
	logger    *slog.Logger
}

func NewPodController(
	clientset kubernetes.Interface,
	factory informers.SharedInformerFactory,
	logger *slog.Logger,
) (*PodController, error) {
	podInformer := factory.Core().V1().Pods()

	// Typed rate-limiting workqueue (introduced in modern client-go)
	rl := workqueue.DefaultTypedControllerRateLimiter[string]()
	queue := workqueue.NewTypedRateLimitingQueueWithConfig(rl, workqueue.TypedRateLimitingQueueConfig[string]{
		Name: "pod-reconciler",
	})

	c := &PodController{
		clientset: clientset,
		podLister: podInformer.Lister(),
		podSynced: podInformer.Informer().HasSynced,
		indexer:   podInformer.Informer().GetIndexer(),
		queue:     queue,
		logger:    logger,
	}

	// Register lightweight event handlers that ONLY push "namespace/name" keys onto the queue
	_, err := podInformer.Informer().AddEventHandler(cache.ResourceEventHandlerFuncs{
		AddFunc:    c.enqueueObject,
		UpdateFunc: func(oldObj, newObj any) { c.enqueueObject(newObj) },
		DeleteFunc: c.enqueueObject,
	})
	if err != nil {
		return nil, fmt.Errorf("register pod event handlers: %w", err)
	}

	return c, nil
}

func (c *PodController) enqueueObject(obj any) {
	// DeletionHandlingMetaNamespaceKeyFunc automatically unwraps cache.DeletedFinalStateUnknown!
	key, err := cache.DeletionHandlingMetaNamespaceKeyFunc(obj)
	if err != nil {
		c.logger.Error("failed to extract key from object", slog.Any("err", err))
		return
	}
	c.queue.Add(key)
}

// Run waits for cache synchronization and starts N concurrent reconciliation workers.
func (c *PodController) Run(ctx context.Context, numWorkers int) error {
	defer c.queue.ShutDown()

	c.logger.Info("waiting for informer caches to sync")
	if !cache.WaitForCacheSync(ctx.Done(), c.podSynced) {
		return errors.New("failed to wait for caches to sync")
	}
	c.logger.Info("informer caches synced, starting workers", slog.Int("workers", numWorkers))

	var wg sync.WaitGroup
	for i := 0; i < numWorkers; i++ {
		wg.Add(1)
		go func(workerID int) {
			defer wg.Done()
			c.runWorker(ctx, workerID)
		}(i)
	}

	// Wait until shutdown signal is received
	<-ctx.Done()
	c.logger.Info("shutting down workqueue and waiting for active workers to drain")
	c.queue.ShutDownWithDrain()
	wg.Wait()
	c.logger.Info("pod controller stopped cleanly")
	return nil
}

func (c *PodController) runWorker(ctx context.Context, workerID int) {
	for c.processNextItem(ctx, workerID) {
	}
}

func (c *PodController) processNextItem(ctx context.Context, workerID int) bool {
	// Blocks until an item is available or queue is shut down
	key, shutdown := c.queue.Get()
	if shutdown {
		return false
	}
	// CRITICAL: Always call Done(key) so the queue unlocks this key for future events
	defer c.queue.Done(key)

	reconcileCtx, cancel := context.WithTimeout(ctx, 15*time.Second)
	defer cancel()

	err := c.reconcile(reconcileCtx, key)
	if err == nil {
		// Success! Clear rate-limiter retry history for this key
		c.queue.Forget(key)
		return true
	}

	// Handle transient error with bounded exponential backoff retries
	if c.queue.NumRequeues(key) < maxRetries {
		c.logger.Warn("reconcile failed, re-queuing with backoff",
			slog.Int("worker", workerID),
			slog.String("key", key),
			slog.Int("attempt", c.queue.NumRequeues(key)+1),
			slog.Any("err", err),
		)
		c.queue.AddRateLimited(key)
		return true
	}

	// Exceeded max retries: drop from queue and alert
	c.logger.Error("dropping key after max retries exceeded",
		slog.String("key", key),
		slog.Any("err", err),
	)
	c.queue.Forget(key)
	return true
}

// reconcile is level-triggered: it reads the latest state from the local Indexer cache
// and ensures actual state matches desired state.
func (c *PodController) reconcile(ctx context.Context, key string) error {
	namespace, name, err := cache.SplitMetaNamespaceKey(key)
	if err != nil {
		// Malformed key; do not retry
		return nil
	}

	// Read from local in-memory Indexer cache (O(1), zero API server load)
	pod, err := c.podLister.Pods(namespace).Get(name)
	if err != nil {
		if apierrors.IsNotFound(err) {
			// The Pod was deleted! Perform any external cleanup logic here.
			c.logger.Info("pod deleted, cleaning up external state", slog.String("key", key))
			return nil
		}
		return err
	}

	// Skip pods currently terminating
	if pod.DeletionTimestamp != nil {
		return nil
	}

	// Business logic goes here (must be idempotent!)
	return c.syncPodDesiredState(ctx, pod)
}

func (c *PodController) syncPodDesiredState(ctx context.Context, pod *corev1.Pod) error {
	// Example: inspect pod annotations/labels and reconcile external system
	c.logger.Debug("reconciling pod",
		slog.String("namespace", pod.Namespace),
		slog.String("name", pod.Name),
		slog.String("node", pod.Spec.NodeName),
	)
	return nil
}

```

# Part III: Advanced Production Scenarios & Hardening

## Chapter 8: Memory Optimization in Large Clusters (`TransformFunc` & Scoped Factories)

In large Kubernetes clusters (10,000+ Pods or Secrets), caching full Kubernetes objects in RAM can easily consume **500 MB – 2 GB of memory** and cause Garbage Collector overhead—mostly from huge fields your controller never reads (such as `metadata.managedFields`, large annotations, or container environment variables).

### 8.1 Stripping Unused Fields Before Caching (`SetTransform`)

`SharedIndexInformer.SetTransform` runs inside `DeltaFIFO` **before** the object is saved into the `Indexer` cache. Stripping `ManagedFields` and unused data cuts Informer RAM usage by **60%–80%**!

### 8.2 Scoping Informers by Namespace & Label Selectors

Never watch cluster-wide (`NamespaceAll`) or unfiltered resources if you only care about a specific namespace or label (e.g., `app.kubernetes.io/managed-by=my-operator`). Filtering on the API server via `TweakListOptions` saves both network bandwidth and local RAM.

```
package memoryopt

import (
	"time"

	corev1 "k8s.io/api/core/v1"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/client-go/informers"
	"k8s.io/client-go/kubernetes"
)

func NewMemoryOptimizedFactory(clientset kubernetes.Interface, targetNamespace string) (informers.SharedInformerFactory, error) {
	factory := informers.NewSharedInformerFactoryWithOptions(
		clientset,
		0,
		// 1. Scope watch to a single namespace instead of cluster-wide
		informers.WithNamespace(targetNamespace),
		// 2. Filter server-side using label/field selectors so irrelevant objects never cross the network
		informers.WithTweakListOptions(func(opts *metav1.ListOptions) {
			opts.LabelSelector = "tier=backend"
		}),
	)

	podInformer := factory.Core().V1().Pods().Informer()

	// 3. Strip bulky fields (like ManagedFields) BEFORE objects enter the Indexer cache!
	err := podInformer.SetTransform(func(obj any) (any, error) {
		pod, ok := obj.(*corev1.Pod)
		if !ok {
			return obj, nil
		}
		// Shallow copy before mutating so we don't corrupt shared pointers
		slimPod := pod.DeepCopy()
		slimPod.ManagedFields = nil
		return slimPod, nil
	})
	if err != nil {
		return nil, err
	}

	_ = time.Second
	return factory, nil
}

```

> **CRITICAL GOLDEN RULE:** Never mutate an object pointer returned by `podLister.Get()` or `indexer.GetByKey()`! The `Indexer` cache returns direct pointers to the shared in-memory objects. Mutating them corrupts your local cache for every other goroutine and causes silent race conditions. **Always call `obj.DeepCopy()` before modifying any fields.**

## Chapter 9: Dynamic & Unstructured Informers (Watching Custom Resources / CRDs)

What if you need to watch a Custom Resource Definition (CRD)—such as Istio `VirtualService`, Argo `Application`, or a third-party CRD—without importing or generating Go structs for it?

Use **`dynamicinformer.NewFilteredDynamicSharedInformerFactory`**, which operates on `*unstructured.Unstructured` (essentially a typed wrapper around `map[string]any`).

```
package dynamicwatch

import (
	"context"
	"fmt"
	"log/slog"

	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
	"k8s.io/apimachinery/pkg/runtime/schema"
	"k8s.io/client-go/dynamic"
	"k8s.io/client-go/dynamic/dynamicinformer"
	"k8s.io/client-go/rest"
	"k8s.io/client-go/tools/cache"
)

func WatchCustomResource(ctx context.Context, cfg *rest.Config, logger *slog.Logger) error {
	dynClient, err := dynamic.NewForConfig(cfg)
	if err != nil {
		return fmt.Errorf("create dynamic client: %w", err)
	}

	// Define the GroupVersionResource (GVR) of the CRD you want to watch
	gvr := schema.GroupVersionResource{
		Group:    "cert-manager.io",
		Version:  "v1",
		Resource: "certificates", // Must be the plural resource name!
	}

	dynFactory := dynamicinformer.NewFilteredDynamicSharedInformerFactory(
		dynClient,
		0,
		"", // Empty string = all namespaces
		nil,
	)

	certInformer := dynFactory.ForResource(gvr).Informer()

	_, err = certInformer.AddEventHandler(cache.ResourceEventHandlerFuncs{
		AddFunc: func(obj any) {
			u := obj.(*unstructured.Unstructured)
			secretName, found, _ := unstructured.NestedString(u.Object, "spec", "secretName")
			if found {
				logger.Info("discovered certificate CRD",
					slog.String("namespace", u.GetNamespace()),
					slog.String("name", u.GetName()),
					slog.String("target_secret", secretName),
				)
			}
		},
	})
	if err != nil {
		return err
	}

	dynFactory.Start(ctx.Done())
	if !cache.WaitForCacheSync(ctx.Done(), certInformer.HasSynced) {
		return fmt.Errorf("failed to sync dynamic informer cache for %v", gvr)
	}

	<-ctx.Done()
	return nil
}

```

## Chapter 10: Handling Production Edge Cases

### 10.1 Tombstone Objects (`cache.DeletedFinalStateUnknown`)

Normally, `DeleteFunc(obj any)` receives the last known `*corev1.Pod` object. **However**, there is one subtle edge case:

* Suppose your controller lost its `WATCH` connection to `kube-apiserver`, and while disconnected, Pod `nginx-1` was deleted.

* When the `Reflector` reconnects and performs a fresh `List()`, `nginx-1` is missing from the list. `DeltaFIFO` realizes `nginx-1` was deleted while offline, so it wraps the last cached state inside a **`cache.DeletedFinalStateUnknown`** tombstone struct!

* If your `DeleteFunc` blindly casts `pod := obj.(*corev1.Pod)`, **your controller will panic and crash!**

* Always use `cache.DeletionHandlingMetaNamespaceKeyFunc(obj)` or unwrap `cache.DeletedFinalStateUnknown` safely (as shown in Chapters 5 and 7).

### 10.2 Avoiding Cache Sync Deadlocks

A classic mistake when structuring multi-informer controllers is calling `podInformer.Lister()` *before* calling `factory.Start(stopCh)`:

* Calling `factory.Core().V1().Pods().Lister()` lazily registers the Pod Informer inside the factory.

* If you call `factory.Start(stopCh)` **first**, and *then* call `factory.Core().V1().ConfigMaps().Lister()` later, the ConfigMap Informer was never started—so `WaitForCacheSync` will hang forever!

* **Rule:** Always obtain all `.Informer()` and `.Lister()` references **first**, register all `.AddIndexers()` and `.AddEventHandler()` callbacks **second**, and call `factory.Start(stopCh)` + `cache.WaitForCacheSync(...)` **last**.

### 10.3 High Availability with Leader Election (`leaderelection`)

In production, you run **2 or 3 replicas** of your controller pod for high availability. However, if all 3 replicas reconcile and write updates to Kubernetes resources simultaneously, they will fight each other (`409 Conflict: the object has been modified`).

Use `k8s.io/client-go/tools/leaderelection` (backed by a Kubernetes `Lease` object) so all replicas stay warm, while **only one elected Leader** runs `factory.Start()` and processes the workqueue—failing over automatically within ~10 seconds if the leader pod crashes.

### Summary Checklist: Basic vs. Production Informers & Indexers

| Concern | Basic Script | Production Controller | 
| ----- | ----- | ----- | 
| **API Access Pattern** | Polling `List()` every few seconds | `SharedInformerFactory` (`List` once + HTTP/2 `Watch` + local RAM cache) | 
| **Event Handler Work** | Heavy I/O directly inside `AddFunc`/`UpdateFunc` | Microsecond key enqueue (`cache.DeletionHandlingMetaNamespaceKeyFunc`) | 
| **Concurrency & Retries** | None / single goroutine | `TypedRateLimitingInterface` workqueue + multi-worker pool + `Forget()` | 
| **Lookup Speed** | $O(N)$ full slice scans | Custom `cache.IndexFunc` secondary indexes ($O(1)$ `ByIndex` lookups) | 
| **Delete Safety** | Direct type assertion `obj.(*v1.Pod)` (panics on reconnect) | Unwraps `cache.DeletedFinalStateUnknown` tombstones | 
| **Memory Efficiency** | Cluster-wide unfiltered full objects | Namespace/label selectors + `SetTransform` stripping `ManagedFields` | 
| **Cache Mutation Safety** | Mutating pointers returned by `Lister` (data corruption) | Always call `obj.DeepCopy()` before modifying any cached object | 
