# Graceful Shutdown in Go Services — From `SIGTERM` to Exit Code 0

> Companion code: `eng-examples.tar.gz` — `internal/lifecycle` (ordered stop with one shared deadline), `internal/app` (composition + component order), `internal/outbox` (drain-on-stop worker), `cmd/orderd` (signals, exit codes), plus tests. **Captured** = real output from Go 1.24.7: `go test -race` (all shutdown tests pass 3 consecutive runs) and the real `orderd` binary driven with `curl` + `kill`. Kubernetes content is explanatory/illustrative and was **not executed** (no cluster here); version-specific points carry **(verify)**.

## Contents
1. [What "graceful" means (and what can go wrong)](#1-what-graceful-means-and-what-can-go-wrong)
2. [Signals: what actually arrives](#2-signals-what-actually-arrives)
3. [The shutdown sequence](#3-the-shutdown-sequence)
4. [Implementation walk-through](#4-implementation-walk-through)
5. [Captured behavior: eight scenarios](#5-captured-behavior-eight-scenarios)
6. [Kubernetes: the race you must design for](#6-kubernetes-the-race-you-must-design-for)
7. [`http.Server.Shutdown` — what it does and doesn't](#7-httpservershutdown--what-it-does-and-doesnt)
8. [Workers, queues, streams, gRPC, databases](#8-workers-queues-streams-grpc-databases)
9. [Classic bugs](#9-classic-bugs)
10. [How to test shutdown](#10-how-to-test-shutdown)
11. [Checklist and references](#11-checklist-and-references)

---

## 1. What "graceful" means (and what can go wrong)

A process gets stopped constantly: rolling deploys, autoscaler scale-in, node drain, spot reclaim, crash-loop restarts, your own `systemctl restart`. "Graceful" = **stop taking new work, finish the work you've accepted, release what you hold, exit with a truthful status — within a time budget.**

What an ungraceful stop costs:

| Failure | User-visible effect |
|---------|--------------------|
| In-flight HTTP request killed | 502/connection reset during every deploy |
| Event accepted but not yet published (in memory) | silently lost; downstream never learns |
| Message fetched but not acked | redelivered ⇒ duplicate processing (needs idempotency) |
| Half-applied multi-step operation | corrupt or stuck state ("instance stuck in `creating`") |
| Lease/lock/leader-election not released | others wait a full TTL before taking over |
| Buffered logs/metrics/traces not flushed | the *last* seconds — the interesting ones — missing |

Two truths to hold at once: (a) you **cannot** make shutdown lossless against `SIGKILL`/power loss — so design for **at-least-once + idempotency** anyway; (b) graceful shutdown makes the *normal* case (99.9% of stops) invisible, which is what lets you deploy ten times a day.

## 2. Signals: what actually arrives

| Signal | Sent by | Meaning | Catchable? |
|--------|---------|---------|-----------|
| `SIGTERM` | Kubernetes, systemd, `docker stop`, `kill` | "please stop" — **the** production signal | yes |
| `SIGINT` | Ctrl-C | interactive stop | yes |
| `SIGKILL` | kernel OOM-killer, grace period expired, `kill -9` | die now | **no** |
| `SIGHUP` | terminal close; by convention "reload" | yours to define | yes |

```go
ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
defer stop()
go func() { <-ctx.Done(); stop() }() // after the first signal, restore default handling:
                                     // a SECOND Ctrl-C / SIGTERM terminates immediately
```
The restore-default trick matters in practice: a stuck shutdown must be killable by the human who is staring at it.

**Captured** — real binary, `-drain-delay 20s -shutdown-timeout 30s`, `SIGTERM` sent twice 0.3 s apart:
```
shutdown requested -> stopping readiness -> "not ready; draining" delay_ms=20000   (no further lines)
exit=143        # 128 + 15: killed by the default SIGTERM action on the second signal
```

**PID 1 in containers.** The process with PID 1 gets only signals it explicitly handles. Pitfalls:
* `CMD ./orderd` (shell form) runs `/bin/sh -c ./orderd`; the **shell** is PID 1 and often doesn't forward `SIGTERM` ⇒ your app never sees it ⇒ Kubernetes waits out the grace period and `SIGKILL`s. Use **exec form** `ENTRYPOINT ["/orderd"]`, or `exec ./orderd` in a wrapper script.
* A Go binary as PID 1 is fine (it handles its own signals) but doesn't reap orphaned zombie children; if you spawn subprocesses, use a tiny init (`tini`, `docker run --init`; Kubernetes: `shareProcessNamespace` or an init in the image) **(verify option names)**.

## 3. The shutdown sequence

The order is the design. Reverse of start-up, with one twist at the front:

```
SIGTERM
  │
  ▼
1. READINESS OFF     /readyz → 503. Keep the listener OPEN.      ← load balancers/endpoints notice
  │  wait DRAIN_DELAY (seconds) so the "stop sending" signal propagates
  ▼
2. STOP ACCEPTING    srv.Shutdown(ctx): close listeners, close idle conns,
  │                  wait for in-flight requests to finish        ← bounded by the shared deadline
  ▼
3. STOP PRODUCERS→CONSUMERS   background workers finish their current unit, drain queues
  ▼
4. RELEASE RESOURCES  DB pools, leases/leader lock, caches
  ▼
5. FLUSH OBSERVABILITY logs, traces, metrics (last: they record steps 1–4)
  ▼
exit 0   (non-zero if shutdown itself failed or timed out)
```
Rule: **stop the things that create work before the things that process it**, and **close dependencies after their last user**.

## 4. Implementation walk-through

### 4.1 `lifecycle.Run` — ordered stop, one deadline

```go
type Component struct {
	Name  string
	Start func(ctx context.Context) error // blocks until done; nil = nothing to run
	Stop  func(ctx context.Context) error // must honour ctx deadline; nil = nothing to stop
}
func Run(ctx context.Context, log *slog.Logger, comps []Component, stopTimeout time.Duration) error
```
Behavior (each line is tested):
* **Register in dependency order; stop runs in reverse.** `app.Run` registers `outbox → http → readiness`, so stop order is `readiness → http → outbox` (captured below).
* **Trigger:** parent `ctx` cancelled (signal) **or** any `Start` returns (an error ⇒ *whole process shuts down*, e.g. port in use; tested).
* **The stop deadline is derived from `context.WithoutCancel(ctx)`.** The signal context is *already cancelled* when shutdown begins; deriving the budget from it would give every `Stop` an instantly-expired context. (Classic bug — §9.)
* **One shared budget**, not per-component: two stuck components with a 200 ms budget took **200 ms** total, not 400 (captured). Otherwise N slow components multiply your grace period and Kubernetes `SIGKILL`s you mid-shutdown.
* Errors are **aggregated** with `errors.Join` and returned ⇒ non-zero exit code; each step logs `component` and `took_ms`.
* `Start` goroutines get a context that is *not* cancelled by the signal (so they don't stop out of order); it is cancelled only after all `Stop`s, as a last resort. After the deadline there's a 100 ms grace before reporting "still running" (my first version reported two goroutines as leaked that were milliseconds from finishing — the grace removed the false report).

### 4.2 The components (`app.Run`)

```go
comps := []lifecycle.Component{
	{Name: "outbox", Start: ob.Run, Stop: ob.Stop},       // Stop: close intake, publish backlog or give up at deadline
	{Name: "http",
		Start: func(context.Context) error { if err := srv.Serve(ln); !errors.Is(err, http.ErrServerClosed) { return err }; return nil },
		Stop:  func(ctx context.Context) error {
			err := srv.Shutdown(ctx)
			if errors.Is(err, context.DeadlineExceeded) { _ = srv.Close() } // budget gone: cut remaining connections
			return err
		}},
	{Name: "readiness", // registered LAST => stopped FIRST
		Stop: func(ctx context.Context) error { api.SetReady(false); log.Info("not ready; draining", ...); select { case <-time.After(cfg.DrainDelay): case <-ctx.Done(): }; return nil }},
}
return lifecycle.Run(ctx, log, comps, cfg.ShutdownTimeout)
```
Details that matter:
* **`net.Listen` happens before anything is "ready"** and a failure is fatal at startup — you find out about "address already in use" immediately (tested: `listen 127.0.0.1:41961: listen tcp …: bind: address already in use`), not after a half-started state.
* `ErrServerClosed` from `Serve` is the *normal* result of `Shutdown`; treating it as failure would exit 1 on every clean stop.
* Liveness (`/healthz`) always returns 200 while the process runs; **only readiness** flips. If liveness failed during drain, Kubernetes would restart you mid-shutdown.
* The `outbox` worker's `Stop` closes intake under a mutex (a late `Enqueue` returns `ErrClosed` instead of panicking on a closed channel) and then waits for the loop to publish what was already accepted — or the deadline.

### 4.3 `main` — signals in, exit code out
See `project-layout.md` §5. Exit codes: `0` clean, `1` runtime/shutdown error, `2` config error.

## 5. Captured behavior: eight scenarios

**S1 — In-flight request survives; readiness flips first** (`TestInFlightRequestFinishesAndReadinessFlips`; drain 200 ms, budget 3 s; slow request = 700 ms):
```
t+   2ms slow request (700ms) sent
t+ 102ms SIGTERM equivalent: cancel(ctx)
t+ 115ms /readyz -> 503 (listener still open: LB can observe this)
t+ 703ms slow request finished: 200
t+ 848ms Run returned: <nil>
t+ 849ms new connection after shutdown: true
```
Read it: 13 ms after the signal the service already says "not ready" **while still accepting TCP connections**; the slow request that straddled the signal completed with **200**; the process left only after the drain window *and* the in-flight work; afterwards new connections are refused. (Timeline arithmetic: signal at 102 ms + 200 ms drain ⇒ `Shutdown` begins ≈ 302 ms; the in-flight request finishes at 703 ms; `Shutdown` detects "all connections idle" by *polling with a growing interval* (starts at 1 ms, doubles, capped at 500 ms in the stdlib implementation **(verify)**), so `Run` returned ≈ 145 ms after the work was actually done. Polling granularity is a small, bounded tax on every graceful stop.)

**S2 — Stop order proven from the logs** (`TestShutdownOrderInLogs`):
```
shutdown requested
stopping readiness      stopped readiness
stopping http           stopped http
stopping outbox         stopped outbox
shutdown complete
```

**S3 — Real binary, SIGTERM during a slow request** (drain 300 ms; `/work?ms=800` in flight; trimmed to key fields):
```json
{"msg":"shutdown requested","cause":"context canceled"}
{"msg":"stopping","component":"readiness"}
{"msg":"not ready; draining","delay_ms":300}
{"msg":"stopped","component":"readiness","took_ms":300}
{"msg":"stopping","component":"http"}
{"msg":"http","method":"GET","path":"/work","status":200,"dur_ms":800}
{"msg":"stopped","component":"http","took_ms":546}
{"msg":"stopping","component":"outbox"}
{"msg":"stopped","component":"outbox","took_ms":0}
{"msg":"shutdown complete","took_ms":847,"clean":true}
{"msg":"bye"}          exit=0
```
In a separate run, during the drain window `curl /readyz` → **503** and the slow request's body arrived intact (`{"slept_ms":1500}`).

**S4 — Backlog drained before exit** (`TestOutboxBacklogDrainedBeforeExit`): 100 orders accepted, context cancelled immediately while the worker publishes ~1 event / 2 ms:
```
accepted 100 orders, cancelled immediately; events published before exit: 100 (Run err=<nil>)
```
(Without a drain-on-stop contract, ~all of those would be lost — the worker was still busy.)

**S5 — Budget exhausted ⇒ forced close, truthful error** (`/work?ms=5000`, budget 300 ms):
```
Run took 300ms with a 300ms budget
Run error: stop http: context deadline exceeded
           stop outbox: context deadline exceeded
client saw: Get "http://127.0.0.1:33323/work?ms=5000": dial tcp 127.0.0.1:33323: connect: connection refused
```
Three lessons: the process **honored the budget** (300 ms, not 5 s); the error **tells the operator** which components missed it (⇒ exit 1, alert); and note the *client's* error: not "connection reset" but **connection refused** — Go's HTTP client transparently **retries idempotent requests** (GET) on a fresh connection when a reused keep-alive connection dies, and by then the listener was closed. (A non-idempotent POST would not be retried — it would see a reset/EOF. Design clients and APIs with that in mind.) Also: the outbox "failed" here only because the shared deadline had already expired when its turn came — a reminder that **ordering decides who pays when time runs out**; put the cheapest/most important step before slow ones where you can.

**S6 — Real OS signal in-process** (`TestRealSIGTERM`: `syscall.Kill(os.Getpid(), SIGTERM)` with `signal.NotifyContext` active):
```
SIGTERM -> context cancelled (cause=context canceled) -> Run returned <nil>
```

**S7 — Startup failure is also a shutdown** (`TestStartFailureTriggersShutdown`): when `http` fails to start, previously started components are stopped properly and the failure is reported:
```
Run returned: component http failed: listen: address already in use
```

**S8 — Config prevents impossible budgets** (real binary):
```
shutdown-timeout (1s) must be greater than drain-delay (3s)      exit=2
```

## 6. Kubernetes: the race you must design for
*(Explanatory; not executed here. Verify against your cluster version.)*

When a Pod is deleted (rollout, scale-in, drain), the API server marks it `Terminating`. **Two things then proceed concurrently and independently:**

```
 t=0  Pod marked Terminating
        ├─► (A) control-plane path: EndpointSlice controller removes the Pod from Service endpoints
        │        → kube-proxy / ingress controller / cloud LB each update their rules   ← takes time, varies per component
        └─► (B) kubelet path: run preStop hook (if any)  →  send SIGTERM to PID 1
                                  ...  terminationGracePeriodSeconds (default 30s) counts from t=0  ...
                                                                  at expiry: SIGKILL
```
(A) and (B) are **not ordered**. If your app closes its listener the instant SIGTERM arrives, requests that were already routed to it (but whose routing rules haven't been updated everywhere) get *connection refused* — a burst of 5xx on every deploy even though "you handle SIGTERM". This is why step 1 of §3 exists: **flip readiness off, keep serving, wait long enough for (A) to finish propagating, then close.**

Budget arithmetic (what `config.Validate` can only partly check, since the manifest lives elsewhere):

```
terminationGracePeriodSeconds  ≥  preStop  +  DRAIN_DELAY  +  (in-flight work + worker drain)  +  margin
                          30s  ≥    0s     +     5s        +             ≤ 20s                  +   5s
```
Reference defaults: `DrainDelay=5s`, `ShutdownTimeout=25s` (the drain is *inside* this budget, as `Validate` enforces `ShutdownTimeout > DrainDelay`), grace period 30 s. If your slowest legitimate request is 60 s, raise the grace period (and think about whether a 60 s request should exist).

Illustrative manifest fragment:
```yaml
spec:
  terminationGracePeriodSeconds: 30
  containers:
  - name: orderd
    readinessProbe: { httpGet: { path: /readyz,  port: 8080 }, periodSeconds: 2, failureThreshold: 1 }
    livenessProbe:  { httpGet: { path: /healthz, port: 8080 }, periodSeconds: 10 }
    # Option 1: drain inside the app (this guide). Option 2: a preStop sleep that does the waiting
    # instead (works for apps that can't flip readiness); newer clusters have a built-in sleep action (verify version):
    # lifecycle: { preStop: { sleep: { seconds: 5 } } }
```
Related knobs: `PodDisruptionBudget` (limits how many replicas voluntary disruptions take down at once), `maxUnavailable`/`maxSurge` in rolling updates, and readiness probe `periodSeconds` (how fast Kubernetes notices *your* flip — with `periodSeconds: 10` your drain delay should exceed that, or rely on the endpoint removal triggered by Terminating rather than the probe).

**Ingress/LB specifics:** many LBs keep sending to a target until their own health check fails *N* times — add *that* time to the drain. For `Service type=LoadBalancer` with `externalTrafficPolicy: Local`, cloud LB health checks hit a node port and take a while **(provider-specific: verify)**.

**systemd:** `TimeoutStopSec=` is the analogue of the grace period; `KillMode=mixed`/`control-group` decide who gets `SIGTERM`. **Docker:** `docker stop -t N` (default 10 s!) — if your drain+shutdown is 25 s, Docker will `SIGKILL` at 10 s unless you raise it.

## 7. `http.Server.Shutdown` — what it does and doesn't

`Shutdown(ctx)`: (1) closes all listeners, (2) closes idle keep-alive connections, (3) waits for active connections to become idle, polling with increasing interval, (4) returns `ctx.Err()` if the context expires first. Consequences:

* **It does not cancel in-flight request contexts.** `r.Context()` is cancelled only when the client disconnects or the handler returns. A handler stuck on a 5-minute downstream call will block `Shutdown` until the deadline. Give handlers their own deadlines (`context.WithTimeout`), and consider a server-wide `BaseContext` you cancel *at the end of the drain* to unblock stragglers **(pattern; not implemented here)**.
* **Hijacked connections (WebSocket) and long streams (SSE, gRPC-Web) are not waited on / not closed.** Track them yourself and close them with a "going away" message; use `srv.RegisterOnShutdown(func(){ … })` to be told when `Shutdown` starts.
* **`ListenAndServe/Serve` returns `ErrServerClosed` immediately when `Shutdown` is *called*, not when it *finishes*.** If `main` returns as soon as `Serve` returns, you exit while `Shutdown` is still waiting for in-flight requests — see §9.
* Calling `Close()` after a timed-out `Shutdown` (as above) is the "now cut them off" step.
* Set `ReadHeaderTimeout` (we default to 5 s, validated `> 0`) so slow-loris clients can't pin connections; `WriteTimeout`/`IdleTimeout` according to your API. Keep-alive clients racing the close can see a reset on their *next* request on a reused connection — hence clients should retry idempotent calls (and servers should make mutating calls idempotent).

## 8. Workers, queues, streams, gRPC, databases

**Queue consumers (Kafka/SQS/RabbitMQ/NATS…).** Order: *stop fetching* → finish the message(s) in hand → **ack/commit only after processing** → close the connection/leave the consumer group. Expect that some messages will be redelivered after a crash or after `SIGKILL` — **at-least-once delivery requires idempotent handlers** (dedupe key, upsert, state-machine guards). Visibility timeouts/`max.poll.interval` must exceed your longest handler *or* the broker will give the message to someone else while you're still finishing it.

**Long tasks (e.g. IaaS "create instance" workflows).** Don't try to finish a 10-minute provisioning inside a 25-second shutdown. Persist progress as a state machine (`creating → attached_volume → booting → active`), make each step idempotent and resumable, and let the *next* replica (or the same one on restart) **reconcile**. Shutdown then only needs to reach the next safe checkpoint ("finish current step, don't start the next"). This is the same reconcile-loop idea as the controllers in `kubernetes-advance.md`.

**Leader election / leases.** Release the lease on the way out so a standby takes over immediately instead of waiting a full TTL. (In the companion `kubernetes-advance.md` experiments: graceful release handed over in ~20 ms; waiting for lease expiry took 320–350 ms with a 300 ms lease — real leases are seconds, so the gap is larger in production.) Releasing is a best-effort optimization; **correctness must still hold if you crash without releasing** (fencing tokens).

**gRPC.** `GracefulStop()` waits for all RPCs (including long streams) — it can hang forever. Pattern: start `GracefulStop` in a goroutine, wait for it or the deadline, then call `Stop()` **(grpc-go API; verify)**.

**Databases and pools.** Close *after* the last request/worker that uses them: `rows.Close()`, finish transactions (`Rollback` on context cancel), then `db.Close()`. Using the cancelled signal context for the final cleanup queries makes them fail instantly — use the shutdown context.

**Observability last.** Flush traces/metrics exporters and log buffers after everything else, so shutdown itself is visible. Our logger writes synchronously to stdout, so there's nothing to flush; with an async exporter, add it as the **first-registered** component (stopped last).

**Scheduled jobs / cron in-process:** stop the scheduler first (no new runs), wait for running jobs.

## 9. Classic bugs

| Bug | Symptom | Fix |
|-----|---------|-----|
| `main` returns when `Serve`/`ListenAndServe` returns | deploys drop in-flight requests despite "graceful" code | `Serve` returns at *start* of `Shutdown`; wait for `Shutdown` to **finish** (our `lifecycle` waits on `Stop`, not on `Start`) |
| Shutdown context derived from the *cancelled* signal ctx | `Shutdown` returns `context canceled` instantly, nothing drains | `context.WithTimeout(context.WithoutCancel(ctx), budget)` (Go ≥ 1.21) |
| `log.Fatal`/`os.Exit` inside goroutines or after `defer`s | deferred cleanup never runs | return errors; one `os.Exit` in `main` |
| Per-component timeouts that add up | total > grace period ⇒ `SIGKILL` | one shared deadline |
| Liveness probe fails during drain | Kubernetes restarts the pod mid-shutdown | liveness stays green; only readiness flips |
| Closing the listener immediately on SIGTERM | 5xx burst each deploy | readiness off → drain delay → then `Shutdown` |
| Shell-form `CMD`/wrapper script without `exec` | app never gets SIGTERM; killed at grace expiry (looks like a 30 s hang) | exec form / `exec` in script |
| Closing a channel that producers still send to | `panic: send on closed channel` at shutdown | stop producers first, or guard with mutex+flag (as `outbox.Enqueue` does) |
| Goroutines without owners | process "exits" but work is half-done; or never exits | every goroutine has a context/stop signal and is waited for (`sync.WaitGroup`/`lifecycle`) |
| Ignoring the second signal | unkillable stuck shutdown | `stop()` after first signal restores default (captured: exit 143) |
| Calling `Shutdown` twice / concurrently | confusing errors | single owner (`lifecycle`) |
| Draining longer than the probe period × failureThreshold *allows* | pod removed from service later than expected | align probe period, drain delay and grace period |
| No timeout on shutdown | hangs forever on a stuck dependency | shared budget + forced `Close()` |

## 10. How to test shutdown

1. **In-process, deterministic** (fast, in CI): start `app.Run` on `127.0.0.1:0` with `OnListen` hook, fire a slow request, `cancel()` the context, assert: readiness 503 during drain, in-flight = 200, `Run` returns nil, new connections refused. (S1.)
2. **Order from logs / hooks**: parse the structured shutdown lines (S2) — cheap regression protection for "someone reordered the components".
3. **Budget-exhaustion path**: stuck handler + tiny budget ⇒ assert `Run` took ≈ budget and returned `DeadlineExceeded`. (S5.) The *failure* path is where bugs hide.
4. **Real signals**: `syscall.Kill(os.Getpid(), syscall.SIGTERM)` with `signal.NotifyContext` active (S6) — safe because a handler is registered first.
5. **The real binary**: build, run, `curl &`, `kill -TERM`, check exit code and logs (S3, the double-signal case). Script it in CI as a smoke test.
6. **Under `-race`, repeated**: `go test -race -count=3 ./...` (our shutdown tests passed 3 consecutive runs — races in shutdown paths are timing-dependent; one green run proves little).
7. **Leak checks**: `go.uber.org/goleak` in `TestMain` flags goroutines left behind **(third-party; verify)**.
8. **In a cluster** (not done here): during a rolling restart, run a load generator (`hey`/`vegeta`/`k6`) at steady RPS and assert **zero non-2xx**; then repeat with `kubectl delete pod` and with `SIGKILL`/node-drain to see what your idempotency actually buys.
9. **Chaos**: `kill -9` mid-batch and verify recovery (the *other* half of reliability — graceful shutdown is an optimization, recovery is the guarantee).

## 11. Checklist and references

1. `signal.NotifyContext(SIGINT, SIGTERM)`; call `stop()` after the first signal so a second one kills.
2. Exec-form entrypoint; PID 1 actually receives SIGTERM.
3. Sequence: **readiness off → drain delay → `Shutdown` (bounded) → workers drain → release resources → flush observability**.
4. Register components in dependency order; stop in reverse; **one shared deadline** from `WithoutCancel`.
5. `Serve` returning `ErrServerClosed` is success; wait for `Shutdown` itself to finish.
6. Liveness ≠ readiness; only readiness flips during drain.
7. `terminationGracePeriodSeconds` > preStop + drain + in-flight + margin; validate the relationship in config.
8. Handlers have their own deadlines; track hijacked/streaming connections yourself.
9. Consumers: stop fetching, finish, ack after processing; handlers idempotent.
10. Long work = resumable state machine, not "finish before exit".
11. Exit code tells the truth (0 clean, 1 shutdown failed/timeout); log every step with duration.
12. Test the happy path **and** the timeout path **and** the double-signal path.

**References**
1. Go package docs: `os/signal` (NotifyContext), `net/http` (`Server.Shutdown`, `RegisterOnShutdown`), `context` (`WithoutCancel`, `WithCancelCause`).
2. Kubernetes docs — *Pod Lifecycle: Termination of Pods*; *Container Lifecycle Hooks*; *PodDisruptionBudget* (titles from memory — verify).
3. Kubernetes blog/docs on `EndpointSlice` propagation and the preStop `sleep` action (verify versions).
4. gRPC-Go docs: `Server.GracefulStop`/`Stop`.
5. Companion: `project-layout.md` (composition root, exit codes), `errors-logging-config.md` (config validation, logging), `kubernetes-advance.md` (controllers, leader election).

*(URLs/titles not fetched; verify before citing.)*
