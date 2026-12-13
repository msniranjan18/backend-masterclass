# Profiling

## Contents

1. [What a profile is: the five minutes of theory that save hours](#1-what-a-profile-is)
2. [Part A: Enable profiling in service code](#part-a-enable-profiling-in-service-code)
3. [Part B: Enable it in Kubernetes and big clusters](#part-b-enable-it-in-kubernetes-and-big-clusters)
4. [Part C: Extract profiles](#part-c-extract-profiles)
5. [Part D: Use the profiles](#part-d-use-the-profiles)
6. [Part E: Playbooks, checklists, troubleshooting the profiler itself](#part-e-playbooks-checklists-troubleshooting)
7. [Appendix: the demo service](#appendix-the-demo-service-profdemo)
8. [References](#references)

---

## 1. What a profile is

### Analogy: a doctor's checkup versus a security camera

A **profile** is not a recording of everything the program did (that is a *trace*). It is a **statistical sample**: like a nurse walking the ward every 10 ms and noting what each bed is doing. After 30 seconds of walking, "40% of the beds were doing X" is reliable, even though you never watched anyone continuously. Profiling is cheap *because* it samples; it is wrong for rare, short events (use a trace) and for questions about single requests (use tracing/logs).

Profiling in Go is the process of analyzing a program's runtime behavior—such as CPU usage, memory allocation, and goroutine blocking—to identify performance bottlenecks. While benchmarking tells you _how fast_ your code runs, profiling tells you _where_ your code is spending its time and _why_ it is consuming resources.

Go has profiling built directly into its runtime via the `runtime/pprof` package (for standalone tools) and `net/http/pprof` (for web servers).


### The profile types

All are exposed by `runtime/pprof`, and over HTTP by `net/http/pprof`. All except CPU and trace are **snapshots of runtime counters**.

| Profile | Question it answers | How it is collected | Default on? | Typical overhead | Read it as |
|---|---|---|---|---|---|
| **cpu** | Where does CPU time go? | OS timer signal (100 Hz default) interrupts running threads; the stack is recorded | Only while being captured (`?seconds=N`) | ~1-5% while on | Samples = time on CPU |
| **heap** | What memory is *live* (and what has been allocated)? | Allocation sampling (one sample per ~512 KiB allocated, `runtime.MemProfileRate`) | Yes | Low | `inuse_*` = live now; `alloc_*` = total since start |
| **allocs** | Same data as heap, default view = cumulative allocations | same | Yes | Low | Find GC pressure sources |
| **goroutine** | What are all goroutines doing right now? | Stack of every goroutine | Yes | Brief pause; grows with goroutine count | Count per stack; leaks show as a growing stack |
| **mutex** | Which locks are contended (and who holds them)? | Sampled at `Unlock` | **No**: `runtime.SetMutexProfileFraction(n)` | Low at n=5-100 | Delay = time waiters were stalled |
| **block** | Where do goroutines wait (locks, channels, select, cond)? | Sampled when a goroutine blocks | **No**: `runtime.SetBlockProfileRate(ns)` | Can be high if rate=1 | Delay = time spent blocked |
| **threadcreate** | Why did the runtime create OS threads? | Thread creations | Yes | Negligible | Rarely needed |
| **trace** | What happened, *in order*, on every P/M/G? (scheduler, GC, syscalls, blocking) | Event stream | Only while captured | A few % (since Go 1.21), but **large output** | Timeline, not an aggregate |

**File format.** CPU/heap/etc. profiles are gzipped Protocol Buffers (`.pb.gz`, the `pprof` format); the same file works in `go tool pprof`, Pyroscope, Parca, Grafana, Datadog, etc.

### Five facts that prevent most misreadings (each is demonstrated later)

1. **CPU profiles need load.** An idle process yields an empty profile. Profile *during* the problem.
2. **Heap numbers lag by one GC.** `inuse_space` reflects the heap as of the last *completed* GC cycle. (In our run the profile said 219 MB while `HeapInuse` was 381 MB.) `?gc=1` forces a GC first.
3. **Heap profiles are sampled, `alloc` is cumulative.** To find *growth*, take two snapshots (or `?seconds=N` for a delta), not one.
4. **mutex and block profiles are off until you turn them on.** An empty `/debug/pprof/mutex` means "not enabled", not "no contention".
5. **`flat` vs `cum`.** `flat` = time in the function itself; `cum` = including callees. The bug is often high in `cum` and invisible in `flat`.

### What a Go profile is NOT

It does not tell you *why a request was slow* (that is distributed tracing), nor off-CPU time for the CPU profile (waiting on I/O, locks, channels is invisible in `cpu`; use `block`/`mutex`/`trace`), nor memory the Go heap does not own (cgo allocations, mmap'd files, goroutine stacks are partially visible only).


### Simple Example

Let's write a program that simulates a CPU-heavy cryptographic operation (generating a password hash) and a memory-heavy operation (building an unnecessary slice in memory).

We will embed a local CPU and Memory profiler directly inside the `main` function.


{% code lineNumbers="true" %}
```go
package main

import (
	"crypto/sha256"
	"fmt"
	"os"
	"runtime"
	"runtime/pprof"
)

// HeavyCPU simulates a CPU-bound operation
func HeavyCPU() {
	for i := 0; i < 100000; i++ {
		data := []byte(fmt.Sprintf("data-string-%d", i))
		_ = sha256.Sum256(data)
	}
}

// HeavyMemory simulates a memory-bound operation by allocating to the heap
func HeavyMemory() [][]byte {
	var leak [][]byte
	for i := 0; i < 50000; i++ {
		// Allocating 1KB slices repeatedly
		token := make([]byte, 1024)
		leak = append(leak, token)
	}
	return leak
}

func main() {
	// --- 1. SET UP CPU PROFILING ---
	cpuFile, err := os.Create("cpu.prof")
	if err != nil {
		fmt.Println("Could not create CPU profile:", err)
		return
	}
	defer cpuFile.Close()

	if err := pprof.StartCPUProfile(cpuFile); err != nil {
		fmt.Println("Could not start CPU profile:", err)
		return
	}
	defer pprof.StopCPUProfile() // Crucial to flush data to disk

	// Run our workload
	fmt.Println("Running heavy workloads...")
	HeavyCPU()
	_ = HeavyMemory()
	fmt.Println("Workloads complete!")

	// --- 2. SET UP MEMORY PROFILING ---
	memFile, err := os.Create("mem.prof")
	if err != nil {
		fmt.Println("Could not create memory profile:", err)
		return
	}
	defer memFile.Close()

	// Ensure memory stats are up to date
	runtime.GC() 
	if err := pprof.WriteHeapProfile(memFile); err != nil {
		fmt.Println("Could not write memory profile:", err)
		return
	}
}
```
{% endcode %}

**How to Analyze CPU in the Terminal**

Run the following command to open the interactive CPU profile terminal:

Bash

```
go tool pprof cpu.prof
```

You will enter an interactive prompt (`(pprof)`). Type `top` and press Enter.

Plaintext

```
(pprof) top
Showing nodes accounting for 190ms, 95.00% of 200ms total
      flat  flat%   sum%        cum   cum%
     110ms 55.00% 55.00%      110ms 55.00%  crypto/sha256.block
      40ms 20.00% 75.00%       40ms 20.00%  runtime.kevent
      20ms 10.00% 85.00%       30ms 15.00%  fmt.Fprintf
      20ms 10.00% 95.00%      160ms 80.00%  main.HeavyCPU
```

**How to read this terminal output:**

* `flat`: The time spent explicitly inside _this_ function.
* `cum` (Cumulative): The time spent in this function _plus_ any sub-functions it called down the stack.
* The Takeaway: `main.HeavyCPU` has a cumulative time of 80%, meaning it is responsible for the overwhelming majority of the application's CPU load, specifically driven by `crypto/sha256.block`.

You can dive deeper by typing `list HeavyCPU`, which will show you the exact line of code causing the bottleneck!

---

# Part A. Enable profiling in service code

## A1. The one-liner, and why not to ship it

```go
import _ "net/http/pprof"   // side effect: registers /debug/pprof/* on http.DefaultServeMux
```

This works if you then serve `http.DefaultServeMux` on some port. **The trap:** if your *public* server also uses `DefaultServeMux` (`http.ListenAndServe(":8080", nil)` or a library that does), **the profiling endpoints are now public**, leaking stack traces, binary paths, and giving anyone a way to burn CPU (`?seconds=3600`). This has caused real incidents. Never use the side-effect import in production code that serves the public.

## A2. The right way: a separate admin listener with an explicit mux

Rules: (1) a **second port**, never the public one; (2) **explicit** handlers, no `DefaultServeMux`; (3) bound to an address you control (loopback or pod IP, see Part B); (4) timeouts that don't kill long profiles.

This is the exact structure used in the demo (full file in the appendix):

```go
admin := http.NewServeMux()
admin.HandleFunc("/debug/pprof/", pprof.Index)          // index + named profiles: heap, goroutine, allocs, block, mutex, threadcreate
admin.HandleFunc("/debug/pprof/profile", pprof.Profile) // CPU, takes ?seconds=N (default 30)
admin.HandleFunc("/debug/pprof/trace", pprof.Trace)     // execution trace, ?seconds=N
admin.HandleFunc("/debug/pprof/symbol", pprof.Symbol)
// intentionally NOT /debug/pprof/cmdline: it returns os.Args, which often contain secrets

adminSrv := &http.Server{
    Addr:              *adminAddr,           // e.g. 127.0.0.1:6060, or :6060 behind a NetworkPolicy (see Part B)
    Handler:           admin,
    ReadHeaderTimeout: 5 * time.Second,      // slowloris protection
    WriteTimeout:      0,                    // see the trap below
}
go func() { log.Println(adminSrv.ListenAndServe()) }()
```

**Trap: `WriteTimeout`.** `?seconds=30` makes the handler block for 30 s before writing. If `WriteTimeout` is shorter, the server either cuts the connection or `net/http/pprof` refuses with *"profile duration exceeds server's WriteTimeout"*. Set `WriteTimeout` above the longest profile you'll request (or 0 on an internal-only listener).

**Trap: the admin server must start before anything can hang.** Start it in `main` before slow initialisation (DB migrations, cache warmup), or you cannot profile the startup that is stuck.

**Shutdown.** Shut the admin server down in your normal graceful-shutdown path (same `context` timeout as the app server). It must not keep the process alive.

## A3. Turn on the profiles that are off by default

```go
runtime.SetMutexProfileFraction(5)   // report on average 1 in 5 contention events. 0 = off (default). 1 = all.
runtime.SetBlockProfileRate(10_000)  // sample blocking events; "on average one event per 10,000 ns blocked". 1 = every event; 0 = off.
```

- **Cost.** Mutex fraction 5-100 is cheap enough to leave on in production. Block rate of `1` records every event and can be expensive on busy services; values of 10 µs to 1 ms (`10_000`..`1_000_000`) are common.
- **Set them in `main()` before serving traffic.** They are process-global.
- **Memory profile rate:** `runtime.MemProfileRate` (default 512 KiB) is read at allocation time; change it **only at the very start of `main`** (or `GODEBUG=memprofilerate=N`). Lower numbers = more detail, more overhead; `0` disables heap profiling.
- **Do not call `runtime.SetCPUProfileRate`** yourself; the CPU profiler is started per capture by the handler.

## A4. Label your samples (so one process profile can be sliced per endpoint/tenant)

Without labels you see *functions*; with labels you can ask "how much CPU did `/checkout` use?" or "which tenant is hot?" in an aggregate profile.

```go
func labeled(name string, h http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        pprof.Do(r.Context(), pprof.Labels("endpoint", name), func(ctx context.Context) {
            h(w, r.WithContext(ctx))
        })
    }
}
// app.HandleFunc("/cpu", labeled("cpu", cpuHandler))
```

(In the demo, `net/http/pprof` is imported as `pprof` and `runtime/pprof` as `rtpprof` to avoid the name clash.)

Rules: labels are inherited by goroutines **started inside** the `Do` callback; keep **cardinality low** (endpoint, tenant tier, job type, **not** user IDs or request IDs: each distinct label set creates distinct sample buckets and bloats profiles). CPU and goroutine profiles carry labels; heap profiles do not.

## A5. Authentication and exposure options (choose one, in this order of preference)

| Option | How | Pros | Cons |
|---|---|---|---|
| **Loopback + `kubectl port-forward`** | Bind `127.0.0.1:6060`; humans reach it through the API server's port-forward, which is protected by Kubernetes RBAC | No network exposure at all | Agents running outside the pod cannot scrape it |
| **Pod IP + NetworkPolicy** | Bind `:6060`; policy allows only the profiler/agent namespace | Supports continuous profilers | Policy must be enforced by your CNI |
| **Bearer token** (defence in depth) | `prof.AdminMux(token)` below | Works with any network layout | Secret management; a token is weaker than network isolation |
| **mTLS via mesh** | Sidecar terminates mTLS, authz policy on the admin port | Strong, centrally managed | Mesh complexity; check sidecar port handling (Part B) |

The tested helper used in this guide (auth + deliberately omitted `/cmdline`):

```go
// Package prof contains the production building blocks used in the profiling guide:
// an authenticated admin mux for pprof, and a memory watchdog that writes a heap profile
// to disk BEFORE the kernel OOM-kills the process (so there is evidence after the crash).
package prof

import (
	"crypto/subtle"
	"fmt"
	"log"
	"net/http"
	"net/http/pprof"
	"os"
	"path/filepath"
	"runtime/metrics"
	rtpprof "runtime/pprof"
	"strings"
	"time"
)

// AdminMux returns a mux exposing the pprof endpoints. If token != "" every request must carry
// "Authorization: Bearer <token>" (compared in constant time). Bind it to a non-public address.
func AdminMux(token string) http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("/debug/pprof/", pprof.Index) // also serves heap, goroutine, mutex, block, allocs, threadcreate by name
	mux.HandleFunc("/debug/pprof/profile", pprof.Profile)
	mux.HandleFunc("/debug/pprof/trace", pprof.Trace)
	mux.HandleFunc("/debug/pprof/symbol", pprof.Symbol)
	// Deliberately NOT registering /debug/pprof/cmdline: it leaks command-line flags (often secrets).
	if token == "" {
		return mux
	}
	want := []byte("Bearer " + token)
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		got := []byte(r.Header.Get("Authorization"))
		if subtle.ConstantTimeCompare(got, want) != 1 {
			http.Error(w, "unauthorized", http.StatusUnauthorized)
			return
		}
		mux.ServeHTTP(w, r)
	})
}

// WatchMemory polls Go's total mapped memory every `every`; when it exceeds frac*limit it writes a
// heap profile into dir (at most one per cooldown). limit is normally the container memory limit.
func WatchMemory(stop <-chan struct{}, limit uint64, frac float64, dir string, every, cooldown time.Duration) {
	samples := []metrics.Sample{{Name: "/memory/classes/total:bytes"}}
	var last time.Time
	t := time.NewTicker(every)
	defer t.Stop()
	for {
		select {
		case <-stop:
			return
		case <-t.C:
		}
		metrics.Read(samples)
		used := samples[0].Value.Uint64()
		if float64(used) < frac*float64(limit) || time.Since(last) < cooldown {
			continue
		}
		last = time.Now()
		name := filepath.Join(dir, fmt.Sprintf("heap-%s.pb.gz", last.UTC().Format("20060102T150405Z")))
		f, err := os.Create(name)
		if err != nil {
			log.Printf("prof: %v", err)
			continue
		}
		err = rtpprof.Lookup("heap").WriteTo(f, 0)
		f.Close()
		log.Printf("prof: memory %d MiB >= %.0f%% of limit; wrote %s (err=%v)", used>>20, frac*100, name, err)
	}
}

// Trim is a helper for turning "a, b ,c" env values into a slice (used for allow-lists).
func Trim(s string) []string {
	var out []string
	for _, p := range strings.Split(s, ",") {
		if p = strings.TrimSpace(p); p != "" {
			out = append(out, p)
		}
	}
	return out
}
```

`WatchMemory` is covered in Part B8 (capture evidence *before* an OOM kill). Tests (`prof/prof_test.go`) assert: 401 without/with wrong token, 200 with the right token, `cmdline` not served, and exactly one heap file written per cooldown.

## A6. Build settings that keep profiles readable

```bash
go build -trimpath -ldflags "-X main.version=$GIT_SHA" -o service ./cmd/service
```

- **Do not worry about `-s -w`** for function names: Go profiles are symbolized from the runtime's own tables, so a stripped binary still produces named profiles. (`-s -w` only affects external tools like `perf`/gdb and `pprof -disasm`.)
- **`-trimpath`** makes source paths module-relative (`example.com/svc/handler.go`) instead of build-machine absolute paths. For `pprof -list`, give pprof the matching source tree with `-source_path` and `-trim_path` (Part D).
- **Embed a version/commit**, and ship it as a pod label and a profile tag, so every profile can be tied to the exact code that produced it. Profiles also record the binary's **Build ID** (shown as `Build ID:` in `pprof` output); use it to match binary ⇄ profile.
- Keep the **unstripped build artifact** per release (in your registry/artifact store) if you rely on `-disasm`/`perf`.
- Containers: `FROM scratch`/distroless is fine; profiling is in-process and needs no tools in the image.

## A7. Profiles for batch jobs, CLIs and tests (no HTTP server)

Long-running services expose HTTP; everything else writes files.

```go
// CPU profile for the whole run of a CLI/batch job
f, _ := os.Create("cpu.pb.gz")
pprof.StartCPUProfile(f)
defer pprof.StopCPUProfile()

// heap profile at the end (run GC first so inuse reflects live data, not garbage)
runtime.GC()
h, _ := os.Create("heap.pb.gz"); pprof.Lookup("heap").WriteTo(h, 0); h.Close()
```

Tests and benchmarks need **no code**:

```bash
go test -bench=. -benchmem -cpuprofile cpu.out -memprofile mem.out -run '^$' ./pkg/...
go tool pprof -top cpu.out
go test -bench=. -benchmem -mutexprofile mu.out -blockprofile bl.out -run '^$' ./pkg/...
```

## A8. Metrics tell you *when* to profile

Profile on evidence, not hope. Export (Prometheus client_golang's Go collector does this by default): `go_goroutines`, `go_memstats_heap_inuse_bytes`, `go_memstats_alloc_bytes_total` (rate = allocation rate), `go_gc_duration_seconds`, `go_threads`, `process_resident_memory_bytes`, plus container CPU throttling from cAdvisor. Quick local look at GC behaviour: `GODEBUG=gctrace=1 ./service` prints one line per GC (heap before/after, CPU share). Alert on trends (goroutine count slope, heap growth, GC CPU fraction), and let the alert annotate "go capture a profile now" (Part C).

## A9. Newer runtime features worth knowing (verify against your Go version)

| Feature | What it gives you | Status |
|---|---|---|
| Per-thread CPU timers | Accurate CPU profiles on Linux with many threads | Since Go 1.18 (high confidence) |
| Lower tracing overhead | Traces cheap enough to take on demand | Since Go 1.21 (high) |
| **PGO** (profile-guided optimisation) | Feed a production CPU profile back into the compiler | GA since Go 1.21 (high); Part D9 |
| **Flight recorder** (`runtime/trace.FlightRecorder`) | Always-on in-memory trace ring buffer; dump the last N seconds *after* an incident | Added around Go 1.25 **(verify)** |
| Container-aware `GOMAXPROCS` | Defaults to the cgroup CPU limit instead of node core count, reducing throttling | Around Go 1.25 **(verify)**; on older Go use `go.uber.org/automaxprocs` or `GOMAXPROCS` env |
| Goroutine-leak profile | Detects goroutines blocked forever on unreachable channels/locks | Experimental in recent releases **(verify)** |

---

# Part B. Enable it in Kubernetes and big clusters

*(Untested here: no cluster was available. These are the standard patterns; verify names/annotations for your versions.)*

## B1. The model: profiling is **pull-based** and the admin port is **private**

```
                                   +------------------- pod -------------------+
  engineer: kubectl port-forward ->| :6060 admin (pprof)    :8080 app  <- Service/Ingress (public traffic)
  agent (Alloy/Parca/Pyroscope) -> |   ^ only reachable by profiler ns         |
                                   +--------------------------------------------+
  The Service and Ingress list ONLY port 8080. Port 6060 exists on the pod but is never routed.
```

Key facts:

- A **named `containerPort`** documents the admin port and lets scrapers select it by name; it does **not** expose anything by itself. Exposure happens only through a Service/Ingress/NodePort/hostPort, which you simply do not create for it.
- **Port-forward connects to the pod's network namespace**, so it reaches a server bound to **127.0.0.1** inside the pod. This is the safest mode for humans.
- **Scrapers outside the pod** (a DaemonSet agent, a central profiler) reach the **pod IP**, so the server must listen on `0.0.0.0`/pod IP and a NetworkPolicy must restrict who can connect. You can run both: bind `:6060` and protect it with policy + token.

## B2. The Deployment settings that matter for profiling

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: checkout, namespace: shop }
spec:
  replicas: 20
  selector: { matchLabels: { app: checkout } }
  template:
    metadata:
      labels:
        app: checkout
        version: "2026-12-12-a1b2c3d"           # tie profiles to code (also pass as env to the profiler tags)
      annotations:
        # only needed for annotation-driven scrapers such as Grafana Alloy/Pyroscope (names: verify for your version)
        profiles.grafana.com/cpu.scrape: "true"
        profiles.grafana.com/memory.scrape: "true"
        profiles.grafana.com/goroutine.scrape: "true"
        profiles.grafana.com/mutex.scrape: "true"
        profiles.grafana.com/block.scrape: "true"
        profiles.grafana.com/cpu.port_name: "admin"
        profiles.grafana.com/memory.port_name: "admin"
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: app
          image: registry.example.com/checkout@sha256:...
          ports:
            - { name: http,  containerPort: 8080 }
            - { name: admin, containerPort: 6060 }          # profiling + metrics; NOT in any Service
          env:
            - { name: ADMIN_ADDR,  value: ":6060" }
            - { name: POD_NAME,    valueFrom: { fieldRef: { fieldPath: metadata.name } } }
            - { name: GOMEMLIMIT,  value: "900MiB" }        # ~90% of the memory limit: GC works before the kernel kills you
            - { name: GOMAXPROCS,  value: "2" }             # = CPU limit on Go < 1.25 (verify for newer: automatic)
          resources:
            requests: { cpu: "1",   memory: "512Mi" }
            limits:   { cpu: "2",   memory: "1Gi" }
          readinessProbe: { httpGet: { path: /healthz, port: http }, periodSeconds: 5 }
          securityContext:
            readOnlyRootFilesystem: true                    # profiles live in memory; fine
            runAsNonRoot: true
            allowPrivilegeEscalation: false
          volumeMounts: [ { name: diag, mountPath: /diag } ]   # for the OOM-watchdog heap dumps (B8)
      volumes:
        - { name: diag, emptyDir: { sizeLimit: 512Mi } }
```

Notes:

- **CPU limit + throttling confounds CPU profiles.** If the container is throttled, wall time inflates while on-CPU samples don't; a "slow but low CPU" service may be throttled, not slow. Check `container_cpu_cfs_throttled_periods_total` alongside profiles. A Go process whose `GOMAXPROCS` (default: node cores on older Go) exceeds the CPU limit is the classic cause.
- **Profile the same build that is misbehaving.** Roll-forward fixes change the binary; keep the `version` label and capture before redeploying.
- **Resources for the profiler itself:** a CPU capture and a heap snapshot allocate buffers (single-digit MB); a `goroutine?debug=2` dump on 100k goroutines can be hundreds of MB of output. Leave memory headroom (do not run at 99% of the limit).

## B3. Network policy: let only the profiler in

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: checkout-admin-from-profiler, namespace: shop }
spec:
  podSelector: { matchLabels: { app: checkout } }
  policyTypes: [Ingress]
  ingress:
    - from:                                   # ONE `from` list with two selectors in ONE item = AND (namespace AND pod)
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: observability } }
          podSelector:       { matchLabels: { app.kubernetes.io/name: alloy } }
      ports: [ { protocol: TCP, port: 6060 } ]
    - from:                                   # normal app traffic from the ingress controller
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: ingress } }
      ports: [ { protocol: TCP, port: 8080 } ]
```

Remember: once any policy selects a pod for Ingress, **everything not listed is denied**, so include the app's real traffic sources. `kubectl port-forward` does **not** traverse NetworkPolicy (it goes through the kubelet to the pod's loopback/namespace), which is why it still works.

**Service mesh note (Istio/Linkerd):** the sidecar intercepts inbound traffic. If the agent scrapes the pod IP, either allow the port through the mesh authorization policy, or exclude it from interception (e.g. Istio `traffic.sidecar.istio.io/excludeInboundPorts: "6060"` **(verify)**), and make sure the app listens on the pod IP, not only loopback (sidecars may forward to `127.0.0.1` or to the pod IP depending on mode; test with a real scrape).

## B4. RBAC: who may reach a pod's profile endpoint

Humans/CI that profile through the API server need **only these verbs**:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: pod-profiler, namespace: shop }
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
  - apiGroups: [""]
    resources: ["pods/portforward"]
    verbs: ["create"]                      # this is the permission that lets `kubectl port-forward` work
  # optional (API-server pod proxy path, see C2):
  - apiGroups: [""]
    resources: ["pods/proxy"]
    verbs: ["get"]
  # optional, for distroless debugging:  resources: ["pods/ephemeralcontainers"], verbs: ["patch"]
```

Bind it to an on-call group with a RoleBinding (`kubectl create rolebinding oncall-profiler --role=pod-profiler --group=oncall -n shop`). Treat `pods/portforward` as sensitive: it reaches every port on the pod, not only 6060. Audit-log it.

## B5. What "big clusters" actually do: continuous profiling

One-off captures (Part C) answer "what is wrong right now?". At fleet scale, teams add **continuous profiling**: every service is sampled all the time so that *when* an incident happens, the profile **from before and during the incident already exists**, comparable against last week.

```
   pods (Go)                      collectors                      storage + query                   people
 +-----------+   pull /debug/pprof  +--------------------+  push   +--------------------------+   +-------------------+
 | app :6060 | <------------------- | Grafana Alloy /    | ------> | Pyroscope / Parca /      |   | Grafana flame     |
 +-----------+   (every 10-60s)     | Parca agent        |         | vendor backend           |<--| graph, diff view, |
 +-----------+                      | (DaemonSet or      |         |  distributor -> ingester |   | pprof download,   |
 | app :6060 | <------------------- |  central pull)     |         |  -> object storage (S3)  |   | alerts            |
 +-----------+                      +--------------------+         +--------------------------+   +-------------------+
   OR in-process SDK push (pyroscope-go, Cloud Profiler, Datadog) ---------------^
   OR eBPF agent (no code change, CPU only, node-wide) ----------------------------^
```

### The four ways to get profiles into the backend

| Approach | How it works | Code change | Covers | Costs / limits |
|---|---|---|---|---|
| **Pull scraping** | Agent discovers pods (Kubernetes SD), scrapes `/debug/pprof/*` on a schedule, labels with pod/namespace/version | Only the admin listener from Part A | cpu, heap, allocs, goroutine, mutex, block | Needs network path + NetworkPolicy; app must expose pprof |
| **Push SDK** | Library inside the process periodically captures and uploads | Add SDK + config | Same profile types, plus labels per request | One more dependency; credentials in the pod; outbound traffic |
| **eBPF agent** | DaemonSet samples stacks node-wide from the kernel (frame-pointer unwinding; Go keeps frame pointers) | **None** | **CPU only**, all processes incl. non-Go | Needs privileged-ish access (`CAP_SYS_ADMIN`/`CAP_BPF`, host PID/`/sys`, often privileged DaemonSet); no heap/goroutine/mutex; symbolization needs build info |
| **Vendor agent/SDK** (Google Cloud Profiler, Datadog, Elastic, Polar Signals Cloud) | Same ideas, hosted backend | SDK or agent | Varies | Cost, data leaves your cluster |

Typical large-cluster pattern: **pull scraping (or SDK) for the Go-specific profiles** (heap, goroutine, mutex) **plus an eBPF agent for broad CPU coverage**, all into one backend, tagged with the same `service`/`version`/`pod`/`region` labels.

### Push SDK example (Pyroscope-style; package path and options: verify)

```go
import "github.com/grafana/pyroscope-go"

pyroscope.Start(pyroscope.Config{
    ApplicationName: "checkout",
    ServerAddress:   os.Getenv("PYROSCOPE_URL"),        // e.g. http://pyroscope.observability:4040
    Tags:            map[string]string{"pod": os.Getenv("POD_NAME"), "version": version},
    ProfileTypes: []pyroscope.ProfileType{
        pyroscope.ProfileCPU, pyroscope.ProfileAllocObjects, pyroscope.ProfileAllocSpace,
        pyroscope.ProfileInuseObjects, pyroscope.ProfileInuseSpace, pyroscope.ProfileGoroutines,
        pyroscope.ProfileMutexCount, pyroscope.ProfileMutexDuration,
        pyroscope.ProfileBlockCount, pyroscope.ProfileBlockDuration,
    },
})
// You still must call runtime.SetMutexProfileFraction / SetBlockProfileRate yourself (A3).
```

### Pull-scrape skeleton (Grafana Alloy; component names and arguments: verify against your Alloy version)

```
discovery.kubernetes "pods" { role = "pod" }

discovery.relabel "go_pods" {
  targets = discovery.kubernetes.pods.targets
  rule { action = "keep"  source_labels = ["__meta_kubernetes_pod_annotation_profiles_grafana_com_cpu_scrape"]  regex = "true" }
  rule { action = "replace" source_labels = ["__meta_kubernetes_namespace"] target_label = "namespace" }
  rule { action = "replace" source_labels = ["__meta_kubernetes_pod_name"]  target_label = "pod" }
  rule { action = "replace" source_labels = ["__meta_kubernetes_pod_label_app"] target_label = "service_name" }
  rule { action = "replace" source_labels = ["__meta_kubernetes_pod_label_version"] target_label = "version" }
}

pyroscope.scrape "go" {
  targets    = discovery.relabel.go_pods.output
  forward_to = [pyroscope.write.backend.receiver]
  profiling_config { profile.process_cpu { enabled = true } profile.memory { enabled = true }
                     profile.goroutine { enabled = true } profile.mutex { enabled = true } profile.block { enabled = true } }
}
pyroscope.write "backend" { endpoint { url = "http://pyroscope.observability:4040" } }
```

### Sizing and sampling strategy (formulas, not promises)

- **CPU:** the scraper asks for a short window (commonly ~10 s) once per interval (commonly ~1 min); overhead is the CPU profiler's cost for those seconds (~1-5% while on) averaged over time, so well under 1%.
- **Heap/goroutine/mutex/block:** point-in-time snapshots, cheap, one per interval.
- **Volume estimate:** `pods x profile_types x (86400 / interval_s) x avg_profile_KB`. Example: 1,000 pods x 6 types x 1,440/day x ~50 KB ≈ 430 GB/day *raw*; real backends deduplicate stacks and store far less, but the formula shows why teams **sample a subset of replicas per service** (e.g. 5-10 pods, or 10%), lengthen the interval for quiet services, and set **retention** (7-30 days hot, longer for downsampled).
- **Cardinality:** tags must stay low (`service`, `version`, `region`, `pod`); never request IDs or user IDs.
- **Link profiles to traces:** attach the span ID as a profiler label (`span_id`) so a slow trace span can jump straight to the profile of that span (supported by several backends; **verify** for yours).

## B6. Rollout plan for a large fleet (do it in this order)

1. **Library/base-template change:** a shared Go "service bootstrap" package that starts the admin listener (A2), sets mutex/block rates (A3), adds labels middleware (A4), and reads address/token from env. Fix it once; every service inherits it.
2. **Cluster policy:** default-deny NetworkPolicy plus an allow rule for the profiler namespace; Kyverno/Gatekeeper policy rejecting any Service that exposes the admin port or any Ingress to it.
3. **Canary:** enable on 1-2 services, watch their CPU/memory/latency for a week, compare with baseline (overhead should be within noise).
4. **Collector:** deploy the scraper/agent; confirm profiles arrive with the right labels; run a deliberate load test and confirm a flame graph shows the expected hot function.
5. **Access:** RBAC (B4), an on-call runbook (Part E), dashboards linking alerts to the profile view.
6. **Scale out** by default via the template; opt-out, not opt-in.

## B7. Safe-use rules at scale

- **One CPU profile per process at a time.** A second concurrent request fails with an error like "cpu profiling already in use". Continuous profilers and a human can collide; coordinate (or have humans use a pod the scraper skips).
- **Don't capture traces on every replica at once.** Trace output is large (our 3 s trace under load was 4.6-6.7 MB) and costs CPU; pick **one** or a few pods.
- **`goroutine?debug=2` is heavy** on processes with huge goroutine counts (our leak case: a 3.3 MB dump for ~10k goroutines; 1M goroutines is gigabytes and briefly stops the world). Prefer `debug=1` (grouped) first.
- **Prefer one representative pod** (`kubectl get pods -l app=checkout` and pick the hottest by CPU: `kubectl top pods`), then widen only if profiles differ.
- **Evictions and rollouts delete the evidence.** If a pod is about to die (OOM), the profile must already exist: see B8.
- **Profiles are sensitive.** They reveal function names, file paths, labels, sometimes tenant names; `goroutine?debug=2` includes stack frames with some argument values. Store with the same access control as logs.

## B8. Capture evidence before an OOM kill

When a pod is OOM-killed, the process (and its in-memory profiles) are gone. Two defences: **continuous profiling** (B5), and **a watchdog that dumps a heap profile when memory crosses a threshold** to a volume that survives the container restart (`emptyDir` survives container restarts within the same pod).

```go
// in main(), after the admin server starts
stop := make(chan struct{})
defer close(stop)
go prof.WatchMemory(stop, 1<<30 /*container limit*/, 0.85, "/diag", 5*time.Second, 10*time.Minute)
```

This is `prof.WatchMemory` from A5 (tested: it writes exactly one heap profile when the threshold is crossed, then honours the cooldown). After the restart, retrieve it with `kubectl cp shop/checkout-abc:/diag/heap-20261212T031500Z.pb.gz .` (if the pod is still alive; for deleted pods, ship the file to object storage from a sidecar or an exit hook). Combine with `GOMEMLIMIT` so the GC fights *before* the kernel kills.

---

# Part C. Extract profiles

## C1. The endpoint reference (all verified against the demo)

All paths are under `http://HOST:6060/debug/pprof/`. Use `curl -s -o FILE URL`.

| URL | Returns | Notes |
|---|---|---|
| `/` | HTML index listing every profile and its current count | `curl -s URL/ \| sed 's/<[^>]*>//g'` for a text list |
| `profile?seconds=30` | CPU profile (pb.gz), blocks for 30 s | Default 30 s. Needs **load during the window**. One at a time per process |
| `heap` | Heap profile (pb.gz) with `inuse_*` and `alloc_*` indexes | State as of the **last completed GC**. Add `?gc=1` to force a GC first |
| `heap?seconds=30` | **Delta** heap profile: what changed over 30 s | Best leak finder; our run showed `main.cacheHandler` +46 MB in 8 s |
| `allocs` | Same data as heap; `pprof` defaults to `alloc_space` | For GC pressure |
| `goroutine` | pb.gz of all goroutine stacks | For `pprof` analysis |
| `goroutine?debug=1` | Text, **grouped by stack with counts**; first line = total | Cheap, human-readable. `goroutine profile: total 10343` |
| `goroutine?debug=2` | Text, **one block per goroutine** with state and wait time (`[chan send, 5 minutes]`) | Heavy; shows which goroutines are old |
| `mutex`, `block` | pb.gz (empty unless enabled in A3) | `?seconds=N` for a delta |
| `threadcreate` | Thread creation stacks | Rare |
| `trace?seconds=3` | Execution trace (binary) | Large; `go tool trace` |
| `heap?debug=1` | Text form with the `# Heap*`/`# NumGC` runtime stats at the bottom | Quick memory stats without a tool: `\| grep -E '^# (HeapInuse\|HeapAlloc\|NumGC) '` |

Examples that were run:

```bash
A=http://127.0.0.1:6060/debug/pprof
curl -s -o cpu.pb.gz     "$A/profile?seconds=15"       # while load is running
curl -s -o heap.pb.gz    "$A/heap"
curl -s -o heap_delta.pb.gz "$A/heap?seconds=8"
curl -s -o mutex.pb.gz   "$A/mutex"
curl -s -o trace.out     "$A/trace?seconds=3"
curl -s "$A/goroutine?debug=1" | head -1               # goroutine profile: total 10343
```

## C2. Five ways to reach a pod's admin port

| # | Method | Command | Works when | Watch out |
|---|---|---|---|---|
| 1 | **`kubectl port-forward`** (default for humans) | `kubectl -n shop port-forward pod/checkout-abc 6060:6060` then `curl localhost:6060/debug/pprof/heap` | Server bound to `127.0.0.1` or `0.0.0.0`; RBAC `pods/portforward` | Tunnel dies if the pod restarts; one connection long-lived: fine for 30 s CPU captures. Pick a free local port per pod if forwarding several |
| 2 | **API-server pod proxy** (no tunnel process) | `kubectl get --raw "/api/v1/namespaces/shop/pods/checkout-abc:6060/proxy/debug/pprof/heap" > heap.pb.gz` | RBAC `pods/proxy`; server must listen on the **pod IP** (not loopback only) | API server request timeouts may cut long `seconds=` captures; the output goes through the control plane, so avoid huge traces |
| 3 | **Directly from inside the cluster** | A debug pod or the profiler's pod: `curl http://POD_IP:6060/debug/pprof/heap` | NetworkPolicy allows the source | Needs the pod IP: `kubectl get pod -o wide` |
| 4 | **Ephemeral debug container** (distroless images with no `curl`) | `kubectl debug -it pod/checkout-abc --image=curlimages/curl --target=app -- sh` then `curl localhost:6060/...` | The ephemeral container shares the pod's network namespace, so `localhost:6060` works even when the app is loopback-bound | Needs RBAC for `pods/ephemeralcontainers`; get the file out with `kubectl cp` (needs `tar`) or pipe: `... -- curl -s localhost:6060/debug/pprof/heap` to stdout and redirect locally |
| 5 | **Let the continuous profiler hold it** | Query the backend (Grafana flame graph; download as pprof) | A collector is deployed (B5) | Retention/sampling decide what you get |

**`go tool pprof` can read straight from a URL**, including through a port-forward, and opens its UI:

```bash
go tool pprof -http=:8081 "http://localhost:6060/debug/pprof/profile?seconds=30"
```

## C3. Pick the right pod

In a 50-replica Deployment, profiling the wrong pod wastes the incident.

```bash
kubectl -n shop top pods -l app=checkout --sort-by=cpu | head          # hottest by CPU (needs metrics-server)
kubectl -n shop get pods -l app=checkout -o wide                        # node, IP, age; same-version pods only
kubectl -n shop get pod checkout-abc -o jsonpath='{.metadata.labels.version}{"\n"}'
```

Capture from the **hottest** replica, and also from a **healthy** one: the diff (D7) between them is often the whole answer. For memory leaks pick the **oldest** pod (longest uptime = most leaked).

## C4. A bundle collector (syntax-checked, not run against a cluster)

`scripts/collect-pprof.sh` captures a consistent set from one pod through port-forward and records pod metadata (so the profile can later be tied to node, image and limits):

```bash
#!/usr/bin/env bash
# collect-pprof.sh: capture a profile bundle from ONE pod, via port-forward, into ./profiles/<ts>_<pod>/
# usage: collect-pprof.sh <namespace> <pod> [admin-port=6060] [cpu-seconds=30] [bearer-token]
set -euo pipefail
NS=${1:?namespace}; POD=${2:?pod}; PORT=${3:-6060}; SECS=${4:-30}; TOKEN=${5:-}
LOCAL=$(( (RANDOM % 20000) + 20000 ))
OUT="profiles/$(date -u +%Y%m%dT%H%M%SZ)_${POD}"
mkdir -p "$OUT"

kubectl -n "$NS" port-forward "pod/$POD" "$LOCAL:$PORT" >"$OUT/portforward.log" 2>&1 &
PF=$!
trap 'kill $PF 2>/dev/null || true' EXIT
for _ in $(seq 1 50); do curl -s -o /dev/null "localhost:$LOCAL/debug/pprof/" && break; sleep 0.2; done

H=(); [ -n "$TOKEN" ] && H=(-H "Authorization: Bearer $TOKEN")
get() { curl -sS --fail --max-time $((SECS + 30)) "${H[@]}" -o "$OUT/$1" "localhost:$LOCAL/debug/pprof/$2"; }

# metadata first: which binary / pod / node produced this
kubectl -n "$NS" get pod "$POD" -o json | jq '{pod:.metadata.name,node:.spec.nodeName,image:.spec.containers[].image,labels:.metadata.labels,limits:[.spec.containers[].resources]}' >"$OUT/pod.json"

get goroutine.txt   "goroutine?debug=1"         # grouped, human-readable; cheap
get heap.pb.gz      "heap"                      # inuse + alloc sample indexes
get allocs.pb.gz    "allocs"
get mutex.pb.gz     "mutex"
get block.pb.gz     "block"
get cpu.pb.gz       "profile?seconds=$SECS"     # blocks for SECS; only one CPU profile at a time per process
get heap_delta.pb.gz "heap?seconds=$SECS"       # what grew DURING the window (leak hunting)
echo "saved to $OUT"; ls -la "$OUT"
```

Usage: `./collect-pprof.sh shop checkout-abc 6060 30 "$TOKEN"` -> `profiles/20261212T031500Z_checkout-abc/{goroutine.txt,heap.pb.gz,allocs.pb.gz,mutex.pb.gz,block.pb.gz,cpu.pb.gz,heap_delta.pb.gz,pod.json}`.

To sweep **several pods one after another** (never in parallel for CPU captures on the same node when you are diagnosing contention; you'd distort it):

```bash
for p in $(kubectl -n shop get pods -l app=checkout -o name | head -3 | cut -d/ -f2); do
  ./collect-pprof.sh shop "$p" 6060 30 "$TOKEN"
done
```

## C5. A capture protocol (so profiles are comparable and trustworthy)

1. **State the question first** ("what burns CPU?" / "what grows?" / "where do we block?"). It decides *which* profile.
2. **Baseline.** If you can, capture a healthy pod or an earlier time as well (for diffs).
3. **Capture during the symptom.** CPU: under load, `seconds >= 30`. Memory: at least two snapshots, 10-30 minutes apart, or a delta. Goroutines: two counts a few minutes apart.
4. **Capture metadata** with every bundle: pod, node, image digest, version label, Go version (`go version -m ./binary` or from `cmdline`), CPU/memory limits, current throttling, concurrent load (RPS).
5. **Never profile only once** for a decision. Samples are statistical; a single 30 s window on a bursty service can mislead. Two or three captures that agree are evidence.
6. **Store** the raw `.pb.gz` files with the incident ticket. They are the evidence, small, and re-analysable later with any tool.
7. **Name** files `<ts>_<pod>_<type>.pb.gz` (the script does this per directory).

## C6. Getting files off a pod when the usual routes are blocked

- **Pipe to stdout, not `kubectl cp`** (which needs `tar` in the image): `kubectl exec POD -c app -- cat /diag/heap-....pb.gz > heap.pb.gz` (needs `cat`), or from an ephemeral container with `curl` as in C2 #4.
- **Large traces:** gzip on the fly (`curl ... | gzip > trace.out.gz`), capture **1-5 seconds**, not 30.
- **Pod about to be evicted:** capture first, investigate afterwards; do not scale or restart before the capture.
- **Air-gapped/prod bastion:** do the capture on the bastion (`kubectl` + `curl`), copy bundles out through your approved channel; analyse on a laptop with the same Go version family (the `pprof` tool is version-independent for the profile format, but source/line mapping needs the matching code).

---

# Part D. Use the profiles

All outputs below come from the demo service under a 16-worker load (`profdemo` bad build: **1,723 requests/s**). The five bugs, one per endpoint: `/cpu` (regexp compiled per request), `/alloc` (quadratic string concatenation), `/leak` (goroutine blocked on an unbuffered channel after a timeout), `/cache` (unbounded map), `/lock` (slow work inside a mutex).

## D1. The pprof toolbox (what to type, in the order you'll need it)

```bash
go tool pprof cpu.pb.gz                  # interactive shell; type: top, top -cum, list FuncName, peek FuncName, web, tags, help
go tool pprof -top  cpu.pb.gz            # one-shot text table
go tool pprof -http=:8081 cpu.pb.gz      # browser UI: Top, Graph, Flame Graph, Peek, Source, Disassemble; view menu at the top
go tool pprof -svg  cpu.pb.gz > cpu.svg  # static graph (needs Graphviz `dot`)
```

| Flag / command | Use |
|---|---|
| `-top`, `-cum` (sort by cumulative) | The first view. Sort both ways |
| `-nodecount=N` | Show N rows |
| `-list REGEX` / `list REGEX` | **Annotated source** per line (needs the source tree; see below) |
| `-peek REGEX` | Callers and callees of a function, with weights |
| `-focus=REGEX` / `-ignore=REGEX` | Keep only (or drop) samples whose stack matches |
| `-show=` / `-hide=` | Only affects display of nodes (not weights) |
| `-tagfocus=key=value` / `-tags` | Slice by **pprof labels** (A4) |
| `-sample_index=NAME` | Choose the value: heap = `inuse_space`, `inuse_objects`, `alloc_space`, `alloc_objects`; mutex/block = `contentions`, `delay` |
| `-base FILE` | **Subtract** a baseline profile |
| `-diff_base FILE` | **Compare** against a baseline, showing negative values for improvements |
| `-normalize` | Scale the profile so totals are comparable (when load differs between captures) |
| `-lines` / `-functions` | Granularity: group by source line vs by function |
| `-trim_path`, `-source_path` | Map recorded paths (from `-trimpath` builds, CI machines) to your checkout |
| `-unit=ms` etc. | Units |
| Several files | `go tool pprof -proto a.pb.gz b.pb.gz > merged.pb.gz` merges profiles (verified; used for PGO) |

`list` needs the matching **source**. If the binary was built with `-trimpath`, point pprof at your checkout: `go tool pprof -source_path=$PWD -trim_path=example.com/svc ./cpu.pb.gz`. With a profile from a different commit than your tree, line numbers drift; **check out the exact `version` commit** (that is why you label by git SHA).

## D2. Reading a CPU profile (real output, and the lesson)

```text
Time: 2026-12-12 08:48:16 IST
Duration: 15.12s, Total samples = 22440ms (148.41%)
Showing nodes accounting for 8580ms, 38.24% of 22440ms total
Dropped 396 nodes (cum <= 112.20ms)
Showing top 10 nodes out of 186
      flat  flat%   sum%        cum   cum%
    3550ms 15.82% 15.82%     3550ms 15.82%  runtime.memmove
     700ms  3.12% 18.94%      870ms  3.88%  runtime.findObject
     670ms  2.99% 21.93%      670ms  2.99%  runtime.(*mspan).base (inline)
     670ms  2.99% 24.91%      870ms  3.88%  runtime.(*unwinder).resolveInternal
     570ms  2.54% 27.45%     1630ms  7.26%  runtime.scanobject
     540ms  2.41% 29.86%      540ms  2.41%  runtime.nextFreeFast (inline)
     510ms  2.27% 32.13%      510ms  2.27%  internal/runtime/syscall.Syscall6
     470ms  2.09% 34.22%     1030ms  4.59%  runtime.mallocgcTiny
     460ms  2.05% 36.27%     1190ms  5.30%  runtime.(*sweepLocked).sweep
     440ms  1.96% 38.24%     7970ms 35.52%  runtime.mallocgc
```

**Read this carefully.** `Total samples = 22440ms (148.41%)` means ~1.5 cores were busy during a 15 s window (more than 100% is normal on multi-core). The top **flat** entry is `runtime.memmove` (16%): "the program copies memory", with no application function in sight. Now sort by **cum**:

```text
Duration: 15.12s, Total samples = 22.44s (148.41%)
      flat  flat%   sum%        cum   cum%
         0     0%     0%     17.10s 76.20%  net/http.(*conn).serve
     0.13s  0.58%  0.58%      8.46s 37.70%  main.allocHandler
     0.01s 0.045%  2.58%      7.31s 32.58%  main.cpuHandler
         0     0%  2.72%      6.93s 30.88%  regexp.Compile (inline)
     3.55s 15.82% 21.30%      3.55s 15.82%  runtime.memmove
         0     0% 21.75%      3.18s 14.17%  runtime.gcBgMarkWorker
         0     0% 21.88%      3.14s 13.99%  runtime.gcBgMarkWorker.func2
```

Now the story appears:

- `main.allocHandler` = **37.7%** of all CPU (cum) and `main.cpuHandler` = **32.6%**.
- Inside `cpuHandler`, `regexp.Compile` = **30.9%**: compiling a regular expression on every request.
- `runtime.mallocgc` is **35.5%** (cum) and the GC background workers (`gcBgMarkWorker`) take **14%**: the CPU is spent allocating and collecting garbage. **This is the pattern "CPU problem that is really an allocation problem"**; fixing the allocations removes CPU time *and* GC time.
- The flat `memmove` is the string concatenation (`out += ...`) copying an ever-growing string.

**Zoom in on a function with `list`:**

```text
ROUTINE ======================== main.allocHandler in profdemo/main.go
     130ms      8.46s (flat, cum) 37.70% of Total
      70ms       70ms     58:		for i := 0; i < 2000; i++ {
      40ms      8.35s     59:			out += strconv.Itoa(i) // BUG: O(n^2) copying
      20ms       40ms     62:	fmt.Fprintln(w, len(out))
```

Line 59, `out += strconv.Itoa(i)`, has `40ms` flat but **`8.35s` cumulative**: the cost is in what the line *calls* (the string growth and allocator). `list` points to the exact line.

**See who calls what with `peek`:** `go tool pprof -peek 'regexp.MustCompile$' cpu.pb.gz` showed a single caller, `main.cpuHandler` (100% of the 6.93 s). One caller = a localised fix.

### Slice by endpoint using labels (A4)

```text
 endpoint: Total 16.0s
              8.5s (52.90%): alloc
              7.3s (45.78%): cpu
           100.0ms ( 0.62%): cache
            60.0ms ( 0.37%): leak
            50.0ms ( 0.31%): lock
```

```text
Duration: 15.12s, Total samples = 22.44s (148.41%)
Active filters:
   tagfocus=endpoint=cpu
     0.01s 0.045% 0.045%      7.31s 32.58%  main.cpuHandler
         0     0% 0.045%      6.93s 30.88%  regexp.Compile (inline)
```

Without labels you'd know "regexp.Compile is hot". With labels you know **which endpoint** and its share of total CPU (`alloc` 52.9%, `cpu` 45.8%). That is the difference between "something is slow" and "owner: checkout team, endpoint /alloc".

### Common CPU patterns and what they mean

| What you see (cum) | Likely cause | Fix direction |
|---|---|---|
| `runtime.mallocgc`, `gcBgMarkWorker`, `scanobject` high | Allocation rate too high | Reduce allocations (pre-size slices, reuse buffers, `sync.Pool`, avoid string concat, avoid `fmt` in hot paths) |
| `runtime.memmove` / `growslice` | Copying while appending/concatenating | Pre-allocate (`make([]T, 0, n)`), `strings.Builder.Grow` |
| `regexp.*Compile`, `json.Unmarshal` in the request path | Repeated expensive setup | Hoist to package level; use typed decoding / faster codec |
| `runtime.futex`/`lock2`/`schedule` high | Scheduler/lock overhead; too many goroutines/threads | Check mutex/block profiles, goroutine counts, `GOMAXPROCS` vs limit |
| `syscall.*` (`Syscall6`, `read`, `write`) | I/O bound / chatty syscalls | Batching, buffering, fewer small writes |
| `runtime.selectgo`, `chanrecv` high in `cpu` | Busy channel loops | Redesign hand-offs; look at the trace |
| Time mostly in your *dependencies* | Library hot spot | Upgrade, replace, or avoid the call |

## D3. Reading heap profiles: live memory versus allocation churn

**Live memory (`inuse_space`): the leak/retention question.**

```text
Time: 2026-12-12 08:48:43 IST
Showing nodes accounting for 212.71MB, 97.01% of 219.26MB total
Dropped 20 nodes (cum <= 1.10MB)
Showing top 5 nodes out of 33
      flat  flat%   sum%        cum   cum%
  162.04MB 73.90% 73.90%   162.04MB 73.90%  main.cacheHandler
   38.17MB 17.41% 91.31%    38.17MB 17.41%  main.allocHandler
    6.50MB  2.97% 94.28%     6.50MB  2.97%  runtime.malg
    3.50MB  1.60% 95.87%     3.50MB  1.60%  regexp/syntax.(*parser).newRegexp
    2.50MB  1.14% 97.01%     2.50MB  1.14%  regexp/syntax.(*compiler).inst
```

`main.cacheHandler` holds **162 MB (74%)** of live heap: the unbounded cache (each unique key keeps a 16 KiB buffer forever). Note the profile says 219 MB, while `HeapInuse` from `heap?debug=1` read **381 MB** at the same moment: the profile reflects the **last completed GC**. Use `?gc=1` for a fresh view when precision matters.

**Allocation churn (`alloc_space`): the GC-pressure question.**

```text
Time: 2026-12-12 08:48:43 IST
Showing nodes accounting for 74.93GB, 96.51% of 77.64GB total
Dropped 123 nodes (cum <= 0.39GB)
Showing top 6 nodes out of 31
      flat  flat%   sum%        cum   cum%
   63.69GB 82.03% 82.03%    63.76GB 82.11%  main.allocHandler
    3.77GB  4.86% 86.90%     3.77GB  4.86%  regexp/syntax.(*compiler).inst
    3.27GB  4.22% 91.11%     3.27GB  4.22%  regexp/syntax.(*parser).newRegexp
    2.75GB  3.55% 94.66%     2.75GB  3.55%  regexp.onePassCopy
    0.90GB  1.16% 95.82%     2.02GB  2.61%  regexp.makeOnePass
    0.54GB  0.69% 96.51%     0.54GB  0.69%  regexp.newQueue (inline)
```

`main.allocHandler` allocated **63.7 GB** (82% of everything allocated since start) even though only 38 MB of it is live: that is **garbage**. It explains the 15% CPU in GC workers. Rule: **live heap -> memory problems; alloc -> CPU/GC problems.**

**Finding a leak:** a single snapshot shows *who holds memory*; to show **growth**, use a delta:

```bash
curl -s -o heap_delta.pb.gz "$A/heap?seconds=30"
go tool pprof -sample_index=inuse_space -top heap_delta.pb.gz       # in our run: main.cacheHandler +46 MB over 8 s
```

or compare two snapshots: `go tool pprof -sample_index=inuse_space -diff_base=heap_t0.pb.gz heap_t1.pb.gz`.

**Other heap facts:** sampling is by bytes (default 512 KiB), so very small, rare allocations may not appear; `inuse_objects` helps when many small objects (GC scan cost) rather than big ones are the issue; the Go heap is not the whole RSS: add goroutine stacks, runtime metadata, cgo/mmap. Compare `process_resident_memory_bytes` with `go_memstats_sys_bytes`.

## D4. Goroutine profiles: leaks and pile-ups

Count first (cheap, from metrics or `debug=1`'s first line):

```text
before load: goroutine profile: total 6
after  load: goroutine profile: total 10343        <- grows with traffic and never comes back = leak
```

Then identify the stack:

```text
Time: 2026-12-12 08:48:43 IST
Showing nodes accounting for 10340, 100% of 10343 total
Dropped 38 nodes (cum <= 51)
      flat  flat%   sum%        cum   cum%
     10340   100%   100%      10340   100%  runtime.gopark
         0     0%   100%      10337 99.94%  main.leakHandler.func1
         0     0%   100%      10337 99.94%  runtime.chansend
         0     0%   100%      10337 99.94%  runtime.chansend1
```

**99.94% of goroutines are in `main.leakHandler.func1` parked in `runtime.chansend`.** `debug=2` shows each goroutine's state and how long it has waited:

```text
goroutine 36462 [chan send]:
main.leakHandler.func1()
	.../main.go:74 +0x36
created by main.leakHandler in goroutine 13376
	.../main.go:72 +0x86
```

State `[chan send]` + the creation site = a goroutine trying to send on a channel nobody receives from. In real incidents `debug=2` shows durations like `[chan send, 47 minutes]`; **old and blocked = leaked**.

| Goroutine state in the dump | Means | Typical leak cause |
|---|---|---|
| `chan send` / `chan receive` | blocked on a channel | Unbuffered channel with a receiver that left (timeout, cancelled context) |
| `select` (no cases ready) | waiting on several channels | Missing `ctx.Done()` case |
| `sync.Mutex.Lock` / `sync.Cond.Wait` | waiting for a lock/cond | Deadlock or lock never released |
| `IO wait` / `netpoll` | waiting on network I/O | Missing timeouts on HTTP clients/servers |
| `sleep` | `time.Sleep` | Retry loops with no cancel |
| `semacquire` | `WaitGroup`/semaphore | `wg.Wait()` that never completes |

**Fixes** (what the demo's `-fixed` mode does): buffer the channel (`make(chan int, 1)`) so the sender never blocks, or have every goroutine select on `ctx.Done()`; **every goroutine needs a defined exit.** After the fix: **6 goroutines** after the same load (vs 10,343).

## D5. Mutex and block profiles: contention

These are **off by default** (A3). With the demo they were on.

```text
Time: 2026-12-12 08:48:43 IST
Showing nodes accounting for 296.03s, 99.60% of 297.23s total
Dropped 13 nodes (cum <= 1.49s)
Showing top 5 nodes out of 10
      flat  flat%   sum%        cum   cum%
   296.03s 99.60% 99.60%    296.03s 99.60%  sync.(*Mutex).Unlock (inline)
         0     0% 99.60%    295.75s 99.50%  main.lockHandler
         0     0% 99.60%    295.75s 99.50%  main.main.labeled.func8
         0     0% 99.60%    295.75s 99.50%  main.main.labeled.func8.1
         0     0% 99.60%    295.95s 99.57%  net/http.(*ServeMux).ServeHTTP
```

```text
Time: 2026-12-12 08:48:43 IST
Showing nodes accounting for 411.76s, 100% of 411.76s total
Dropped 44 nodes (cum <= 2.06s)
Showing top 6 nodes out of 25
      flat  flat%   sum%        cum   cum%
   334.82s 81.31% 81.31%    334.82s 81.31%  sync.(*Mutex).Lock (inline)
    34.76s  8.44% 89.76%     34.76s  8.44%  runtime.selectgo
    33.15s  8.05% 97.81%     33.15s  8.05%  runtime.chanrecv1
     9.02s  2.19%   100%      9.02s  2.19%  sync.(*Cond).Wait
         0     0%   100%     16.76s  4.07%  main.leakHandler
         0     0%   100%    334.62s 81.26%  main.lockHandler
```

How to read:

- **mutex** = total time goroutines were **delayed waiting for a mutex that someone else held**; the stack shown is the **unlocker** (holder side). Here: `main.lockHandler` held the lock while doing slow work: **296 s of cumulative waiting in a 30 s test** (16 workers piled up).
- **block** = where goroutines **sat blocked** (any primitive). `sync.(*Mutex).Lock` = 81% (the waiters; same culprit seen from the other side), `runtime.selectgo` + `chanrecv1` = the `time.After` select in `/leak`, `sync.(*Cond).Wait` = HTTP server internals (benign, idle waiting).
- Read **delay** (time), not just `contentions` (count). Ignore known-benign waits (idle workers, `time.Sleep`-like parking).
- Fix pattern: shrink the critical section (do slow work outside the lock), shard the lock, use `sync.RWMutex` for read-mostly data, or use atomics/immutable snapshots. After the fix the mutex profile showed ~1.9 s total (vs 296 s), most of it runtime-internal.

## D6. The execution trace: when aggregates can't explain it

Use `trace` for **latency, scheduling, GC pauses, goroutine blocking over time**: questions that are about *when* and *in what order*.

```bash
curl -s -o trace.out "$A/trace?seconds=3"      # keep it short: 3-5 s; ours was 4.6-6.7 MB under load
go tool trace trace.out                         # opens a browser UI
```

The UI's useful views: **Goroutine analysis** (per-function time split into execution / blocked on sync / blocked on network / scheduler wait / GC assist), **Synchronization blocking profile**, **Network blocking profile**, **Scheduler latency profile**, **Minimum mutator utilization** (GC impact), **Flame graph** and the timeline (zoom into a slow stretch to see whether Ps are idle or saturated). You can also convert a trace to a pprof file and use the normal tooling (real output):

```bash
go tool trace -pprof=sync trace.out > sync.pb      # also: net, syscall, sched
go tool pprof -top sync.pb
#   34539ms 81.63%  sync.(*Mutex).Lock        <- same finding as the block profile, now from the trace
#    4884ms 11.54%  runtime.chanrecv1
```

Trace tips: capture during the problem, **short**, one pod; add custom `trace.NewTask`/`trace.WithRegion` around business operations to see them in the UI; newer Go can keep a rolling "flight recorder" buffer in memory and dump the last seconds when something goes wrong (A9, **verify**).

## D7. Comparing before and after (and healthy vs unhealthy)

```bash
go tool pprof -top -diff_base=bad_cpu.pb.gz fixed_cpu.pb.gz
```

```text
Time: 2026-12-12 08:48:16 IST
Duration: 30.27s, Total samples = 22440ms (74.14%)
Showing nodes accounting for -3130ms, 13.95% of 22440ms total
Dropped 458 nodes (cum <= 112.20ms)
Showing top 7 nodes out of 316
      flat  flat%   sum%        cum   cum%
   -2980ms 13.28% 13.28%    -2980ms 13.28%  runtime.memmove
    1370ms  6.11%  7.17%     1370ms  6.11%  internal/runtime/syscall.Syscall6
     950ms  4.23%  2.94%     1380ms  6.15%  regexp.(*Regexp).doOnePass
    -660ms  2.94%  5.88%     -660ms  2.94%  runtime.(*mspan).base (inline)
    -650ms  2.90%  8.78%     -810ms  3.61%  runtime.(*unwinder).resolveInternal
```

Negative = less CPU after the fix. `memmove` **-2,980 ms** (string concatenation gone), the scanning/marking runtime functions down. The positives (`Syscall6`, `doOnePass`) are **more work done**, not regressions: the fixed build served **8x more requests** (13,392 vs 1,723 req/s) in the same window. **Always compare under comparable load or use `-normalize`**, and always state the load alongside the diff.

Results of the five fixes on the same load generator (real numbers):

| Metric | Buggy | Fixed |
|---|---|---|
| Throughput | 1,723 req/s | **13,392 req/s** (7.8x) |
| Goroutines after load | 10,343 | **6** |
| Live heap (`HeapInuse`) after load | 381 MB | **15 MB** |
| Allocated per request (`TotalAlloc`/requests) | ~1.6 MB | **~9.5 KB** |
| GC cycles per 1,000 requests | ~39 | **~1** |
| Live heap by `/cache` | 162 MB | **4 MB** (bounded) |

Compare **a healthy pod and a sick pod** the same way: `-diff_base=healthy.pb.gz sick.pb.gz` highlights exactly what the sick one does extra.

## D8. Flame graphs and visual tools

- **`go tool pprof -http=:8081 file`** -> *View -> Flame Graph*. Width = share of samples; **the x-axis is not time** (siblings are sorted, not ordered by when they ran). Some tools draw it as a flame (root at the bottom), others as an icicle (root at the top); read them the same way. Look for **wide boxes**, not tall ones. Click to zoom; use the search box to highlight a package.
- **Remote analysis via the cluster:** `kubectl port-forward pod/X 6060:6060 &` then `go tool pprof -http=:8081 "http://localhost:6060/debug/pprof/profile?seconds=30"`.
- **Grafana/Pyroscope/Parca:** flame graph over time, "compare two time ranges" view (the UI form of `-diff_base`), per-label filtering (`endpoint="/alloc"`, `version="..."`), and links from a metrics alert to the profile at that timestamp. Best for **"what changed between yesterday and today"** after a deploy.
- **SVG for tickets:** `go tool pprof -svg cpu.pb.gz > cpu.svg` (needs Graphviz). Include the `-top` text as well; images lose detail.

## D9. Turning findings into fixes you can trust

1. **Reproduce in a benchmark** (cheap, repeatable):
   ```go
   func BenchmarkHandler(b *testing.B) { b.ReportAllocs(); for i := 0; i < b.N; i++ { handle() } }
   ```
   ```bash
   go test -bench=Handler -benchmem -count=10 -cpuprofile cpu.out ./pkg > old.txt
   # ...change code...
   go test -bench=Handler -benchmem -count=10 ./pkg > new.txt
   benchstat old.txt new.txt        # golang.org/x/perf/cmd/benchstat: statistical comparison
   ```
2. **Explain allocations** by asking the compiler: `go build -gcflags='-m -m' ./pkg 2>&1 | grep 'escapes to heap'` (what escapes and why).
3. **Fix the biggest `cum` first.** Re-profile after each change; profiles shift (the next bottleneck appears).
4. **Verify in production by diffing** the same profile type before/after on canary vs control pods, with load noted (D7).
5. **Tune the runtime only after the code is sane:**
   - GC-heavy but code can't change: raise `GOGC` (more memory, less GC CPU) and set `GOMEMLIMIT` (hard ceiling) to keep it inside the container limit.
   - Throttling: align `GOMAXPROCS` with the CPU limit (or raise the limit).
   - Goroutine explosion: cap concurrency (worker pools, semaphores `golang.org/x/sync/semaphore`).
6. **Guard with a regression check:** a benchmark in CI with `benchstat` threshold, an alert on goroutine count slope and `heap_inuse` slope, a dashboard of allocation rate per request.

### Profile-guided optimisation (PGO): feed production back into the compiler

PGO (GA since Go 1.21) uses a CPU profile to inline hot calls and devirtualise hot interface calls: typically a **few percent up to ~10%** CPU savings on real services (Go's PGO documentation cites roughly 2-14%).

```bash
# 1. collect CPU profiles from REPRESENTATIVE production pods (several pods, several times, normal load)
# 2. merge them (verified command)
go tool pprof -proto pod1.pb.gz pod2.pb.gz pod3.pb.gz > merged.pb.gz
# 3. place it as default.pgo in the MAIN package directory (commit it), then build normally;
#    -pgo=auto is the default and picks up default.pgo
cp merged.pb.gz cmd/service/default.pgo
go build ./cmd/service                          # (verified: builds with the profile)
go build -pgo=merged.pb.gz ./cmd/service       # or point at a file explicitly; -pgo=off disables
```

Rules: use **production** profiles (a benchmark profile optimises the wrong paths); refresh periodically (profiles of old code mislead; stale profiles are tolerated but give less); expect a slightly larger binary and longer builds; **measure** before and after (D9.4): do not assume.

---

# Part E. Playbooks, checklists, troubleshooting

## E1. Symptom -> profile -> what to look for -> typical fix

| Symptom | Capture | Look for | Typical fixes |
|---|---|---|---|
| High CPU / slow under load | `cpu` 30-60 s, under load; + `allocs` | `cum` sort; `mallocgc`/GC share; regexp/JSON/reflect in hot path | Hoist work out of the request path, reduce allocations, better algorithm, PGO |
| Latency spikes with **low** CPU | `block`, `mutex`, `trace` (3-5 s); check CPU throttling | Lock waits, channel waits, GC pauses, scheduler latency | Shrink critical sections, bound concurrency, fix throttling (`GOMAXPROCS`/limit) |
| Memory grows steadily | `heap` twice (T0, T1) or `heap?seconds=N`; `goroutine` count | `inuse_space` delta: who holds it; goroutine count slope | Bound caches, close/release, fix goroutine leaks, `sync.Pool` misuse |
| OOMKilled | Watchdog dump (B8) or last continuous heap profile; `GOMEMLIMIT` setting | `inuse_space`; large allocations; many small objects | Raise limit or fix retention; set `GOMEMLIMIT`; cap request/batch sizes |
| Memory fine, GC CPU high | `allocs` (`alloc_space`/`alloc_objects`), `GODEBUG=gctrace=1` | Top allocators; rate per request | Pre-size, reuse buffers, avoid boxing/`fmt`, escape-analysis fixes |
| Goroutine count climbing | `goroutine?debug=1` twice, then `debug=2` | The dominant stack; state and wait duration | Add exit paths: `ctx.Done()`, buffered channels, timeouts on I/O |
| Thread count climbing | `threadcreate`; `go_threads` metric | Blocking syscalls, cgo | Bound blocking calls, review cgo usage |
| Slow after deploy | Diff of `cpu`/`allocs` between versions (continuous profiler time-range compare) | New hot functions in the diff | Revert or fix the regression |
| Tail latency on a single pod only | Profile **that** pod and a healthy one; diff | What differs: noisy neighbour (throttle), different data, hot key | Rebalance, fix hot key, isolate |
| Startup is slow | CPU profile / trace **from process start** (programmatic, A7) | Init work, lazy loading, serial I/O | Parallelise init, defer work |

## E2. An incident runbook you can paste into the on-call doc

```
 0.  Confirm the symptom with metrics (CPU, memory, goroutines, latency, throttling). Note the time.
 1.  Pick the pod: hottest by CPU (kubectl top) or oldest (memory). Note pod, node, version label.
 2.  Capture BEFORE changing anything (collect-pprof.sh): goroutine.txt, heap, allocs, mutex, block, cpu (30 s), heap delta.
 3.  If latency/scheduling is suspected: one 3-5 s trace from that pod.
 4.  Capture the same bundle from a HEALTHY pod (or yesterday's time range in the continuous profiler).
 5.  Analyse in this order (10 minutes, not 2 hours):
       a. goroutine: total + dominant stack          (leak? 30 s)
       b. cpu -top -cum, then list/peek the top main.* function      (2 min)
       c. heap inuse (leak) and alloc (GC pressure)  (2 min)
       d. mutex/block (contention)                   (2 min)
       e. diff against the healthy pod / baseline    (2 min)
 6.  State the hypothesis with the evidence (function, line, % share) in the ticket; attach the raw .pb.gz files.
 7.  Mitigate if needed (scale out, restart the pod AFTER capture, roll back, feature-flag off).
 8.  Fix in code; prove it with a benchmark + benchstat; verify in production with a profile diff under comparable load.
 9.  Add a guard (alert on goroutine slope, memory slope, allocation rate; CI benchmark).
```

## E3. Checklists

**Enablement (per service)**
- [ ] Admin listener on a **separate port**, explicit mux, no `DefaultServeMux` import side-effect (A1-A2)
- [ ] `WriteTimeout` above the longest profile (or 0) and `ReadHeaderTimeout` set
- [ ] `SetMutexProfileFraction` and `SetBlockProfileRate` called in `main`
- [ ] pprof **labels** on request handlers (low cardinality)
- [ ] Version/commit embedded and exported as a label/tag
- [ ] `GOMEMLIMIT` set (~90% of the memory limit); `GOMAXPROCS` consistent with the CPU limit
- [ ] Admin server included in graceful shutdown
- [ ] `/debug/pprof/cmdline` not exposed

**Cluster**
- [ ] Named `admin` containerPort; **no** Service/Ingress/NodePort exposes it
- [ ] NetworkPolicy allows only the profiler namespace/pods; tested from an unauthorised pod (must fail)
- [ ] RBAC role for on-call (`pods/portforward`, optional `pods/proxy`); audited
- [ ] Mesh policy/port exclusions verified with a real scrape
- [ ] Admission policy blocks Services/Ingresses that reference the admin port
- [ ] Collector deployed; profiles arrive with `service`, `version`, `pod`, `namespace` labels
- [ ] Retention, sampling rate, storage budget decided

**Security**
- [ ] Admin port unreachable from the internet and from other namespaces (verify with a test pod)
- [ ] Bearer token or mTLS where network isolation isn't enough; token from a Secret, not in the image
- [ ] Profile storage has log-level access control
- [ ] `goroutine?debug=2` and traces handled as sensitive

## E4. Troubleshooting the profiler itself

| Symptom | Cause | Fix |
|---|---|---|
| CPU profile is empty or tiny ("Total samples = 0") | No load during the window; process mostly idle/blocked | Capture under load; for blocked time use `block`/`mutex`/`trace` |
| `mutex`/`block` profile empty | Not enabled | `SetMutexProfileFraction`/`SetBlockProfileRate` at startup (A3); only data collected *after* enabling |
| Heap profile misses recent allocations | Reflects last **completed GC** | `?gc=1`, or wait for a GC |
| `profile duration exceeds server's WriteTimeout` / connection reset at N seconds | Server `WriteTimeout` too small | Raise/0 on the admin server (A2) |
| HTTP 500: "cpu profiling already in use" | Another CPU capture in progress (human or continuous profiler) | Wait, or use a different pod |
| `kubectl port-forward` drops mid-capture | Pod restarted, idle timeout, network blip | Retry; shorter capture; use pod proxy or capture from an in-cluster debug pod |
| `connection refused` to `:6060` | Server bound to `127.0.0.1` but you are connecting via pod IP; or not started | Use port-forward (loopback OK) or bind `0.0.0.0` + NetworkPolicy |
| Works via port-forward, scraper can't connect | NetworkPolicy/mesh/loopback binding | B3; listen on pod IP |
| `go tool pprof` shows hex addresses instead of names | Profile from a different binary and tool needed the binary; or non-Go frames (cgo/eBPF) lacking symbols | Pass the matching binary: `go tool pprof ./service profile.pb.gz`; for eBPF profiles ensure build-ids/symbols are uploaded |
| `list` says "no source" / wrong lines | Source tree not found, or different commit | `-source_path`, `-trim_path`, check out the profile's version |
| Inlined functions seem to "disappear" | Compiler inlined them; pprof shows inline frames as `(inline)` in the same sample | Normal; use `-lines`; build with `-gcflags=-l` only for experiments |
| Profile shows `runtime.*` everywhere, little of your code | GC/scheduler dominates (allocation-heavy) or CPU throttling | Look at alloc profile; check throttling and `GOMAXPROCS` |
| Numbers don't match between runs | Statistical sampling; different load | Longer captures; repeat; `-normalize` for diffs |
| Total CPU samples > 100% of wall time | Multiple cores busy | Normal |
| Heap profile total ≪ container RSS | Non-heap memory: stacks, runtime structures, cgo, mmap, fragmentation, GC headroom | Compare `go_memstats_*` and RSS; consider `GOMEMLIMIT` and `debug.FreeOSMemory` experiments |
| Profiling "made it slower" | Block rate 1 on a busy service; repeated traces; goroutine debug=2 with huge counts | Lower block rate; avoid parallel captures; prefer `debug=1` |

## E5. Common mistakes (each one wastes an incident)

1. **Profiling when the system is healthy**, then drawing conclusions.
2. **Reading `flat` only** and optimising `memmove`/`mallocgc` instead of the caller.
3. **Trusting one capture** from a bursty service.
4. **Forgetting mutex/block were never enabled**, concluding "no contention".
5. **Profiling the wrong pod**, or a pod of a different version than the one in the incident.
6. **Restarting the pod first** and losing the evidence.
7. **Exposing pprof publicly** by importing it with `_` into a program that serves `DefaultServeMux`.
8. **Comparing profiles under different load** without `-normalize` or stating the load.
9. **Optimising without a benchmark**, then claiming a speed-up based on a feeling.
10. **High-cardinality labels** (user IDs) that explode profile size and backend cost.

---

# Appendix: the demo service (`profdemo`)

The complete service used for every real output in this guide. `-fixed` switches each handler to its fixed implementation. The load generator (`cmd/loadgen`), the helper package (`prof/`), the collection script (`scripts/collect-pprof.sh`), a `run.sh` that captures a bundle while under load, and the **sample profiles** (`out/bad`, `out/fixed`, `real/`) are in `profdemo-examples.tar.gz`.

```go
// profdemo: a small HTTP service with five deliberate performance bugs, and a -fixed flag that
// applies the fix for each. Profiling endpoints live on a SEPARATE admin listener.
package main

import (
	"context"
	"flag"
	"fmt"
	"log"
	"net/http"
	"net/http/pprof"
	"os"
	"os/signal"
	"regexp"
	"runtime"
	rtpprof "runtime/pprof"
	"strconv"
	"strings"
	"sync"
	"syscall"
	"time"
)

var (
	fixed     = flag.Bool("fixed", false, "apply the fix for every bug")
	appAddr   = flag.String("app", "127.0.0.1:8080", "application listen address")
	adminAddr = flag.String("admin", "127.0.0.1:6060", "admin/pprof listen address (NEVER expose publicly)")
)

// ---- bug 1: regexp compiled on every request (CPU + allocation) ----
var reFixed = regexp.MustCompile(`^[a-z]+\[(\d+)\]$`)

func cpuHandler(w http.ResponseWriter, r *http.Request) {
	n := 0
	for i := 0; i < 300; i++ {
		re := reFixed
		if !*fixed {
			re = regexp.MustCompile(`^[a-z]+\[(\d+)\]$`) // BUG: compile inside the hot path
		}
		if re.MatchString("adam[" + strconv.Itoa(i) + "]") {
			n++
		}
	}
	fmt.Fprintln(w, n)
}

// ---- bug 2: quadratic string concatenation (allocation churn / GC) ----
func allocHandler(w http.ResponseWriter, r *http.Request) {
	var out string
	if *fixed {
		var b strings.Builder
		b.Grow(8192)
		for i := 0; i < 2000; i++ {
			b.WriteString(strconv.Itoa(i))
		}
		out = b.String()
	} else {
		for i := 0; i < 2000; i++ {
			out += strconv.Itoa(i) // BUG: O(n^2) copying
		}
	}
	fmt.Fprintln(w, len(out))
}

// ---- bug 3: goroutine leak on timeout (unbuffered channel, nobody receives) ----
func leakHandler(w http.ResponseWriter, r *http.Request) {
	size := 0
	if *fixed {
		size = 1 // FIX: buffered, so the sender never blocks forever
	}
	ch := make(chan int, size)
	go func() {
		time.Sleep(5 * time.Millisecond) // slow dependency
		ch <- 42                         // BUG: blocks forever if the handler already left
	}()
	select {
	case v := <-ch:
		fmt.Fprintln(w, v)
	case <-time.After(1 * time.Millisecond):
		http.Error(w, "timeout", http.StatusGatewayTimeout)
	}
}

// ---- bug 4: unbounded cache (memory retention) ----
var (
	cacheMu sync.Mutex
	cache   = map[string][]byte{}
)

func cacheHandler(w http.ResponseWriter, r *http.Request) {
	key := r.URL.Query().Get("k")
	cacheMu.Lock()
	if *fixed && len(cache) >= 500 {
		for k := range cache { // FIX: bounded (crude eviction)
			delete(cache, k)
			break
		}
	}
	cache[key] = make([]byte, 16<<10) // BUG: never evicted when !fixed
	cacheMu.Unlock()
	fmt.Fprintln(w, "ok")
}

// ---- bug 5: lock held across slow work (mutex contention / blocking) ----
var lockMu sync.Mutex

func slowStep() { time.Sleep(2 * time.Millisecond) }

func lockHandler(w http.ResponseWriter, r *http.Request) {
	if *fixed {
		slowStep() // FIX: do the slow part outside the lock
		lockMu.Lock()
		lockMu.Unlock()
	} else {
		lockMu.Lock()
		slowStep() // BUG: critical section includes slow work
		lockMu.Unlock()
	}
	fmt.Fprintln(w, "ok")
}

// labeled tags every sample taken while the handler runs with endpoint=<name>, so a profile of the
// whole process can later be sliced per endpoint (pprof -tagfocus / -tags).
func labeled(name string, h http.HandlerFunc) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		rtpprof.Do(r.Context(), rtpprof.Labels("endpoint", name), func(ctx context.Context) {
			h(w, r.WithContext(ctx))
		})
	}
}

func main() {
	flag.Parse()
	// Contention profiles are OFF by default; turn them on deliberately.
	runtime.SetMutexProfileFraction(5)  // sample ~1/5 of contention events
	runtime.SetBlockProfileRate(10_000) // sample blocking events >= ~10us on average

	app := http.NewServeMux()
	app.HandleFunc("/cpu", labeled("cpu", cpuHandler))
	app.HandleFunc("/alloc", labeled("alloc", allocHandler))
	app.HandleFunc("/leak", labeled("leak", leakHandler))
	app.HandleFunc("/cache", labeled("cache", cacheHandler))
	app.HandleFunc("/lock", labeled("lock", lockHandler))
	app.HandleFunc("/healthz", func(w http.ResponseWriter, _ *http.Request) { fmt.Fprintln(w, "ok") })

	// Explicit admin mux: we do NOT import net/http/pprof for its side effect, so the
	// DefaultServeMux (and therefore the public listener) never gets /debug/pprof by accident.
	admin := http.NewServeMux()
	admin.HandleFunc("/debug/pprof/", pprof.Index)
	admin.HandleFunc("/debug/pprof/cmdline", pprof.Cmdline)
	admin.HandleFunc("/debug/pprof/profile", pprof.Profile)
	admin.HandleFunc("/debug/pprof/symbol", pprof.Symbol)
	admin.HandleFunc("/debug/pprof/trace", pprof.Trace)

	appSrv := &http.Server{Addr: *appAddr, Handler: app, ReadHeaderTimeout: 5 * time.Second}
	adminSrv := &http.Server{
		Addr: *adminAddr, Handler: admin, ReadHeaderTimeout: 5 * time.Second,
		// WriteTimeout must exceed the longest profile you will ask for (?seconds=N) or the
		// response is cut off. 0 = none; on an internal-only listener that is acceptable.
		WriteTimeout: 0,
	}
	go func() { log.Println("admin on", *adminAddr); log.Println(adminSrv.ListenAndServe()) }()
	go func() { log.Println("app on", *appAddr, "fixed =", *fixed); log.Println(appSrv.ListenAndServe()) }()

	sig := make(chan os.Signal, 1)
	signal.Notify(sig, syscall.SIGINT, syscall.SIGTERM)
	<-sig
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	_ = appSrv.Shutdown(ctx)
	_ = adminSrv.Shutdown(ctx)
}
```

**Reproduce everything:**

```bash
cd profdemo
go build -o /tmp/pd_server . && go build -o /tmp/pd_load ./cmd/loadgen
./run.sh bad            # starts the buggy server, applies load, captures cpu/heap/allocs/goroutine/mutex/block/trace into out/bad
./run.sh fixed          # same with -fixed
go tool pprof -top -cum out/bad/cpu.pb.gz
go tool pprof -top -diff_base=out/bad/cpu.pb.gz out/fixed/cpu.pb.gz
CGO_ENABLED=1 go test -race ./prof          # auth mux + memory watchdog tests
```

Numbers will differ slightly on your machine (the demo ran on 2 CPUs); the *shapes* (which function dominates, which stack leaks) will not.

---

## References

Only primary sources. The URLs could not be fetched from the authoring environment; confirm they resolve.

1. **The Go Blog: "Profiling Go Programs"** (go.dev/blog/pprof). The original walkthrough of CPU and heap profiles with `go tool pprof`; still the clearest introduction to reading `flat`/`cum`.
2. **Go documentation: "Diagnostics"** (go.dev/doc/diagnostics). The official map of profiling, tracing, debugging and runtime statistics, including the caveats about each profile type and overhead.
3. **Package docs: `runtime/pprof`, `net/http/pprof`, `runtime/trace`, `runtime/metrics`** (pkg.go.dev). Exact semantics of profile names, `debug` levels, `?seconds`, `MemProfileRate`, mutex/block rates, and pprof labels.
4. **pprof documentation** (github.com/google/pprof, `doc/README.md`). The complete reference for the tool used throughout Part D: flags, `-diff_base`, `-tagfocus`, the web UI and the profile format.
5. **Go documentation: "Profile-guided optimization"** (go.dev/doc/pgo). How to collect, merge and apply production CPU profiles, and what the compiler does with them.

