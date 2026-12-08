# Kubernetes Deep Dive: API Machinery, Controllers, Scheduler and Node Internals

**A first-principles guide to how Kubernetes actually works: etcd revisions, the API server's concurrency model, informers, work queues, leader election, the scheduler cycle and the kubelet, with working Go code.**

---

## About this guide

**Audience.** Backend and systems engineers who deploy to Kubernetes and want to know what happens between `kubectl apply` and a process running on a node: which keys land in etcd, which cache serves which read, which loop reacts to which event, and how each piece fails.

**Method.** Each chapter goes *surface to core*: an analogy and a mental model first, then the real mechanics with annotated data structures, then step-by-step walkthroughs of the happy path, of contention, and of failure and recovery. Diagrams are ASCII so they survive any renderer. Code is Go, standard library only, progressing from a naive baseline to a hardened version.

**What the code is, and is not.** The `k8sdeep` module re-implements the *mechanisms* (MVCC store, optimistic-concurrency API, informer, workqueue, controller, lease election, scheduling cycle) in a few hundred lines each, so every behaviour can be unit-tested under `-race` in seconds. It is **teaching code, not client-go**: no wire protocol, no real etcd, no auth. Where a claim is about real Kubernetes rather than these models, the text says so. Every test output quoted in this guide was produced by running the code in this module (Go 1.24.7, `CGO_ENABLED=1 go test -race`).

**What was and was not executed.** No Kubernetes cluster, container runtime, or Linux network stack was available while writing. Chapters 7-9 (kubelet, networking, rollouts) are therefore explained from the source-level design and the documented behaviour; they contain **no captured command output**, and the diagnostic commands there are the ones to run on your own cluster. Release-specific claims I cannot confirm from stable knowledge are tagged **(verify)**.

### Version baseline

| Component | Baseline used in this guide |
|---|---|
| Kubernetes | 1.33-1.35 era behaviour; feature gate states tagged **(verify)** against your exact minor |
| etcd | 3.5 / 3.6 (MVCC semantics are unchanged across both) |
| Go | 1.24 toolchain for examples; Go 1.22 per-iteration loop variables assumed; `sync/atomic` typed values, generics used |
| Linux | 6.x kernel; cgroup v2 assumed (cgroup v1 is in maintenance mode upstream **(verify)**) |

### Contents

1. [The 30,000-foot model: one database, many loops](#1-the-30000-foot-model-one-database-many-loops)
2. [etcd and MVCC: the revision is the clock](#2-etcd-and-mvcc-the-revision-is-the-clock)
3. [The API server: concurrency, watches and deletion](#3-the-api-server-concurrency-watches-and-deletion)
4. [Informers and the work queue](#4-informers-and-the-work-queue)
5. [Controllers: level-triggered reconciliation and expectations](#5-controllers-level-triggered-reconciliation-and-expectations)
6. [Leader election and fencing](#6-leader-election-and-fencing)
7. [The scheduler](#7-the-scheduler)
8. [The node: kubelet, CRI, cgroups, probes, termination](#8-the-node-kubelet-cri-cgroups-probes-termination)
9. [Services, EndpointSlices, kube-proxy, DNS](#9-services-endpointslices-kube-proxy-dns)
10. [Rollouts, disruption budgets, autoscaling](#10-rollouts-disruption-budgets-autoscaling)
11. [Production troubleshooting and tuning playbook](#11-production-troubleshooting-and-tuning-playbook)
12. [Version evolution](#12-version-evolution)
13. [Putting the lab together](#13-putting-the-lab-together)
14. [References](#references)

---

## 1. The 30,000-foot model: one database, many loops

### Analogy: a shared whiteboard in an operations room

Imagine an operations room with one whiteboard. Anyone may write a *wish* on it ("three web servers, please"). Dozens of specialists stand around the board, each watching only their own section. When the wish and reality differ, a specialist does one small thing to close the gap and writes what happened back on the board. Nobody phones anyone. The board is the only communication channel, and every specialist can be fired and replaced mid-task because the board, not their memory, holds the state.

Kubernetes is that room. The whiteboard is **etcd, fronted exclusively by kube-apiserver**. The specialists are **controllers, the scheduler and kubelets**.

```
                         +----------------------------------+
   kubectl / CI  ------> |          kube-apiserver          |  <---- only component that talks to etcd
   controllers   ------> |  authn -> authz -> admission ->  |
   scheduler     ------> |  validation -> storage (etcd)    |
   kubelets      ------> |  watch cache (per resource)      |
                         +----------------+-----------------+
                                          |  gRPC: Txn / Range / Watch
                                   +------v------+
                                   |    etcd     |   Raft-replicated MVCC KV store
                                   +-------------+

  Everything else is a client of the API server and a loop:

   kube-controller-manager   many controllers: Deployment, ReplicaSet, Job, Node, Endpoints...
   kube-scheduler            unscheduled Pod  -> sets spec.nodeName (a Binding)
   kubelet (one per node)    Pod with my nodeName -> make it true with the runtime; report status
   kube-proxy / CNI / CSI    node-local plumbing that reads Services/EndpointSlices/volumes
```

### The three rules that explain most behaviour

1. **State is a versioned document.** An object is `metadata + spec (desired) + status (observed)`. The store assigns a monotonically increasing version on every write.
2. **Components never call each other.** The scheduler does not tell the kubelet anything; it writes `spec.nodeName`, and the kubelet *observes* that.
3. **Reconciliation is level-triggered.** A controller does not process "event: pod deleted". It wakes up because *something about key K changed* and recomputes "what should be true for K, and what is true?" from its cache. Events are hints; state is truth.

A consequence worth internalising: because there is no direct channel, **every inter-component latency is `write -> etcd commit -> watch cache -> network -> informer -> queue -> worker`**. A pod's journey from `kubectl apply` to `Running` crosses that pipeline four or five times.

### Walkthrough: `kubectl apply` of a 3-replica Deployment

```
 t0  kubectl      POST Deployment                        --> apiserver --> etcd   rev 100
 t1  deploy-ctl   (informer sees Deployment @100)        creates ReplicaSet       rev 101
 t2  rs-ctl       (informer sees ReplicaSet @101)        creates Pod x3           rev 102-104
 t3  scheduler    (informer sees Pods, nodeName == "")   Binding: nodeName=nodeA  rev 105
 t4  kubelet(A)   (informer sees Pod bound to me)        CRI: RunPodSandbox, CreateContainer, StartContainer
 t5  kubelet(A)   PATCH pod/status phase=Running         rev 110
 t6  endpoint-ctl (sees Pod Ready)                       updates EndpointSlice    rev 111
 t7  kube-proxy   (sees EndpointSlice)                   programs iptables/nftables/IPVS
```

Seven writes, five different actors, zero direct calls. Each arrow is a place where it can stall; Chapter 11 maps each stall to a diagnostic.

---

## 2. etcd and MVCC: the revision is the clock

### Analogy: a ledger that is never erased

An accountant who never uses an eraser: every correction is a new line with a page number. "What did the books say on page 40?" is answerable until someone *shreds* old pages (compaction). Kubernetes' `resourceVersion` is the page number.

### Data structures

etcd keeps one **global revision** counter. Every transaction that modifies anything increments it once. Each key carries:

```
 mvccpb.KeyValue (etcd, simplified)             this guide's mvcc.KV
 +-----------------------------------+          +---------------------------+
 | key          []byte               |          | Key       string          |
 | create_revision int64   (rev when |          | CreateRev int64           |
 |                 key was created)  |          |                           |
 | mod_revision    int64   (rev of   |  ---->   | ModRev    int64  <--- this is
 |                 last change)      |          |                    metadata.resourceVersion
 | version         int64   (#changes |          | Version   int64           |
 |                 since create)     |          | Value     []byte (JSON/proto)
 | value        []byte               |          +---------------------------+
 +-----------------------------------+

 Key layout used by the API server:   /registry/<resource>/<namespace>/<name>
 e.g.   /registry/pods/default/web-7c9d-x2k4
        /registry/leases/kube-system/kube-scheduler
```

Two facts matter operationally:

- **`resourceVersion` is `mod_revision`**, an opaque token. Clients may compare for **equality** and pass it back; they must not order or do arithmetic on it. (Informers do track "the largest seen", which works in practice but is an implementation detail upstream explicitly documents as unspecified.)
- A **list** returns the *store-wide* revision at which the snapshot was read, not the max `ModRev` of the items. That is what lets a watch resume "from exactly where the list ended".

### Compare-and-swap is the only concurrency primitive

An update is a transaction: *if `mod_revision(key) == X` then put else fail*. The API server turns a failed compare into **HTTP 409 Conflict**. There are no locks, no leases on rows, no pessimistic anything.

```
 client A: GET pod  -> rv=50                  client B: GET pod  -> rv=50
 client A: PUT pod (rv=50)  -> OK, rv=61      client B: PUT pod (rv=50)  -> 409 Conflict
                                              client B: GET (rv=61), re-apply change, PUT(rv=61) -> OK
```

### Watch, compaction and 410 Gone

A watch is "stream me every change with revision > R". etcd can replay history only back to the **compaction horizon**. If a client asks to resume from a revision older than that, it receives `ErrCompacted`, which the API server surfaces as **410 Gone ("too old resource version")** and the client must **re-list**.

```
 revisions:   ...  90  91  92 | 93  94  95  96 ...  current=120
                  compacted  ^ horizon
 watch from 95  -> replay 96..120, then live              OK
 watch from 91  -> ErrCompacted  -> HTTP 410 Gone         client must LIST again, then WATCH from the list's revision
```

### Hands-on: `mvcc.Store`

The store below implements exactly these semantics: global revision, CAS (`expectRev`), prefix ranges returning the snapshot revision, compaction, and watches with replay. One subtle design choice is deliberate and mirrors etcd's server: **a watcher that cannot keep up is cancelled, never allowed to block writers** (`ErrSlow`). Otherwise one stuck client would stall the entire control plane.

```go
// Package mvcc is a miniature of etcd's data model: one global, monotonically increasing
// revision; every key remembers when it was created and last modified; writes are
// compare-and-swap on the modify revision; watches replay history from a revision; and
// compaction discards history, which makes old watch start points impossible to serve.
package mvcc

import (
	"errors"
	"sort"
	"strings"
	"sync"
)

var (
	ErrConflict  = errors.New("mvcc: revision mismatch (compare failed)")
	ErrCompacted = errors.New("mvcc: required revision has been compacted")
	ErrSlow      = errors.New("mvcc: watcher too slow, cancelled")
)

// KV mirrors etcd's mvccpb.KeyValue (the fields Kubernetes relies on).
type KV struct {
	Key       string
	Value     []byte
	CreateRev int64 // revision at which this key was (re)created
	ModRev    int64 // revision of the last write: Kubernetes exposes this as metadata.resourceVersion
	Version   int64 // number of writes since creation
}

type EventType int

const (
	Put EventType = iota
	Delete
)

type Event struct {
	Type   EventType
	KV     KV  // for Delete: Key + ModRev = the revision of the deletion
	PrevKV *KV // value before the change (needed to tell "deleted object" to clients)
}

const NoCheck = int64(-1) // expectRev: unconditional
const MustNotExist = int64(0)

type Store struct {
	mu        sync.RWMutex
	rev       int64
	compacted int64
	live      map[string]KV
	history   []Event // ordered by revision; trimmed by Compact
	watchers  map[*Watcher]struct{}
}

func NewStore() *Store {
	return &Store{live: map[string]KV{}, watchers: map[*Watcher]struct{}{}}
}

// Put writes key. expectRev: NoCheck, MustNotExist (create), or the ModRev the caller last saw.
func (s *Store) Put(key string, val []byte, expectRev int64) (int64, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	cur, ok := s.live[key]
	if err := check(cur, ok, expectRev); err != nil {
		return 0, err
	}
	s.rev++
	nkv := KV{Key: key, Value: append([]byte(nil), val...), ModRev: s.rev, Version: 1, CreateRev: s.rev}
	var prev *KV
	if ok {
		nkv.CreateRev, nkv.Version = cur.CreateRev, cur.Version+1
		c := cur
		prev = &c
	}
	s.live[key] = nkv
	s.emit(Event{Type: Put, KV: nkv, PrevKV: prev})
	return s.rev, nil
}

func (s *Store) Delete(key string, expectRev int64) (int64, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	cur, ok := s.live[key]
	if err := check(cur, ok, expectRev); err != nil {
		return 0, err
	}
	if !ok {
		return s.rev, nil
	}
	s.rev++
	delete(s.live, key)
	c := cur
	s.emit(Event{Type: Delete, KV: KV{Key: key, ModRev: s.rev}, PrevKV: &c})
	return s.rev, nil
}

func check(cur KV, ok bool, expect int64) error {
	switch {
	case expect == NoCheck:
		return nil
	case expect == MustNotExist && ok, expect > 0 && (!ok || cur.ModRev != expect):
		return ErrConflict
	}
	return nil
}

func (s *Store) Get(key string) (KV, bool) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	kv, ok := s.live[key]
	return kv, ok
}

// Range returns every key with the prefix, plus the store revision the answer is consistent with:
// the "list resourceVersion" a client then uses to start a gap-free watch.
func (s *Store) Range(prefix string) ([]KV, int64) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	var out []KV
	for k, v := range s.live {
		if strings.HasPrefix(k, prefix) {
			out = append(out, v)
		}
	}
	sort.Slice(out, func(i, j int) bool { return out[i].Key < out[j].Key })
	return out, s.rev
}

func (s *Store) Revision() int64 { s.mu.RLock(); defer s.mu.RUnlock(); return s.rev }

// Compact discards history up to and including rev. Watches can no longer start at or before it.
func (s *Store) Compact(rev int64) {
	s.mu.Lock()
	defer s.mu.Unlock()
	if rev <= s.compacted {
		return
	}
	s.compacted = rev
	i := sort.Search(len(s.history), func(i int) bool { return s.history[i].KV.ModRev > rev })
	s.history = append([]Event(nil), s.history[i:]...)
}

// Watcher delivers events in revision order.
type Watcher struct {
	C      chan Event
	prefix string
	s      *Store
	err    error
	done   bool
}

func (w *Watcher) Err() error { w.s.mu.RLock(); defer w.s.mu.RUnlock(); return w.err }
func (w *Watcher) Stop()      { w.s.mu.Lock(); w.s.cancel(w, nil); w.s.mu.Unlock() }

// Watch streams events with revision >= fromRev. Start at (list revision + 1) for a gap-free
// list-then-watch. If history before fromRev was compacted the call fails: the client must relist.
func (s *Store) Watch(prefix string, fromRev int64) (*Watcher, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	if fromRev <= s.compacted {
		return nil, ErrCompacted
	}
	w := &Watcher{C: make(chan Event, 256), prefix: prefix, s: s}
	for _, ev := range s.history { // replay the retained past, then fall through to live events
		if ev.KV.ModRev >= fromRev && strings.HasPrefix(ev.KV.Key, prefix) {
			if !s.send(w, ev) {
				return w, nil
			}
		}
	}
	s.watchers[w] = struct{}{}
	return w, nil
}

func (s *Store) emit(ev Event) {
	s.history = append(s.history, ev)
	for w := range s.watchers {
		if strings.HasPrefix(ev.KV.Key, w.prefix) {
			s.send(w, ev)
		}
	}
}

// send never blocks the writer: a watcher that cannot keep up is cancelled and must relist
// (this is how the API server's watch cache treats slow consumers as well).
func (s *Store) send(w *Watcher, ev Event) bool {
	select {
	case w.C <- ev:
		return true
	default:
		s.cancel(w, ErrSlow)
		return false
	}
}

func (s *Store) cancel(w *Watcher, err error) {
	if w.done {
		return
	}
	w.done, w.err = true, err
	delete(s.watchers, w)
	close(w.C)
}
```

What the tests pin down (all pass under `-race`):

- CAS conflict on stale `expectRev`; `MustNotExist` create semantics.
- `Range` returns a snapshot revision such that `Watch(prefix, rev)` yields **no gap and no duplicate** (the list-then-watch contract).
- Watching from a compacted revision returns `ErrCompacted`.
- A slow consumer is cancelled and writers keep making progress.

#### Subtle traps (real clusters)

| Trap | Why it bites |
|---|---|
| Treating `resourceVersion` as a number to order or compare with `>` | It is opaque; ordering assumptions break across resource types and storage backends. |
| Assuming list `resourceVersion` equals an item's | It is the store revision at read time; only equality-with-self is meaningful. |
| Long-running watches with no bookmarks | After idle periods the client's last-seen revision falls behind compaction; the next reconnect is a full re-list. Bookmarks (`allowWatchBookmarks`) advance the client's revision cheaply. |
| Large objects (Secrets/ConfigMaps near the ~1.5 MiB request limit) | Every update rewrites the whole value into a new revision; etcd's space and compaction pressure grow with `object size x update rate`. |

---

## 3. The API server: concurrency, watches and deletion

### Analogy: a records clerk who stamps every form

All requests go through one clerk. The clerk checks ID (authn), permission (authz), runs a checklist (admission/validation), stamps a version, files it, and keeps a copy of the active folder at the desk (watch cache) so most questions never reach the archive (etcd).

### The request pipeline

```
 request --> authn --> authz --> mutating admission --> schema validation --> validating admission --> etcd
                                  (webhooks, defaulting)                        (webhooks, CEL policies)
                                                                                          |
 reads (GET/LIST/WATCH) are served from the per-resource WATCH CACHE unless the client demands
 a quorum read (resourceVersion unset on LIST => etcd; resourceVersion="0" => cache, any age)
```

Priority and Fairness (APF) sits *before* all of this: requests are classified into flows and queued so that one noisy controller cannot starve the scheduler or kubelet heartbeats.

### The object envelope

```
 metadata
   name, namespace, uid
   resourceVersion          <-- etcd mod_revision (opaque)
   generation               <-- bumped only when .spec changes (NOT for status or metadata)
   labels / annotations
   ownerReferences          <-- garbage collection graph
   finalizers []string      <-- "do not remove until I remove my name"
   deletionTimestamp        <-- set by DELETE when finalizers exist (graceful tombstone)
   managedFields            <-- server-side apply ownership per field
 spec                       <-- desired state (users/controllers write)
 status                     <-- observed state (owning controller writes via /status subresource)
```

**Why `/status` is a separate subresource.** A user editing `spec` must not clobber a controller's `status`, and vice versa. The `/status` endpoint accepts only status changes and does **not** bump `generation`; the main endpoint ignores status changes. Controllers compare `status.observedGeneration` with `metadata.generation` to know whether their status describes the *current* spec.

### Deletion is a state machine, not an operation

```
 DELETE obj
    |
    +-- no finalizers ------------------------------> removed from etcd immediately
    |
    +-- finalizers present --> set deletionTimestamp (object still visible, spec frozen-ish)
                                   |
                       each owner of a finalizer cleans up, then removes its own name (UPDATE)
                                   |
                       last finalizer removed ---------> removed from etcd (DELETED watch event)
```

A stuck `Terminating` namespace or PVC is almost always **a finalizer whose controller is gone or broken**, not an API server problem.

### Hands-on: an API server with the same contracts

`api.Server` stores objects as JSON bytes on top of `mvcc.Store`, with `resourceVersion` from `ModRev`, `Generation` bumped only on spec change, a separate `UpdateStatus`, finalizer-aware `Delete`, and `List`/`Watch` with the list-then-watch contract.

```go
// Package api models the parts of kube-apiserver semantics that controllers depend on:
// objects stored as bytes in an MVCC store, resourceVersion = etcd modRevision, optimistic
// concurrency on update, generation vs status updates, finalizers with deletionTimestamp,
// and list-then-watch with "410 Gone" when the requested version has been compacted.
package api

import (
	"encoding/json"
	"errors"
	"fmt"
	"strconv"
	"sync"
	"time"

	"k8sdeep/mvcc"
)

var (
	ErrNotFound      = errors.New("not found")
	ErrAlreadyExists = errors.New("already exists")
	ErrConflict      = errors.New("the object has been modified; please apply your changes to the latest version and try again")
	ErrGone          = errors.New("too old resource version (410 Gone)")
)

// Object is a tiny stand-in for metav1.ObjectMeta + spec + status.
type Object struct {
	Kind, Namespace, Name string
	UID                   string
	ResourceVersion       string // server-assigned, OPAQUE to clients: compare for equality only
	Generation            int64  // bumped on spec change only
	Labels                map[string]string
	OwnerUID              string
	Finalizers            []string
	DeletionTimestamp     *time.Time
	Spec                  map[string]any
	Status                map[string]any
}

func (o Object) Key() string { return o.Namespace + "/" + o.Name }

func (o Object) DeepCopy() Object {
	b, _ := json.Marshal(o)
	var c Object
	_ = json.Unmarshal(b, &c)
	return c
}

type EventType string

const (
	Added    EventType = "ADDED"
	Modified EventType = "MODIFIED"
	Deleted  EventType = "DELETED"
)

type Event struct {
	Type   EventType
	Object Object
}

type Server struct {
	store *mvcc.Store
	mu    sync.Mutex
	uid   int
	Now   func() time.Time
}

func NewServer() *Server { return &Server{store: mvcc.NewStore(), Now: time.Now} }

func keyOf(kind, ns, name string) string { return "/registry/" + kind + "/" + ns + "/" + name }
func prefixOf(kind, ns string) string {
	if ns == "" {
		return "/registry/" + kind + "/"
	}
	return "/registry/" + kind + "/" + ns + "/"
}

func decode(kv mvcc.KV) Object {
	var o Object
	_ = json.Unmarshal(kv.Value, &o)
	o.ResourceVersion = strconv.FormatInt(kv.ModRev, 10) // RV is NOT stored in the value: it is the store's modRevision
	return o
}

func encode(o Object) []byte { o.ResourceVersion = ""; b, _ := json.Marshal(o); return b }

func (s *Server) Create(o Object) (Object, error) {
	s.mu.Lock()
	s.uid++
	o.UID, o.Generation, o.ResourceVersion = fmt.Sprintf("uid-%d", s.uid), 1, ""
	s.mu.Unlock()
	rev, err := s.store.Put(keyOf(o.Kind, o.Namespace, o.Name), encode(o), mvcc.MustNotExist)
	if errors.Is(err, mvcc.ErrConflict) {
		return Object{}, ErrAlreadyExists
	}
	o.ResourceVersion = strconv.FormatInt(rev, 10)
	return o, nil
}

func (s *Server) Get(kind, ns, name string) (Object, error) {
	kv, ok := s.store.Get(keyOf(kind, ns, name))
	if !ok {
		return Object{}, ErrNotFound
	}
	return decode(kv), nil
}

// Update replaces spec/metadata. The caller must send the resourceVersion it read; if anyone wrote in between
// the store's compare-and-swap fails and the caller gets ErrConflict (HTTP 409) and must re-read and retry.
func (s *Server) Update(o Object) (Object, error) { return s.write(o, false) }

// UpdateStatus is the /status subresource: only Status changes, Generation is NOT bumped.
func (s *Server) UpdateStatus(o Object) (Object, error) { return s.write(o, true) }

func (s *Server) write(in Object, statusOnly bool) (Object, error) {
	key := keyOf(in.Kind, in.Namespace, in.Name)
	expect, err := strconv.ParseInt(in.ResourceVersion, 10, 64)
	if err != nil || expect <= 0 {
		return Object{}, fmt.Errorf("resourceVersion must be set on update")
	}
	kv, ok := s.store.Get(key)
	if !ok {
		return Object{}, ErrNotFound
	}
	cur := decode(kv)
	next := cur.DeepCopy()
	if statusOnly {
		next.Status = in.Status
	} else {
		specChanged := fmt.Sprint(cur.Spec) != fmt.Sprint(in.Spec)
		next.Spec, next.Labels, next.OwnerUID, next.Finalizers = in.Spec, in.Labels, in.OwnerUID, in.Finalizers
		if specChanged {
			next.Generation++
		}
	}
	// an object marked for deletion disappears when its LAST finalizer is removed
	if next.DeletionTimestamp != nil && len(next.Finalizers) == 0 {
		if _, err := s.store.Delete(key, expect); err != nil {
			return Object{}, ErrConflict
		}
		return next, nil
	}
	rev, err := s.store.Put(key, encode(next), expect)
	if errors.Is(err, mvcc.ErrConflict) {
		return Object{}, ErrConflict
	}
	next.ResourceVersion = strconv.FormatInt(rev, 10)
	return next, nil
}

// Delete: with finalizers the object is only MARKED (deletionTimestamp) and stays visible until controllers
// finish their cleanup and remove the finalizers. Without finalizers it is removed immediately.
func (s *Server) Delete(kind, ns, name string) error {
	for {
		o, err := s.Get(kind, ns, name)
		if err != nil {
			return err
		}
		if len(o.Finalizers) == 0 {
			_, err := s.store.Delete(keyOf(kind, ns, name), mvcc.NoCheck)
			return err
		}
		if o.DeletionTimestamp != nil {
			return nil
		}
		now := s.Now()
		o.DeletionTimestamp = &now
		expect, _ := strconv.ParseInt(o.ResourceVersion, 10, 64)
		if _, err := s.store.Put(keyOf(kind, ns, name), encode(o), expect); err == nil {
			return nil
		}
	}
}

// List returns objects and the resourceVersion the answer is consistent with.
func (s *Server) List(kind, ns string) ([]Object, string) {
	kvs, rev := s.store.Range(prefixOf(kind, ns))
	out := make([]Object, 0, len(kvs))
	for _, kv := range kvs {
		out = append(out, decode(kv))
	}
	return out, strconv.FormatInt(rev, 10)
}

type Watch struct {
	C <-chan Event
	w *mvcc.Watcher
}

func (w *Watch) Stop()      { w.w.Stop() }
func (w *Watch) Err() error { return w.w.Err() }

// Watch streams changes AFTER resourceVersion rv. ErrGone means rv was compacted away: relist.
func (s *Server) Watch(kind, ns, rv string) (*Watch, error) {
	from, err := strconv.ParseInt(rv, 10, 64)
	if err != nil {
		return nil, fmt.Errorf("bad resourceVersion %q", rv)
	}
	w, err := s.store.Watch(prefixOf(kind, ns), from+1)
	if errors.Is(err, mvcc.ErrCompacted) {
		return nil, ErrGone
	}
	if err != nil {
		return nil, err
	}
	out := make(chan Event, 64)
	go func() {
		defer close(out)
		for ev := range w.C {
			var e Event
			switch {
			case ev.Type == mvcc.Delete:
				o := decode(*ev.PrevKV)
				o.ResourceVersion = strconv.FormatInt(ev.KV.ModRev, 10) // the deletion's own revision
				e = Event{Deleted, o}
			case ev.PrevKV == nil:
				e = Event{Added, decode(ev.KV)}
			default:
				e = Event{Modified, decode(ev.KV)}
			}
			out <- e
		}
	}()
	return &Watch{C: out, w: w}, nil
}

// Compact exposes etcd compaction (the API server does this on a timer, default every 5 minutes).
func (s *Server) Compact() { s.store.Compact(s.store.Revision()) }
```

### Walkthrough A: happy path, with the retry-on-conflict idiom

```
 controller: GET rs/web                 (rv=7)
 controller: modify .status.replicas
 controller: PUT /status (rv=7)         --> 200, rv=9
```

### Walkthrough B: contention

```
 A: GET (rv=7)          B: GET (rv=7)
 A: PUT status (rv=7)   --> 200, rv=9
                        B: PUT spec   (rv=7)   --> 409 Conflict ("the object has been modified")
                        B: GET (rv=9) -> reapply -> PUT (rv=9) --> 200
```

The canonical client-go helper is `retry.RetryOnConflict(retry.DefaultRetry, func() error { /* GET, mutate, UPDATE */ })`. The trap: **the closure must re-GET inside the retry**. Retrying the same stale object just fails again.

### Walkthrough C: error and recovery (finalizer + watch gap)

```
 1. DELETE pvc/data             -> finalizers=[kubernetes.io/pvc-protection] -> deletionTimestamp set
 2. pvc-protection controller sees no pod uses it -> UPDATE removing its finalizer
 3. apiserver: finalizers empty + deletionTimestamp set -> delete key, emit DELETED event

 Failure: controller crashed at step 2 -> object stays Terminating forever.
 Fix:     restart the controller; as a last resort remove the finalizer by hand (kubectl patch ... --type=merge -p '{"metadata":{"finalizers":null}}'),
          accepting that you skip its cleanup.
```

The tests in `api/server_test.go` assert each of these: 409 on stale `ResourceVersion`, `generation` unchanged by status updates, tombstone-then-removal with finalizers, and `ErrGone` after compaction.

### Server-side apply in one paragraph

SSA (GA since 1.22) records which *manager* owns each field in `managedFields`. Applying a field someone else owns returns a conflict unless you force; fields you stop sending are removed *only if you owned them*. This replaces three-way-merge `kubectl apply` annotations for most workflows and is the right default for controllers that own part of an object.

---

## 4. Informers and the work queue

### Analogy: a local copy of the phone book plus a to-do tray

Calling directory assistance for every lookup is slow and overloads the operator. Instead you keep a local phone book that the operator updates by sending you changes (informer cache). When a number changes, you drop a sticky note "check Smith" in your to-do tray (workqueue). Two notes for Smith while you are busy become one note.

### The informer pipeline

```
   API server                                     your process
 +------------+   LIST (rv=0 ok)   +-----------+  Replace/Add/Update/Delete  +---------------+
 |  watch     | -----------------> | Reflector | --------------------------> | Store/Indexer | <-- Get / List / ByIndex
 |  cache     |   WATCH from list  |           |                             |  (thread-safe |     (no API calls)
 |            | -----------------> |           |                             |   map + idx)  |
 +------------+   410 => re-LIST   +-----------+                             +-------+-------+
                                                                                      |
                                                                          event handlers (OnAdd/OnUpdate/OnDelete)
                                                                                      |
                                                                                +-----v-----+
                                                                                | workqueue |  key = "ns/name"
                                                                                +-----+-----+
                                                                                      |
                                                                              N worker goroutines
```

Key properties:

- **List-then-watch** gives a gap-free stream (Chapter 2).
- **Relist replaces the whole cache** and *synthesizes* deletes for objects that vanished while the watch was down. Handlers must therefore tolerate a delete event that carries the *last known state* (client-go's `DeletedFinalStateUnknown` tombstone).
- **The cache is stale by design.** It is eventually consistent with etcd; every controller bug in Chapter 5 comes from forgetting that.
- **Shared informers**: one Reflector + store per resource type per process, many handlers, so 20 controllers do not open 20 watches on Pods.

### Hands-on: `informer.Informer`

```go
// Package informer is the heart of every controller: a Reflector that lists then watches the API server,
// feeding a local thread-safe cache (the Indexer) and notifying handlers. Controllers read the CACHE,
// not the API server, so a controller costs the server one watch no matter how many reconciles it runs.
package informer

import (
	"context"
	"errors"
	"sync"
	"sync/atomic"
	"time"

	"k8sdeep/api"
)

type Handler struct {
	OnAdd    func(o api.Object)
	OnUpdate func(old, cur api.Object)
	OnDelete func(o api.Object)
}

// IndexFunc maps an object to index values (e.g. its owner UID) so lookups are O(1) instead of a scan.
type IndexFunc func(o api.Object) []string

type Informer struct {
	srv       *api.Server
	kind, ns  string
	handlers  []Handler
	indexFns  map[string]IndexFunc
	mu        sync.RWMutex
	items     map[string]api.Object
	indices   map[string]map[string]map[string]struct{} // index name -> value -> set of keys
	synced    chan struct{}
	syncOnce  sync.Once
	lastRV    string
	gate      atomic.Pointer[func()] // read by the consume goroutine, written by tests: must be synchronised
	Relists   atomic.Int64           // how many times we had to LIST again (a rising value means 410s or watch failures)
	retryWait time.Duration
}

func New(srv *api.Server, kind, ns string) *Informer {
	return &Informer{srv: srv, kind: kind, ns: ns, indexFns: map[string]IndexFunc{},
		items: map[string]api.Object{}, indices: map[string]map[string]map[string]struct{}{},
		synced: make(chan struct{}), retryWait: 20 * time.Millisecond}
}

func (i *Informer) AddHandler(h Handler)                { i.handlers = append(i.handlers, h) }
func (i *Informer) AddIndexer(name string, f IndexFunc) { i.indexFns[name] = f }

// SetApplyGate lets tests (or fault injection) delay applying each event to the cache: it simulates a slow
// or lagging informer, the situation that makes naive controllers over-create objects.
func (i *Informer) SetApplyGate(f func()) {
	if f == nil {
		i.gate.Store(nil)
		return
	}
	i.gate.Store(&f)
}

func (i *Informer) HasSynced() bool {
	select {
	case <-i.synced:
		return true
	default:
		return false
	}
}

func (i *Informer) WaitForSync(ctx context.Context) bool {
	select {
	case <-i.synced:
		return true
	case <-ctx.Done():
		return false
	}
}

func (i *Informer) Get(key string) (api.Object, bool) {
	i.mu.RLock()
	defer i.mu.RUnlock()
	o, ok := i.items[key]
	return o.DeepCopy(), ok // hand out COPIES: mutating a cached object corrupts every other reader
}

func (i *Informer) ByIndex(name, value string) []api.Object {
	i.mu.RLock()
	defer i.mu.RUnlock()
	var out []api.Object
	for k := range i.indices[name][value] {
		out = append(out, i.items[k].DeepCopy())
	}
	return out
}

func (i *Informer) List() []api.Object {
	i.mu.RLock()
	defer i.mu.RUnlock()
	out := make([]api.Object, 0, len(i.items))
	for _, o := range i.items {
		out = append(out, o.DeepCopy())
	}
	return out
}

// Run is the Reflector loop:  LIST (full state + rv)  ->  WATCH from rv  ->  on 410 or error: LIST again.
func (i *Informer) Run(ctx context.Context) {
	for ctx.Err() == nil {
		objs, rv := i.srv.List(i.kind, i.ns)
		i.replace(objs)
		i.lastRV = rv
		i.syncOnce.Do(func() { close(i.synced) })

		for ctx.Err() == nil {
			w, err := i.srv.Watch(i.kind, i.ns, i.lastRV)
			if errors.Is(err, api.ErrGone) { // our resourceVersion was compacted: the only correct response is a full relist
				break
			}
			if err != nil {
				select {
				case <-time.After(i.retryWait):
				case <-ctx.Done():
				}
				continue
			}
			i.consume(ctx, w)
			w.Stop()
			if w.Err() != nil { // cancelled as a slow consumer: events were dropped, so the cache can no longer be trusted
				break
			}
		}
		i.Relists.Add(1)
	}
}

func (i *Informer) consume(ctx context.Context, w *api.Watch) {
	for {
		select {
		case ev, ok := <-w.C:
			if !ok {
				return
			}
			if g := i.gate.Load(); g != nil {
				(*g)()
			}
			i.apply(ev)
			i.lastRV = ev.Object.ResourceVersion
		case <-ctx.Done():
			return
		}
	}
}

func (i *Informer) apply(ev api.Event) {
	key := ev.Object.Key()
	i.mu.Lock()
	old, existed := i.items[key]
	if existed {
		i.unindex(key, old)
	}
	if ev.Type == api.Deleted {
		delete(i.items, key)
	} else {
		i.items[key] = ev.Object
		i.index(key, ev.Object)
	}
	i.mu.Unlock()
	// handlers run OUTSIDE the lock and must be cheap (enqueue a key); a slow handler stalls the whole informer
	for _, h := range i.handlers {
		switch {
		case ev.Type == api.Deleted && h.OnDelete != nil:
			h.OnDelete(ev.Object)
		case !existed && h.OnAdd != nil:
			h.OnAdd(ev.Object)
		case existed && ev.Type != api.Deleted && h.OnUpdate != nil:
			h.OnUpdate(old, ev.Object)
		}
	}
}

// replace swaps the cache for a fresh LIST and synthesises the events the watch would have delivered.
func (i *Informer) replace(objs []api.Object) {
	fresh := map[string]api.Object{}
	for _, o := range objs {
		fresh[o.Key()] = o
	}
	i.mu.RLock()
	var gone []api.Object
	for k, o := range i.items {
		if _, ok := fresh[k]; !ok {
			gone = append(gone, o)
		}
	}
	i.mu.RUnlock()
	for _, o := range gone { // objects that vanished while we were disconnected (client-go: DeletedFinalStateUnknown)
		i.apply(api.Event{Type: api.Deleted, Object: o})
	}
	for _, o := range objs {
		i.mu.RLock()
		old, ok := i.items[o.Key()]
		i.mu.RUnlock()
		if !ok {
			i.apply(api.Event{Type: api.Added, Object: o})
		} else if old.ResourceVersion != o.ResourceVersion {
			i.apply(api.Event{Type: api.Modified, Object: o})
		}
	}
}

func (i *Informer) index(key string, o api.Object) {
	for name, f := range i.indexFns {
		for _, v := range f(o) {
			if i.indices[name] == nil {
				i.indices[name] = map[string]map[string]struct{}{}
			}
			if i.indices[name][v] == nil {
				i.indices[name][v] = map[string]struct{}{}
			}
			i.indices[name][v][key] = struct{}{}
		}
	}
}

func (i *Informer) unindex(key string, o api.Object) {
	for name, f := range i.indexFns {
		for _, v := range f(o) {
			delete(i.indices[name][v], key)
		}
	}
}
```

Notes on the code:

- `replace()` diffs the new list against the cache and emits synthetic add/update/delete; this is the relist path.
- Indexers (`AddIndexer`) maintain secondary indexes (e.g. pods by owner UID) so controllers never scan the full cache.
- `SetApplyGate` is a test hook that freezes cache application so we can *manufacture staleness* deterministically (used by the controller tests). The gate is an `atomic.Pointer`; the first version used a plain field and **the race detector caught it** (a read in the apply loop against a write from the test goroutine).

### The work queue: the three sets

```
                 Add(k)                         Get()                          Done(k)
  producers ---------------> [ queue (FIFO) ] ------------> [ processing set ] ----------> (gone)
                               ^   dedup via                    |
                               |   dirty set                    | if Add(k) arrived while k was processing:
                               +--------------------------------+ k stays in `dirty`, re-enqueued on Done(k)
```

Three invariants, each of which exists to prevent a specific bug:

| Invariant | Mechanism | Prevents |
|---|---|---|
| **Deduplication** | `dirty` set | 1000 events for one pod becoming 1000 reconciles. |
| **Per-key mutual exclusion** | `processing` set | Two workers reconciling the same key concurrently and racing each other's writes. |
| **No lost wakeups** | re-queue on `Done` if key was re-added during processing | A change arriving mid-reconcile being forgotten. |

On top sits **rate-limited requeue**: `AddRateLimited(k)` delays by `base * 2^failures(k)` capped at `max`; `Forget(k)` resets the counter on success. Failures of key A never slow key B (per-item limiter, which is why client-go also composes it with an overall bucket limiter).

```go
// Package workqueue reproduces the semantics of client-go's workqueue, the piece that makes
// controllers safe: de-duplication, "never process the same key concurrently", and
// "re-queue a key that changed while it was being processed".
package workqueue

import (
	"math"
	"sync"
	"time"
)

// Queue holds three structures; the interplay IS the algorithm:
//
//	queue       FIFO order of keys that are ready to be handed out
//	dirty       keys that need processing (set: gives de-duplication)
//	processing  keys currently handed to a worker
type Queue[T comparable] struct {
	mu           sync.Mutex
	cond         *sync.Cond
	queue        []T
	dirty        map[T]struct{}
	processing   map[T]struct{}
	shuttingDown bool
	// rate limiting state
	failures map[T]int
	base     time.Duration
	max      time.Duration
}

func New[T comparable](base, max time.Duration) *Queue[T] {
	q := &Queue[T]{dirty: map[T]struct{}{}, processing: map[T]struct{}{}, failures: map[T]int{}, base: base, max: max}
	q.cond = sync.NewCond(&q.mu)
	return q
}

// Add marks item dirty. If it is already waiting, nothing changes (1000 events for one key => 1 reconcile).
// If it is being processed right now it is NOT queued yet: Done will queue it, so two workers never hold the same key.
func (q *Queue[T]) Add(item T) {
	q.mu.Lock()
	defer q.mu.Unlock()
	if q.shuttingDown {
		return
	}
	if _, ok := q.dirty[item]; ok {
		return
	}
	q.dirty[item] = struct{}{}
	if _, ok := q.processing[item]; ok {
		return
	}
	q.queue = append(q.queue, item)
	q.cond.Signal()
}

// Get blocks until an item is available. The caller MUST call Done(item) afterwards.
func (q *Queue[T]) Get() (item T, shutdown bool) {
	q.mu.Lock()
	defer q.mu.Unlock()
	for len(q.queue) == 0 && !q.shuttingDown {
		q.cond.Wait()
	}
	if len(q.queue) == 0 {
		return item, true
	}
	item, q.queue = q.queue[0], q.queue[1:]
	q.processing[item] = struct{}{}
	delete(q.dirty, item)
	return item, false
}

// Done ends processing. If the key was Add()ed while it was processing, it goes back to the queue now.
func (q *Queue[T]) Done(item T) {
	q.mu.Lock()
	defer q.mu.Unlock()
	delete(q.processing, item)
	if _, ok := q.dirty[item]; ok {
		q.queue = append(q.queue, item)
		q.cond.Signal()
	}
}

func (q *Queue[T]) Len() int { q.mu.Lock(); defer q.mu.Unlock(); return len(q.queue) }

func (q *Queue[T]) ShutDown() { q.mu.Lock(); q.shuttingDown = true; q.mu.Unlock(); q.cond.Broadcast() }

// AddRateLimited re-queues after base*2^failures (capped). Per-item exponential backoff protects the API server
// from a controller that fails on one poisoned object in a tight loop.
func (q *Queue[T]) AddRateLimited(item T) {
	q.mu.Lock()
	n := q.failures[item]
	q.failures[item] = n + 1
	d := time.Duration(math.Min(float64(q.base)*math.Pow(2, float64(n)), float64(q.max)))
	q.mu.Unlock()
	time.AfterFunc(d, func() { q.Add(item) }) // client-go uses one heap + one goroutine; a timer per item is fine for a teaching version
}

// Forget resets the backoff after a success. Forgetting to call it is a classic bug: the next failure starts at the old delay.
func (q *Queue[T]) Forget(item T) { q.mu.Lock(); delete(q.failures, item); q.mu.Unlock() }

func (q *Queue[T]) NumRequeues(item T) int { q.mu.Lock(); defer q.mu.Unlock(); return q.failures[item] }
```

The generic `Queue[T comparable]` here mirrors client-go's typed workqueue (generic API available in recent client-go releases **(verify exact minor)**). `TestPerKeyExclusion` hammers one key from many workers and asserts no two ever hold it concurrently.

---

## 5. Controllers: level-triggered reconciliation and expectations

### Analogy: a thermostat, not a stopwatch

A thermostat does not count "someone opened the window 3 times". It reads the temperature, compares it to the target, and acts on the difference. If it misses ten window openings, the next reading is still right. That is **level-triggered**. An *edge-triggered* controller ("on delete event, create replacement") breaks the moment one event is lost, duplicated or reordered.

### The reconcile contract

```
 func Reconcile(key) error:
     desired := cache.Get(key)                 // may be gone => cleanup path
     observed := listChildren(desired)         // from CACHE via an index, not the API
     diff := compare(desired, observed)
     apply the minimal action(s)               // create/delete/patch via API
     update status
     return nil / err                          // err => rate-limited requeue
```

Rules: **idempotent** (running twice is the same as once), **no reliance on which event woke you**, **read from cache, write to API**, **status written separately**.

### The trap: acting on a stale cache

The ReplicaSet controller wants 3 pods. It creates 3. Before its informer has *observed* those creates, a second reconcile fires (a status update, a resync, any event). The cache still shows 0 pods, so it creates 3 more.

```
 time  API server (truth)    controller cache     reconcile decision
 t0    0 pods                0 pods               want 3, have 0 -> CREATE 3
 t1    3 pods                0 pods  (lag)        <-- second reconcile fires
 t2                          0 pods               want 3, have 0 -> CREATE 3   <== BUG: 6 pods
 t3    6 pods                3 pods ...
```

The fix in the real ReplicaSet controller is **ControllerExpectations**: before issuing creates/deletes, record "I expect to observe N adds/deletes for key K". Event handlers decrement as they see them; `Reconcile` refuses to act on a key whose expectations are unsatisfied (with a 5-minute expiry as a safety net so a lost event cannot wedge the key forever).

```
 Reconcile(K):
    if !expectations.Satisfied(K): return          // my last action not yet visible in cache
    ...
    expectations.Expect(K, adds=3)                 // BEFORE calling Create
    for i<3: create()  (on failure: expectations.Observed(K, add) // it will never show up)
```

### Hands-on: naive vs expectations, same harness

`rsctl.Controller` has a switch `UseExp`. The test freezes the informer apply gate to force staleness, triggers two reconciles, and counts pods. **Captured result (3 consecutive runs, deterministic):**

```
 naive controller         : 6 pods  (wanted 3)   <-- over-creation
 with expectations        : 3 pods
```

```go
// Package rsctl is a ReplicaSet-style controller built from informer + workqueue, in two versions:
//
//	Naive         reads its informer cache and acts on the difference.     BUG: the cache lags behind its own writes.
//	WithExpectations  remembers how many creates/deletes it has issued and waits to SEE them in the cache.
//
// The second is what kube-controller-manager's ReplicaSet, Job and DaemonSet controllers do
// (ControllerExpectations, with a 5-minute expiry as a safety valve).
package rsctl

import (
	"context"
	"fmt"
	"sync"
	"sync/atomic"
	"time"

	"k8sdeep/api"
	"k8sdeep/informer"
	"k8sdeep/workqueue"
)

const ExpectationsTimeout = 5 * time.Minute

type expectation struct {
	add, del int
	at       time.Time
}

type Expectations struct {
	mu sync.Mutex
	m  map[string]*expectation
}

func NewExpectations() *Expectations { return &Expectations{m: map[string]*expectation{}} }

// Expect is called BEFORE issuing the writes: counting after would race the informer event that decrements it.
func (e *Expectations) Expect(key string, add, del int) {
	e.mu.Lock()
	e.m[key] = &expectation{add: add, del: del, at: time.Now()}
	e.mu.Unlock()
}
func (e *Expectations) Observed(key string, add, del int) {
	e.mu.Lock()
	if x := e.m[key]; x != nil {
		x.add -= add
		x.del -= del
	}
	e.mu.Unlock()
}

// Satisfied: nothing pending, never set, or expired (a lost event must not block this key forever).
func (e *Expectations) Satisfied(key string) bool {
	e.mu.Lock()
	defer e.mu.Unlock()
	x := e.m[key]
	return x == nil || (x.add <= 0 && x.del <= 0) || time.Since(x.at) > ExpectationsTimeout
}

type Controller struct {
	API    *api.Server
	RS     *informer.Informer
	Pods   *informer.Informer
	Queue  *workqueue.Queue[string]
	Exp    *Expectations
	UseExp bool
	seq    atomic.Int64
}

func New(srv *api.Server, useExpectations bool) *Controller {
	c := &Controller{API: srv, RS: informer.New(srv, "ReplicaSet", "d"), Pods: informer.New(srv, "Pod", "d"),
		Queue: workqueue.New[string](5*time.Millisecond, time.Second), Exp: NewExpectations(), UseExp: useExpectations}
	c.Pods.AddIndexer("owner", func(o api.Object) []string { return []string{o.OwnerUID} })
	c.RS.AddHandler(informer.Handler{
		OnAdd:    func(o api.Object) { c.Queue.Add(o.Key()) },
		OnUpdate: func(_, o api.Object) { c.Queue.Add(o.Key()) },
	})
	c.Pods.AddHandler(informer.Handler{
		OnAdd: func(o api.Object) {
			if rs, ok := c.ownerKey(o); ok {
				c.Exp.Observed(rs, 1, 0) // the informer SAW our create: the cache has caught up for this one
				c.Queue.Add(rs)
			}
		},
		OnDelete: func(o api.Object) {
			if rs, ok := c.ownerKey(o); ok {
				c.Exp.Observed(rs, 0, 1)
				c.Queue.Add(rs)
			}
		},
	})
	return c
}

func (c *Controller) ownerKey(pod api.Object) (string, bool) {
	for _, rs := range c.RS.List() {
		if rs.UID == pod.OwnerUID {
			return rs.Key(), true
		}
	}
	return "", false
}

// Reconcile drives ONE ReplicaSet toward spec.replicas. It is level-triggered: it ignores which event woke it
// and recomputes from current state, so a missed or duplicated event cannot make it wrong.
func (c *Controller) Reconcile(key string) error {
	rs, ok := c.RS.Get(key)
	if !ok {
		return nil
	}
	if c.UseExp && !c.Exp.Satisfied(key) {
		return nil // our earlier writes are not visible in the cache yet: acting now would double-count
	}
	want := int(rs.Spec["replicas"].(float64))
	var active []api.Object
	for _, p := range c.Pods.ByIndex("owner", rs.UID) {
		if p.DeletionTimestamp == nil {
			active = append(active, p)
		}
	}
	diff := want - len(active)
	switch {
	case diff > 0:
		if c.UseExp {
			c.Exp.Expect(key, diff, 0)
		}
		for i := 0; i < diff; i++ {
			name := fmt.Sprintf("%s-%d", rs.Name, c.seq.Add(1))
			if _, err := c.API.Create(api.Object{Kind: "Pod", Namespace: rs.Namespace, Name: name, OwnerUID: rs.UID}); err != nil {
				if c.UseExp {
					c.Exp.Observed(key, 1, 0) // this create will never be observed: lower the expectation or we stall for 5 minutes
				}
				return err
			}
		}
	case diff < 0:
		if c.UseExp {
			c.Exp.Expect(key, 0, -diff)
		}
		for i := 0; i < -diff; i++ {
			if err := c.API.Delete("Pod", rs.Namespace, active[i].Name); err != nil {
				if c.UseExp {
					c.Exp.Observed(key, 0, 1)
				}
				return err
			}
		}
	}
	return nil
}

// Run starts informers and workers. Workers share ONE queue; the queue guarantees one worker per key.
func (c *Controller) Run(ctx context.Context, workers int) {
	go c.RS.Run(ctx)
	go c.Pods.Run(ctx)
	c.RS.WaitForSync(ctx)
	c.Pods.WaitForSync(ctx) // never reconcile from a cache that has not completed its first LIST
	for w := 0; w < workers; w++ {
		go func() {
			for {
				key, down := c.Queue.Get()
				if down {
					return
				}
				if err := c.Reconcile(key); err != nil {
					c.Queue.AddRateLimited(key) // back off per key
				} else {
					c.Queue.Forget(key)
				}
				c.Queue.Done(key)
			}
		}()
	}
	<-ctx.Done()
	c.Queue.ShutDown()
}
```

#### Subtle traps

| Trap | Detail |
|---|---|
| Forgetting `Observed` on a *failed* create | The expected add never arrives; the key is blocked until the 5-minute expiry. Always lower the expectation on API error. |
| Using the live API for reads inside Reconcile | Defeats the cache, hammers the API server at scale, and still doesn't remove the need for conflict handling. |
| Mutating objects obtained from the cache | The cache returns shared pointers; mutate a **deep copy**. Mutating in place silently corrupts every other controller's view. |
| `status` write loops | Writing status that changes every reconcile (timestamps) produces an update event, which triggers a reconcile, which writes status... Only write when the computed status differs. |
| Ignoring `deletionTimestamp` | Creating children for an object that is being deleted resurrects work the garbage collector is about to delete. |

---

## 6. Leader election and fencing

### Analogy: a baton in a relay, with a dead-man's timer

Only the runner holding the baton may run. The baton carries a stopwatch: if the holder does not touch it for a while, any other runner may take it. The *holder* must stop running when **it** realises it has not touched the baton in time, even if it never learns someone else took it.

### Mechanism: a Lease object plus compare-and-swap

```
 Lease (coordination.k8s.io/v1)           holderIdentity     "pod-a"
   spec.holderIdentity                    leaseDurationSeconds 15
   spec.leaseDurationSeconds              renewTime          <heartbeat>
   spec.renewTime                         leaseTransitions   7   <-- incremented on every change of holder
   spec.leaseTransitions

 acquire/renew:  GET lease -> decide -> UPDATE with resourceVersion (CAS)
                      only ONE concurrent updater can win a given resourceVersion
```

Three timing parameters with a required ordering:

```
 RetryPeriod  <  RenewDeadline  <  LeaseDuration          (client-go defaults: 2s, 10s, 15s)
 how often      how long the leader      how long followers wait
 to try         may keep failing to      (since THEY last saw a change) before taking over
                renew before giving up
```

### The two subtle correctness points

1. **Followers judge expiry by their own clock, measured from when they *observed* the last change** to the record, not by comparing `renewTime` with `time.Now()`. This avoids dependence on synchronized clocks across nodes (only the *rate* of clocks must be similar).
2. **Election does not give mutual exclusion on side effects.** A paused leader (GC stall, VM freeze, network partition) can wake up after the lease moved and still *believe* it leads for up to `RenewDeadline`. Anything with external side effects needs a **fencing token** that the resource checks. `leaseTransitions` is such a token: monotonic across holder changes. Real controllers usually avoid the problem by making every write a CAS on the object they own, so a stale leader's write simply 409s.

### Walkthrough: failover

```
 t=0     A holds lease (transitions=1), renews every RetryPeriod
 t=1     A is killed (no release)
 t=1..   B polls; sees no change in record for LeaseDuration (its own timer)
 t=1+LD  B UPDATE(holder=B, transitions=2) with CAS rv  -> wins;  C's concurrent attempt 409s
         B.OnStarted(ctx, token=2)
```

### Hands-on: `leaderelection.Elector`

```go
// Package leaderelection implements Kubernetes' Lease-based leader election on top of the optimistic-concurrency
// API (as client-go/tools/leaderelection does). The lease is a normal object; "who is leader" is whoever's identity is
// in holderIdentity and keeps renewing it. All safety comes from compare-and-swap on resourceVersion.
package leaderelection

import (
	"context"
	"errors"
	"sync"
	"time"

	"k8sdeep/api"
)

type Config struct {
	API           *api.Server
	Namespace     string
	Name          string
	Identity      string
	LeaseDuration time.Duration // how long a non-renewed lease stays valid for OTHERS
	RenewDeadline time.Duration // how long the leader keeps trying to renew before giving up (must be < LeaseDuration)
	RetryPeriod   time.Duration
	ReleaseOnExit bool
	OnStarted     func(ctx context.Context, token int64) // token = leaseTransitions: a fencing token, see below
	OnStopped     func()
}

type Elector struct {
	cfg Config
	mu  sync.Mutex
	// What this process LAST OBSERVED, and WHEN IT OBSERVED IT ON ITS OWN CLOCK.
	// Expiry is judged as "the record has not changed for LeaseDuration of MY time", never by comparing the
	// holder's renewTime timestamp with my wall clock: that would make correctness depend on clock skew between nodes.
	observedHolder string
	observedRV     string
	observedAt     time.Time
}

func New(cfg Config) (*Elector, error) {
	if cfg.RenewDeadline >= cfg.LeaseDuration || cfg.RetryPeriod >= cfg.RenewDeadline {
		return nil, errors.New("require RetryPeriod < RenewDeadline < LeaseDuration")
	}
	return &Elector{cfg: cfg}, nil
}

// Run blocks: acquire -> lead until renewal fails or ctx ends -> return.
func (e *Elector) Run(ctx context.Context) {
	if !e.acquire(ctx) {
		return
	}
	lctx, cancel := context.WithCancel(ctx)
	defer cancel()
	token := e.currentTransitions()
	if e.cfg.OnStarted != nil {
		go e.cfg.OnStarted(lctx, token)
	}
	e.renew(lctx)
	cancel() // stop leader work FIRST, then (optionally) release
	if e.cfg.ReleaseOnExit {
		e.release()
	}
	if e.cfg.OnStopped != nil {
		e.cfg.OnStopped()
	}
}

func (e *Elector) acquire(ctx context.Context) bool {
	t := time.NewTicker(e.cfg.RetryPeriod)
	defer t.Stop()
	for {
		if e.tryAcquireOrRenew() {
			return true
		}
		select {
		case <-t.C:
		case <-ctx.Done():
			return false
		}
	}
}

// renew keeps renewing every RetryPeriod; if no renewal succeeds within RenewDeadline it returns, which means
// "I can no longer prove I am the leader": stop leading BEFORE the lease expires for everyone else.
func (e *Elector) renew(ctx context.Context) {
	t := time.NewTicker(e.cfg.RetryPeriod)
	defer t.Stop()
	lastOK := time.Now()
	for {
		select {
		case <-ctx.Done():
			return
		case <-t.C:
			if e.tryAcquireOrRenew() {
				lastOK = time.Now()
			} else if time.Since(lastOK) > e.cfg.RenewDeadline {
				return
			}
		}
	}
}

func (e *Elector) tryAcquireOrRenew() bool {
	now := time.Now()
	cur, err := e.cfg.API.Get("Lease", e.cfg.Namespace, e.cfg.Name)
	if errors.Is(err, api.ErrNotFound) {
		_, err := e.cfg.API.Create(api.Object{Kind: "Lease", Namespace: e.cfg.Namespace, Name: e.cfg.Name,
			Spec: map[string]any{"holder": e.cfg.Identity, "transitions": float64(0)}})
		if err == nil {
			e.observe(e.cfg.Identity, "", now)
		}
		return err == nil
	}
	if err != nil {
		return false
	}
	holder, _ := cur.Spec["holder"].(string)
	e.mu.Lock()
	// the record changed since I last looked -> restart MY local expiry clock
	if holder != e.observedHolder || cur.ResourceVersion != e.observedRV {
		e.observedHolder, e.observedRV, e.observedAt = holder, cur.ResourceVersion, now
	}
	held := holder != "" && holder != e.cfg.Identity && now.Sub(e.observedAt) < e.cfg.LeaseDuration
	e.mu.Unlock()
	if held {
		return false // someone else holds a lease that has not (locally) expired
	}
	next := cur.DeepCopy()
	tr, _ := next.Spec["transitions"].(float64)
	if holder != e.cfg.Identity {
		tr++ // ownership changed hands: bump the fencing token
	}
	next.Spec = map[string]any{"holder": e.cfg.Identity, "transitions": tr, "renew": now.UnixNano()}
	upd, err := e.cfg.API.Update(next) // CAS on resourceVersion: if two candidates race, exactly one wins
	if err != nil {
		return false
	}
	e.observe(e.cfg.Identity, upd.ResourceVersion, now)
	return true
}

func (e *Elector) observe(holder, rv string, at time.Time) {
	e.mu.Lock()
	e.observedHolder, e.observedRV, e.observedAt = holder, rv, at
	e.mu.Unlock()
}

func (e *Elector) release() {
	cur, err := e.cfg.API.Get("Lease", e.cfg.Namespace, e.cfg.Name)
	if err != nil || cur.Spec["holder"] != e.cfg.Identity {
		return
	}
	cur.Spec = map[string]any{"holder": "", "transitions": cur.Spec["transitions"]}
	_, _ = e.cfg.API.Update(cur)
}

func (e *Elector) currentTransitions() int64 {
	cur, err := e.cfg.API.Get("Lease", e.cfg.Namespace, e.cfg.Name)
	if err != nil {
		return -1
	}
	f, _ := cur.Spec["transitions"].(float64)
	return int64(f)
}
```

**Captured results** (3 runs, `-race`; `LeaseDuration=300ms`, `RenewDeadline=200ms`, `RetryPeriod=30ms`):

```
 kill leader (no release) -> new leader acquires after 320-350 ms   (~ LeaseDuration + <=1 RetryPeriod)
 fencing token observed by the new leader                          : 1
 max simultaneous leaders across the whole test                    : 1
 graceful release (ReleaseOnExit) -> handover                      : ~20 ms
```

The ~20 ms vs ~300 ms difference is the entire reason `ReleaseOnExit` exists: a deploying leader that clears `holderIdentity` on shutdown lets the next pod take over immediately instead of making the cluster wait out the lease. The trap: release **only after your work loop has actually stopped**, otherwise the successor starts while you are still writing.

#### Trade-off table

| Lease/Renew/Retry | Failover time | Risk |
|---|---|---|
| 15s / 10s / 2s (defaults) | ~15-17s | Conservative: tolerates API server blips. |
| 5s / 3s / 1s | ~5-6s | More spurious leadership loss when the API server or etcd is slow; every loss restarts controllers' caches. |
| Aggressive (<3s) | ~3s | Leadership flapping under load, which is worse than slow failover. |

Newer releases add **coordinated leader election** (alpha 1.31, further stages later) so a control-plane component version skew picks the *lowest-version* candidate as leader **(verify stage on your minor)**.

---

## 7. The scheduler

### Analogy: a hotel front desk

Guests (Pods) arrive with requirements (rooms with a view, two beds). The desk first *eliminates* rooms that cannot work (Filter), then *ranks* the rest (Score), picks one, and writes the guest's name on the room **immediately in its own ledger** before the key card machine finishes (Assume), so the next guest at the desk does not get the same room.

### Structure: two cycles

```
   Pod created, spec.nodeName == ""
            |
      +-----v------+   queues: activeQ (heap by priority)   backoffQ (timed)   unschedulablePods
      | scheduling |   PreEnqueue -> QueueSort -> PreFilter -> FILTER -> PostFilter(preemption on failure)
      |   cycle    |   -> PreScore -> SCORE -> NormalizeScore -> Reserve -> Permit
      | (SERIAL,   |   uses an immutable SNAPSHOT of nodes + the assume cache
      |  one pod)  |
      +-----+------+
            | ASSUME: add pod to cache on chosen node  (so cycle N+1 sees it)
            v
      +------------+   PreBind (e.g. volume bind) -> Bind (POST pods/binding) -> PostBind
      |  binding   |   runs in its OWN goroutine; failure => Unreserve + FORGET assumed pod + requeue
      |   cycle    |
      +------------+
```

The scheduling cycle is **serial by design**: one pod at a time makes the cache consistent without cross-plugin locking. Throughput comes from keeping the cycle cheap and moving all slow I/O (the bind call, volume provisioning waits) into the concurrent binding cycle.

### Data structures

```
 Pod request     = sum(container requests), max with init containers, + pod overhead
 NodeInfo        = { Node, Pods[], Requested{milliCPU,mem,...}, Allocatable{...}, UsedPorts, ImageStates, ... }
 Snapshot        = ordered list of NodeInfo, copied incrementally from the cache each cycle
 Assumed pod     = pod placed in cache with the chosen nodeName BEFORE the API confirms; expires if bind never confirms
```

### Filter then score, and why it does not look at every node

Scoring all N nodes for every pod is O(pods x nodes). The scheduler instead **stops filtering once it has found enough feasible nodes**:

```
 numFeasible = clamp( N * pct / 100 ,  min = 100 )          if N < 100: examine all
 pct (when percentageOfNodesToScore unset) = max(5, 50 - N/125)

   N =   100  -> all 100          N = 1000 -> pct 42% -> 420
   N =  5000  -> pct 10% -> 500   N = 6000 -> pct  5% (2 clamped up) -> 300
```

A **rotating start index** means successive pods begin their search at different nodes, so "stop early" does not systematically favour the first nodes. Consequence: on large clusters the scheduler returns a *good* node, not the *best* node. That is a deliberate trade, and the reason a hand-tuned `percentageOfNodesToScore: 100` is a latency cost, not a free quality win.

### The key trap: binding is slow, the next cycle is immediate

Without Assume, pod B's cycle reads a cache in which pod A's resources are still free because A's bind call has not completed:

```
 node "only": 1000m allocatable      pods A=600m, B=600m
 cycle(A): fits -> choose "only"  --> spawn bind(A)  [20 ms in flight]
 cycle(B): cache says 0m used -> fits -> choose "only"  --> bind(B)     <== overcommit: 1200m on 1000m
```

### Hands-on: `scheduler.Scheduler`

The implementation has Filter (resources, nodeSelector, taints/tolerations), Score (LeastAllocated + BalancedAllocation with reservoir-sampled tie-breaking, as the real scheduler randomises among equal scores), a priority-ordered active queue, an unschedulable pool that is re-queued **when a cluster event occurs** (here: a node is added; the real scheduler routes events per-plugin with *queueing hints*), the adaptive percentage formula, and an Assume/Forget cache with asynchronous bind. `SkipAssume` exists only to reproduce the bug.

```go
// Package scheduler reproduces the shape of kube-scheduler's scheduling cycle:
//
//	priority queue -> snapshot -> Filter (stop after enough feasible nodes) -> Score -> select -> ASSUME -> async bind
//
// The ASSUME step is the important one: binding is an API call that takes time, and the next cycle must already
// see the chosen pod's resources as taken, or consecutive pods pile onto the same "free" node.
package scheduler

import (
	"errors"
	"math"
	"math/rand"
	"sort"
	"sync"
)

type Resources struct{ MilliCPU, MemMiB int64 }

type Node struct {
	Name   string
	Alloc  Resources // allocatable
	Labels map[string]string
	Taints []string
}

type Pod struct {
	Name         string
	Req          Resources
	NodeSelector map[string]string
	Tolerations  []string
	Priority     int
}

type Binder func(Pod, string) error

type Scheduler struct {
	mu         sync.Mutex
	nodes      []Node
	used       map[string]Resources // requested by bound AND assumed pods (the scheduler's cache)
	active     []Pod
	unsched    map[string]Pod
	nextStart  int
	rng        *rand.Rand
	bind       Binder
	wg         sync.WaitGroup
	Placements map[string]string
	Pct        int  // percentageOfNodesToScore; 0 = adaptive
	SkipAssume bool // DEMONSTRATES THE BUG: do not use
}

func New(b Binder, seed int64) *Scheduler {
	return &Scheduler{used: map[string]Resources{}, unsched: map[string]Pod{}, Placements: map[string]string{},
		rng: rand.New(rand.NewSource(seed)), bind: b}
}

// NumFeasibleNodesToFind is kube-scheduler's formula: on big clusters stop searching once enough nodes fit.
// With 5000 nodes only ~500 are examined per pod; the rotating start index spreads load across the fleet.
func NumFeasibleNodesToFind(pct, numNodes int) int {
	const minFeasible, minPct = 100, 5
	if numNodes < minFeasible || pct >= 100 {
		return numNodes
	}
	if pct <= 0 {
		pct = 50 - numNodes/125
		if pct < minPct {
			pct = minPct
		}
	}
	k := numNodes * pct / 100
	if k < minFeasible {
		k = minFeasible
	}
	return k
}

func (s *Scheduler) AddNode(n Node) {
	s.mu.Lock()
	s.nodes = append(s.nodes, n)
	s.moveAllToActiveLocked() // a cluster event may make unschedulable pods schedulable (real: QueueingHints per plugin)
	s.mu.Unlock()
}

func (s *Scheduler) AddPod(p Pod) {
	s.mu.Lock()
	s.active = append(s.active, p)
	sort.SliceStable(s.active, func(i, j int) bool { return s.active[i].Priority > s.active[j].Priority }) // QueueSort
	s.mu.Unlock()
}

func (s *Scheduler) moveAllToActiveLocked() {
	for _, p := range s.unsched {
		s.active = append(s.active, p)
	}
	s.unsched = map[string]Pod{}
	sort.SliceStable(s.active, func(i, j int) bool { return s.active[i].Priority > s.active[j].Priority })
}

var ErrUnschedulable = errors.New("0 nodes are available")

// ScheduleOne runs one scheduling cycle. Cycles are SERIAL (one pod at a time) by design: that is what makes the
// cache consistent without locks across plugins. Only binding is concurrent.
func (s *Scheduler) ScheduleOne() (scheduled bool, err error) {
	s.mu.Lock()
	if len(s.active) == 0 {
		s.mu.Unlock()
		return false, nil
	}
	pod := s.active[0]
	s.active = s.active[1:]

	n := len(s.nodes)
	want := NumFeasibleNodesToFind(s.Pct, n)
	type cand struct {
		node  Node
		score float64
	}
	var feasible []cand
	for i := 0; i < n && len(feasible) < want; i++ { // FILTER, stopping early
		node := s.nodes[(s.nextStart+i)%n]
		if s.fits(pod, node) {
			feasible = append(feasible, cand{node: node})
		}
	}
	if n > 0 {
		s.nextStart = (s.nextStart + 1) % n
	}
	if len(feasible) == 0 {
		s.unsched[pod.Name] = pod
		s.mu.Unlock()
		return false, ErrUnschedulable
	}
	best, ties := -1.0, 0
	var host Node
	for _, c := range feasible { // SCORE (+ reservoir sampling among ties, as the real scheduler does)
		c.score = s.score(pod, c.node)
		switch {
		case c.score > best:
			best, host, ties = c.score, c.node, 1
		case c.score == best:
			ties++
			if s.rng.Intn(ties) == 0 {
				host = c.node
			}
		}
	}
	if !s.SkipAssume {
		u := s.used[host.Name] // ASSUME: reserve in the cache before the (slow) bind call
		s.used[host.Name] = Resources{u.MilliCPU + pod.Req.MilliCPU, u.MemMiB + pod.Req.MemMiB}
	}
	s.mu.Unlock()

	s.wg.Add(1)
	go func() { // BIND runs outside the scheduling loop
		defer s.wg.Done()
		err := s.bind(pod, host.Name)
		s.mu.Lock()
		defer s.mu.Unlock()
		if err != nil { // FORGET: release the assumed resources and retry the pod later
			if !s.SkipAssume {
				u := s.used[host.Name]
				s.used[host.Name] = Resources{u.MilliCPU - pod.Req.MilliCPU, u.MemMiB - pod.Req.MemMiB}
			}
			s.unsched[pod.Name] = pod
			return
		}
		if s.SkipAssume { // only count usage once the bind is confirmed (informer-style cache)
			u := s.used[host.Name]
			s.used[host.Name] = Resources{u.MilliCPU + pod.Req.MilliCPU, u.MemMiB + pod.Req.MemMiB}
		}
		s.Placements[pod.Name] = host.Name
	}()
	return true, nil
}

// Drain runs cycles until the active queue is empty and all binds finished.
func (s *Scheduler) Drain() {
	for {
		ok, err := s.ScheduleOne()
		if !ok && err == nil {
			break
		}
	}
	s.wg.Wait()
}

func (s *Scheduler) Used(node string) Resources {
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.used[node]
}
func (s *Scheduler) Unschedulable() int { s.mu.Lock(); defer s.mu.Unlock(); return len(s.unsched) }
func (s *Scheduler) Placed(pod string) (string, bool) {
	s.mu.Lock()
	defer s.mu.Unlock()
	n, ok := s.Placements[pod]
	return n, ok
}

// fits is the Filter stage: NodeResourcesFit + NodeSelector + TaintToleration.
func (s *Scheduler) fits(p Pod, n Node) bool {
	u := s.used[n.Name]
	if n.Alloc.MilliCPU-u.MilliCPU < p.Req.MilliCPU || n.Alloc.MemMiB-u.MemMiB < p.Req.MemMiB {
		return false
	}
	for k, v := range p.NodeSelector {
		if n.Labels[k] != v {
			return false
		}
	}
	for _, t := range n.Taints {
		tolerated := false
		for _, tol := range p.Tolerations {
			tolerated = tolerated || tol == t
		}
		if !tolerated {
			return false
		}
	}
	return true
}

// score = LeastAllocated + BalancedAllocation (equal weights), each 0..100.
func (s *Scheduler) score(p Pod, n Node) float64 {
	u := s.used[n.Name]
	cpu := float64(u.MilliCPU+p.Req.MilliCPU) / float64(n.Alloc.MilliCPU)
	mem := float64(u.MemMiB+p.Req.MemMiB) / float64(n.Alloc.MemMiB)
	least := ((1-cpu)*100 + (1-mem)*100) / 2
	balanced := 100 - math.Abs(cpu-mem)*100
	return least + balanced
}
```

**Captured results** (3 runs, `-race`, identical):

```
 NumFeasibleNodesToFind: 50->50  100->100  1000->420  5000->500  6000->300   (pct=100 -> all nodes)
 100 pods over 20 nodes (4000m/8192Mi each, 500m/512Mi pods): 5..5 pods per node, no overcommit
 two 600m pods, one 1000m node, 20 ms bind:
     with assume    : 1 pod bound (correct; the second is parked unschedulable)
     without assume : 2 pods bound onto 1000m  (overcommit)
 big pod unschedulable -> node "large" added -> pod re-queued and placed on "large"
 priority 100 beats priority 0 for the last 800m slot; tainted GPU node rejected for pods without a toleration
```

### Walkthrough: contention and error paths

```
 Happy:      activeQ -> filter -> score -> assume -> bind OK -> informer sees spec.nodeName -> assumed entry confirmed
 Contention: two pods, one slot -> higher priority wins; loser -> unschedulablePods (event "Pod/Unschedulable")
             -> if PostFilter finds a victim set, PREEMPTION: delete lower-priority pods, set status.nominatedNodeName,
                loser retries once victims terminate. Nominated resources are reserved in later cycles so they are not stolen.
 Error:      bind returns error (node deleted, conflict) -> Unreserve plugins run -> assumed pod FORGOTTEN
             -> pod goes to backoffQ (exponential, 1s -> 10s default) -> retried
             If the bind call hangs: assumed pods expire from the cache after a timeout (so resources don't leak forever).
```

#### Subtle traps

| Trap | Detail |
|---|---|
| **Requests, not usage** | The scheduler packs by *requests*. A node at 5% CPU can be "full" if requests sum to allocatable. Fix by right-sizing requests, not by tuning the scheduler. |
| Missing requests | A pod with no requests counts as ~0 and gets stuffed onto already-hot nodes (BestEffort). Enforce with LimitRange/admission policy. |
| Topology spread vs anti-affinity | Hard `requiredDuringScheduling` anti-affinity is O(pods) per node check and slows large clusters; prefer `topologySpreadConstraints` with `maxSkew`. |
| Preemption surprise | A high-priority pod can evict others; PodDisruptionBudgets are *best-effort* respected in preemption, not guaranteed. |
| Pending forever | Diagnose with `kubectl describe pod`: the scheduler's event lists per-plugin failure counts (`0/50 nodes are available: 30 Insufficient cpu, 20 node(s) had untolerated taint`). |

---

## 8. The node: kubelet, CRI, cgroups, probes, termination

*(This chapter and the next two are source-level explanations. No node-level commands were run while writing; the commands shown are for you to run.)*

### Analogy: a site foreman

The foreman (kubelet) gets the list of jobs assigned to this site (pods with `nodeName == me`). He does not build anything himself: he asks subcontractors (the container runtime through **CRI**, storage through **CSI**, networking through **CNI**). He walks the site periodically, compares what exists to the plan, fixes the difference, and files a report (pod status) with head office.

### Structure

```
                  +-------------------------- kubelet --------------------------+
 apiserver <----> | pod informer (only my node) -> podWorkers (one goroutine/pod)  |
  (watch my pods) |      |                                                         |
                  |   syncPod: sandbox -> volumes -> init containers -> containers |
                  |      |                                                         |
                  |   PLEG (pod lifecycle event generator): relist runtime state   |
                  |   status manager: batches /status PATCHes                      |
                  |   eviction manager, probe workers, device/DRA managers         |
                  +----------+----------------------+--------------------+--------+
                             | CRI gRPC             | CSI (node plugin)  | CNI (via runtime)
                      containerd / CRI-O        volume mounts         pod network setup
                             |
                          runc/crun -> cgroup v2 + namespaces  (see docker-deep.md)
```

### Pod creation on the node, step by step

1. `RunPodSandbox`: runtime creates the pause/infra container, **network namespace**, calls CNI `ADD` (IP assigned).
2. Volumes are attached/mounted (CSI `NodeStageVolume`/`NodePublishVolume`).
3. Init containers run to completion in order; then app containers start (`CreateContainer`, `StartContainer`).
4. Probes begin; once `Ready`, status is patched; the EndpointSlice controller adds the pod IP.

Native **sidecar containers** (init containers with `restartPolicy: Always`) start before and stop after app containers; they reached GA around 1.33 **(verify)**, which fixes the long-standing "Job never completes because the proxy sidecar never exits" and "app starts before the mesh proxy" problems.

### PLEG and the "PLEG is not healthy" failure

PLEG periodically **relists** every container from the runtime and diffs against its last view to generate events. If a relist takes longer than ~3 minutes the node goes `NotReady`. Causes are almost never the kubelet: a hung runtime, a stuck `runc`, thousands of containers on one node, or disk I/O stalls. (Newer releases add an *evented* PLEG driven by CRI events to avoid polling; its maturity depends on your minor **(verify)**.)

### Resources -> cgroups (cgroup v2)

```
 resources.requests.cpu = 500m  -->  cpu.weight   (relative share when CPU is contended; NO hard guarantee in cgroup terms)
 resources.limits.cpu   = 1     -->  cpu.max "100000 100000"  (quota/period; exceeding => THROTTLING, not killing)
 resources.limits.memory= 512Mi -->  memory.max   (exceeding => OOM kill of the cgroup)
 resources.requests.memory      -->  memory.min/low (protection; applied only where the kernel features/gates are on)

 QoS class:   Guaranteed (requests==limits for all containers)  < Burstable  < BestEffort (no requests/limits)
 Node-pressure eviction order: BestEffort / Burstable-exceeding-requests first; Guaranteed last.
 OOM score adj:   Guaranteed -997,  Burstable scaled by request/capacity,  BestEffort 1000
```

**The single most common production misunderstanding**: a **CPU limit throttles in 100 ms periods**. A multithreaded Go service with `limit: 1` and `GOMAXPROCS` = node cores can burn its whole quota in the first 20 ms of every period and then be frozen for 80 ms. That surfaces as tail latency with *low average CPU*. Mitigations: set `GOMAXPROCS` to the limit (Go 1.25+ does this automatically from the cgroup CPU limit; older versions need `automaxprocs` **(verify the Go version that introduced the default)**), or drop the CPU limit and keep the request (a common, debated choice).

### Probes: three different questions

| Probe | Question | Failure action | Common misuse |
|---|---|---|---|
| `startupProbe` | Has the app finished booting? | Restart container | Missing it, then using a huge `initialDelaySeconds` on liveness. |
| `readinessProbe` | Should traffic reach me *now*? | Remove from EndpointSlice (no restart) | Making it depend on downstream services: one DB blip removes *every* pod at once. |
| `livenessProbe` | Is the process wedged beyond self-repair? | Restart container | Checking dependencies; restarts amplify the outage. Liveness should test only the process itself. |

### Graceful termination: the race everyone hits

```
 DELETE pod
    |-- apiserver sets deletionTimestamp (+ grace period, default 30s)
    |
    +--> (A) endpoint controller removes pod from EndpointSlices -> kube-proxy/mesh update   [takes ~100s of ms to seconds]
    +--> (B) kubelet: run preStop hook -> send SIGTERM -> wait up to terminationGracePeriodSeconds -> SIGKILL
         A and B run IN PARALLEL. If SIGTERM makes the app stop accepting connections before A has propagated,
         clients still routed to the pod get connection refused.
```

Standard fix: a short `preStop` sleep (e.g. 5-10 s) or readiness-flip-then-drain in the app, **and** `terminationGracePeriodSeconds` >= preStop + drain time. The PID-1 signal handling and zombie issues from the container layer apply unchanged (see `docker-deep.md`).

---

## 9. Services, EndpointSlices, kube-proxy, DNS

### Analogy: a company switchboard

Callers dial one extension (Service ClusterIP). The switchboard knows which desks are currently staffed (EndpointSlices) and forwards the call to one of them. The switchboard has no idea whether the person is busy, only whether they are listed.

### Structure

```
 client pod --dial--> ClusterIP:port (virtual, no interface owns it)
                          |
        kube-proxy (per node) programs the kernel from Service + EndpointSlice watches:
          iptables : chain KUBE-SERVICES -> KUBE-SVC-xxx -> random-probability rules -> KUBE-SEP-yyy -> DNAT
          ipvs     : IPVS virtual server + real servers (hash tables, better at 10k+ services)
          nftables : same model with nft sets/maps (GA around 1.33 **(verify)**; the forward-looking default)
                          |
                    DNAT to a pod IP:port ; conntrack remembers the mapping for the connection's life
```

- **EndpointSlices** shard a Service's endpoints (up to ~100 per slice by default) so one change does not resend a 5000-address object to every node. The legacy `Endpoints` object is deprecated in recent releases **(verify)**.
- **Load balancing is per connection**, not per request: one long-lived HTTP/2 or gRPC connection pins to one pod. Use client-side balancing, a headless Service, or a mesh/L7 proxy for gRPC.
- **conntrack** is a fixed-size kernel table. Exhaustion (`nf_conntrack: table full, dropping packet`) shows as random timeouts, especially for UDP/DNS.

### DNS and the `ndots:5` tax

`/etc/resolv.conf` in a pod contains `search <ns>.svc.cluster.local svc.cluster.local cluster.local ...` and `options ndots:5`. A name with fewer than 5 dots is tried **with each search domain first**: resolving `api.example.com` (2 dots) issues up to ~4 failing queries (plus A and AAAA each) before the real one. At scale this overloads CoreDNS and conntrack. Mitigations: use FQDNs with a trailing dot, lower `ndots` via `dnsConfig`, run NodeLocal DNSCache.

### Walkthrough: Service traffic and a pod disappearing

```
 Happy:   client -> ClusterIP -> DNAT -> pod. Return traffic is un-DNATed by conntrack.
 Block:   all endpoints NotReady -> EndpointSlice has no ready addresses -> iptables REJECT rule / nft drop -> "connection refused"
 Error:   pod killed without graceful drain -> still in kube-proxy rules for ~secs -> some connections reset (see §8).
          Existing conntrack entries to a dead pod persist until timeout/cleanup (UDP is the classic stale-flow victim).
```

---

## 10. Rollouts, disruption budgets, autoscaling

### Deployment rollout math

A Deployment owns ReplicaSets, one per pod-template hash. A rolling update moves replicas between old and new RS within two bounds:

```
 maxSurge       = extra pods allowed above desired      (default 25%, rounded UP)
 maxUnavailable = pods allowed below desired            (default 25%, rounded DOWN)

 replicas=10, 25%/25%:  surge=3 (ceil 2.5), unavailable=2 (floor 2.5)
   total pods <= 13 ,  available pods >= 8
   step: scale new RS up by surge, wait Ready, scale old RS down, repeat
 If maxSurge=0 and maxUnavailable=0 the rollout can never make progress (rejected by validation).
```

A rollout that **stalls** is almost always readiness failing on new pods; `progressDeadlineSeconds` (default 600) only *marks* the Deployment `Progressing=False`, it does **not** roll back automatically.

### PodDisruptionBudget and node drain

`kubectl drain` evicts pods through the **Eviction API**, which refuses (HTTP 429) if it would drop a PDB below `minAvailable`/above `maxUnavailable`. Two classic deadlocks:

- `minAvailable: 100%` or `maxUnavailable: 0` on a single-replica workload makes the node *undrainable*; cluster upgrades hang.
- A PDB selecting pods that are **never Ready** counts them as unavailable already, blocking all voluntary evictions.

PDBs govern **voluntary** disruption only. Node failure, OOM, and preemption can still take pods below the budget.

### HorizontalPodAutoscaler algorithm

```
 desiredReplicas = ceil( currentReplicas * currentMetric / targetMetric )
 skipped if |currentMetric/targetMetric - 1| < tolerance (default 0.1)
 CPU utilisation is measured against REQUESTS: a pod with request=100m using 100m is "100%"
 scale-down uses a stabilization window (default 300 s: the max recommendation over the window)
 pods not Ready / missing metrics are treated conservatively (assumed 0% on scale-up, 100% on scale-down)
```

Trap: HPA on CPU with no/incorrect `requests` is meaningless; HPA and VPA both driving CPU on the same workload oscillate; scaling to a custom metric needs a metrics adapter, and its latency (scrape interval + adapter + sync period of 15 s) bounds how fast you can react.

In-place pod resize (changing requests/limits without restarting the container) progressed through beta toward GA in recent releases **(verify the exact stage on your cluster)**, which changes VPA's "restart to resize" trade-off.

---

## 11. Production troubleshooting and tuning playbook

Commands assume `kubectl` access; metric names are the standard control-plane ones. Nothing here was executed against a live cluster while writing this guide.

### 11.1 Triage map: where is the pipeline stalled?

```
 symptom                               first suspect                       first command
 -----------------------------------   ---------------------------------   --------------------------------------------------
 Pod Pending, no events                scheduler down / not leading        kubectl -n kube-system get lease kube-scheduler -o yaml
 Pod Pending, FailedScheduling         requests/taints/affinity            kubectl describe pod P   (read the per-plugin counts)
 Pod ContainerCreating for minutes     CNI / CSI / image pull              kubectl describe pod P ; kubectl get events -A --sort-by=.lastTimestamp
 Pod CrashLoopBackOff                  app exit / OOM / bad probe          kubectl logs P --previous ; kubectl describe pod P (Last State, Exit Code, Reason)
 Node NotReady                         kubelet/PLEG/runtime/network        kubectl describe node N ; journalctl -u kubelet (on node)
 Deployment stuck                      new pods not Ready                  kubectl rollout status deploy/D ; kubectl describe rs
 Namespace/PVC stuck Terminating       finalizer owner gone                kubectl get ns X -o json | jq .spec.finalizers,.metadata.finalizers
 `kubectl` slow / 429 / timeouts       APF queueing, etcd latency          see 11.3
 Controller "does nothing"             not leader / queue backed up        see 11.2
```

### 11.2 Controllers: not reconciling, or reconciling too much

```
# Is it the leader?  holder + renewTime + transitions
kubectl -n kube-system get lease -o custom-columns=NAME:.metadata.name,HOLDER:.spec.holderIdentity,RENEW:.spec.renewTime,TRANS:.spec.leaseTransitions
```

- **`leaseTransitions` climbing** (several per hour): leadership flapping. Causes: API server/etcd latency exceeding `RenewDeadline`, CPU throttling of the controller pod (the same CPU-limit trap as §8), GC pauses. Fix the latency first; raise `--leader-elect-renew-deadline`/`lease-duration` as a stopgap.
- **Workqueue metrics** (exposed by every client-go controller):
  - `workqueue_depth` rising: workers are slower than events. Raise worker count only if reconciles are I/O bound.
  - `workqueue_queue_duration_seconds` high: time-in-queue; a sign of too few workers or one slow key (per-key exclusion means one slow object does not block others, but N slow objects can occupy all workers).
  - `workqueue_retries_total` rising with flat adds: a hot error loop. Look at the controller log for the repeating error.
  - `workqueue_unfinished_work_seconds` / `longest_running_processor_seconds`: a stuck reconcile (missing context timeout on an external call).
- **Over-creation** (more children than desired): suspect missing expectations / a reconcile that reads the live API inconsistently or a cache that has not synced. Verify with `kubectl get --raw /metrics | grep ...` on the controller; confirm `HasSynced` is awaited before workers start.
- **Hot update loops** (one object's `resourceVersion` changes many times per second): `kubectl get <obj> -w --output-watch-events` and `-o jsonpath='{.metadata.managedFields[*].manager}'` identify which managers keep writing. Typical cause: two controllers disagree on a field and fight; or status containing a timestamp.

### 11.3 API server and etcd

| Signal | Meaning | Action |
|---|---|---|
| `apiserver_request_duration_seconds` p99 by verb/resource | Which calls are slow | Large unpaginated LISTs (`kubectl get pods -A`, controllers listing without `resourceVersion=0`) are the usual cause. Paginate; use informers. |
| `apiserver_flowcontrol_rejected_requests_total`, `..._current_inqueue_requests` | APF is shedding/queuing | Identify the noisy flow (`kubectl get --raw /debug/api_priority_and_fairness/dump_requests`); give it its own FlowSchema/priority level or fix the client. |
| `apiserver_storage_objects` by resource | Object counts | Events, Jobs, Secrets with runaway counts. Add TTL (`ttlSecondsAfterFinished`), clean up. |
| `etcd_disk_wal_fsync_duration_seconds` p99 > ~10 ms | Slow disk | etcd needs low-latency fsync; use dedicated SSD/NVMe. The most common root cause of slow clusters. |
| `etcd_mvcc_db_total_size_in_bytes` vs quota; alarm `NOSPACE` | DB hit `--quota-backend-bytes` (default 2 GiB; commonly raised, 8 GiB suggested max) | `etcdctl alarm list`; compact + defrag; then `etcdctl alarm disarm`. Find the object type that grew. |
| `etcd_server_leader_changes_seen_total` | Raft leader churn | Network latency/partitions, disk stalls, CPU starvation. |
| `etcd_network_peer_round_trip_time_seconds` | Member RTT | Keep members in one low-latency region/zone set. |

Commands (run on a control-plane host with certs configured):

```
etcdctl endpoint status -w table                 # DB size, leader, raft index per member
etcdctl alarm list
rev=$(etcdctl endpoint status -w json | jq '.[0].Status.header.revision')
etcdctl compact $rev                             # drop history (API server also auto-compacts, typically every 5 min)
etcdctl defrag --endpoints=<one member at a time>   # reclaims space; blocks that member while running
```

Defrag one member at a time, non-leader first; it blocks reads/writes on that member.

**410 Gone storms.** Many clients re-listing at once after compaction or an API server restart puts heavy load on the API server and etcd. Mitigations: ensure clients use `resourceVersion=0` or the newer streaming list-watch where available **(verify stage)**, jitter client restarts, enable watch bookmarks, and avoid restarting all control-plane replicas simultaneously.

### 11.4 Scheduler

```
kubectl get pods -A --field-selector=status.phase=Pending
kubectl get events -A --field-selector reason=FailedScheduling --sort-by=.lastTimestamp
kubectl get --raw /metrics | grep -E 'scheduler_(pending_pods|pod_scheduling_duration|schedule_attempts_total|preemption)'
```

- `scheduler_pending_pods{queue="unschedulable"}` large and stable: genuine capacity or constraint problem. `queue="backoff"` large: transient failures (bind errors).
- `scheduler_schedule_attempts_total{result="error"}`: internal/plugin errors, check scheduler logs.
- Latency high on big clusters: check hard pod anti-affinity, large `percentageOfNodesToScore`, expensive custom plugins/extenders (an HTTP extender adds a network round trip per pod per extension point).
- Cluster Autoscaler/Karpenter **react to Pending pods**; if pods are Pending because of an unsatisfiable constraint (not capacity), they will scale up nodes that never help.

### 11.5 Nodes and pods

| Symptom | Diagnostic | Fix |
|---|---|---|
| OOMKilled (exit 137, reason OOMKilled) | `kubectl describe pod`; node `dmesg -T \| grep -i 'killed process'`; `container_memory_working_set_bytes` vs limit | Raise limit or fix leak. For Go: set `GOMEMLIMIT` ~90% of the limit so the GC works before the kernel kills you. Note the *working set* (incl. page cache the kernel may not reclaim fast enough) is what is compared. |
| Latency spikes, low avg CPU | `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total` | Raise/remove the CPU limit; align `GOMAXPROCS` with the limit. |
| Evicted pods | `kubectl get pod -o yaml` -> `status.reason: Evicted`, message names the pressure signal | Node pressure (`memory.available`, `nodefs.available`, `pid.available`). Set realistic requests; reserve with `--kube-reserved/--system-reserved`; tune eviction thresholds. |
| `ImagePullBackOff` | `kubectl describe pod` events | Registry auth (`imagePullSecrets`), rate limits, wrong tag; use a pull-through cache. |
| `PLEG is not healthy` | kubelet log; `crictl ps` latency; `crictl info` | Runtime hung / too many containers / disk I/O. Restart runtime only after capturing goroutine dump. |
| Pods fail on `FailedCreatePodSandBox` | kubelet + CNI logs | IP exhaustion, CNI crash, MTU mismatch. |
| Exit 0 but restarts | Liveness failing / app exits normally under a `Deployment` | Use `Job` for run-to-completion; fix liveness. |

On-node tools: `crictl ps -a`, `crictl logs`, `crictl inspect`, `journalctl -u kubelet -u containerd`, and for the kernel side the cgroup files discussed in `docker-deep.md` (`cpu.stat`, `memory.events`, `memory.pressure`).

### 11.6 Networking

```
kubectl get endpointslices -l kubernetes.io/service-name=SVC -o wide     # are there READY addresses?
kubectl run -it --rm dbg --image=<debug-image> --restart=Never -- sh      # inside: nslookup, curl, ss
conntrack -S ; sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max      # on node
iptables-save | grep SVC-NAME   (or: nft list ruleset)                                        # on node
```

- Service reachable by IP but not by name: CoreDNS (`kubectl -n kube-system logs deploy/coredns`, its `coredns_dns_request_duration_seconds`), `ndots`, NetworkPolicy blocking DNS egress.
- Intermittent 1-5 s DNS delays: conntrack race on UDP, `ndots` amplification; NodeLocal DNSCache is the standard fix.
- `Service` with no endpoints: selector mismatch (labels), pods not Ready, or `targetPort` wrong.
- Connection resets during deploys: the graceful-termination race in §8.

### 11.7 Tuning checklist

1. Every container has **requests**; memory request == limit for critical workloads; CPU limit a conscious choice.
2. Readiness probe checks *local* capacity to serve; liveness checks *only* the process; startupProbe for slow boots.
3. `preStop` sleep + `terminationGracePeriodSeconds` sized to drain time; handle SIGTERM (PID 1!).
4. PDBs: `maxUnavailable: 1` (not 0) for replicated workloads; never on single replicas you need to drain.
5. Spread with `topologySpreadConstraints` across zones/nodes; avoid hard anti-affinity at scale.
6. Controllers you write: informers (not polling), deep-copy before mutate, retry on conflict with re-GET, expectations or CAS-protected idempotent creates, deterministic child names (so a duplicate create returns `AlreadyExists` instead of a duplicate), leader election with release-on-exit, a context timeout on every external call, and `workqueue` metrics exported.
7. Keep Secrets/ConfigMaps small; avoid per-second `Update` of any object; avoid timestamps in status.

---

## 12. Version evolution

Release-specific states below reflect my best knowledge at the time of writing and are **not verified against release notes in this session**. Treat each row as "check on your minor".

| Area | Older behaviour | Modern behaviour | Confidence |
|---|---|---|---|
| Apply | Client-side `kubectl apply` annotation 3-way merge | Server-side apply, field ownership (GA 1.22) | high |
| Validation | Validating webhooks only | CEL `ValidatingAdmissionPolicy` (GA ~1.30); mutating policies later | medium **(verify)** |
| Sidecars | Ordering hacks, `postStart` tricks | Init containers with `restartPolicy: Always` (GA ~1.33) | medium **(verify)** |
| Large LIST cost | Full LIST served from etcd or cache with full serialization in memory | Streaming/"watch-list" initial state (beta then GA around 1.32-1.34) | low **(verify)** |
| Scheduler requeue | Move-all-on-any-event | **QueueingHints** per plugin (on by default ~1.32) | medium **(verify)** |
| kube-proxy | iptables default; IPVS for scale | nftables mode GA ~1.33; IPVS mode deprecated trajectory | medium **(verify)** |
| Endpoints | `Endpoints` objects | `EndpointSlice` only; `Endpoints` deprecated | medium **(verify)** |
| cgroups | cgroup v1 | cgroup v2 default on modern distros; v1 in maintenance mode | medium **(verify)** |
| Pod resize | Restart to change resources | In-place resize (beta, GA targeted in recent releases) | low **(verify)** |
| Leader election | Per-component lease, any version may lead | Coordinated leader election (lowest compatible version) | low **(verify)** |
| Devices | Device plugins only | Dynamic Resource Allocation for GPUs/accelerators (stable in recent releases) | low **(verify)** |
| User namespaces | Pod UID 0 == host UID 0 | `hostUsers: false` pods map to unprivileged host UIDs (beta, on by default in later releases) | low **(verify)** |
| Go runtime | Manual `automaxprocs` | Cgroup-aware `GOMAXPROCS` defaults in newer Go (1.25+) | medium **(verify)** |
| Go language | Loop variable captured by closures (shared) | Go 1.22 per-iteration variables; `for range N`; generic workqueue APIs | high |

**Version-skew rules that do not change:** kubelet may be older than the API server (by a few minors), never newer; controller-manager/scheduler must not be newer than the API server; upgrade control plane first, nodes after; etcd upgrades are one minor at a time.

---

## 13. Putting the lab together

The runnable module (`k8sdeep/`, shipped as `k8sdeep-examples.tar.gz`):

| Package | Teaches | Key test |
|---|---|---|
| `mvcc` | revisions, CAS, list-then-watch, compaction, slow watchers | `TestListThenWatchHasNoGap`, `TestCompactionForcesRelist`, `TestSlowWatcherIsCancelledNotBlocking` |
| `api` | optimistic concurrency, `/status`, finalizers, 410 | `TestOptimisticConcurrency`, `TestFinalizersBlockDeletion`, `TestListThenWatchAndGone` |
| `informer` | reflector, cache, indexes, relist after 410 | `TestListWatchIndexAndRelistAfter410` |
| `workqueue` | dedup, per-key exclusion, backoff | `TestDedupAndRequeueWhileProcessing`, `TestPerKeyExclusion`, `TestExponentialBackoff` |
| `rsctl` | stale-cache over-creation vs expectations | `TestNaiveControllerOverCreatesWhenCacheLags` (6 pods) vs `TestExpectationsPreventOverCreation` (3) |
| `leaderelection` | lease CAS, failover, fencing, release | `TestSingleLeaderAndFailoverAfterCrash`, `TestGracefulReleaseIsFast` |
| `scheduler` | filter/score, percentage formula, assume/forget, requeue | `TestAssumeStopsRacingTheBind`, `TestNumFeasibleNodesToFind` |

```
cd k8sdeep
go vet ./...
CGO_ENABLED=1 go test -race -count=1 -v ./...     # -race needs cgo
```

**Exercises that teach the most**

1. In `rsctl`, set `UseExp=false`, then make the apply gate release *between* two reconciles and watch the count change. Predict it first.
2. In `leaderelection`, add a "paused leader" test (sleep the leader past `LeaseDuration` while it holds a stale token) and show a fenced resource rejecting the old token.
3. In `scheduler`, add a `NodeAffinity` score plugin and a `maxSkew` topology-spread filter; confirm 100-pod spreading holds across 3 zones.
4. In `mvcc`, shrink the watch buffer and show that bursts cancel a watcher while writers' latency stays flat.

---

## References

Only primary sources are listed. I could not fetch these URLs from the writing environment, so confirm they resolve and match your release.

1. **Kubernetes documentation: "Kubernetes API Concepts"** (kubernetes.io/docs/reference/using-api/api-concepts/). The authoritative text on `resourceVersion` semantics, list/watch, bookmarks, 410 Gone, pagination, server-side apply and streaming lists.
2. **etcd documentation: "KV API guarantees"** (etcd.io/docs/ → Learning → API guarantees). Defines revisions, linearizability and watch ordering that the API server's behaviour rests on.
3. **Kubernetes documentation: "Scheduling Framework"** (kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/). The extension points, queues and the scheduling/binding cycle used in Chapter 7.
4. **client-go source: `k8s.io/client-go/tools/cache`, `util/workqueue`, `tools/leaderelection`** (github.com/kubernetes/client-go). The reference implementations of the Reflector/informer, the queue invariants and the lease algorithm that the `k8sdeep` packages model.
5. **Kubernetes community: "Writing Controllers"** (github.com/kubernetes/community, contributors/devel/sig-api-machinery/controllers.md). The canonical rules for level-triggered, idempotent controllers, expectations and queue use.
