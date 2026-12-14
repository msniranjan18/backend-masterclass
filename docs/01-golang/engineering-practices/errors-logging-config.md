# Errors, Logging and Configuration in Go — One Coherent Story

> Companion code: `eng-examples.tar.gz` — packages `apperr`, `logx`, `config`, `httpapi` (module `eng`). **Captured** = real output from Go 1.24.7 (`go test -race -v`, and the real `orderd` binary). Kubernetes snippets are illustrative and not executed here **(verify)**.

These three topics are one design problem: **an error happens → who is told what, where is it recorded, and what knobs changed its behavior?** Get them to agree and on-call life improves; let them drift and you get duplicated log lines, leaked secrets, and 500s with stack traces in the body.

## Contents
- **Part 1 — Errors**: [1.1 Mental model](#11-the-mental-model) · [1.2 Wrapping: `%w` vs `%v`](#12-wrapping-w-vs-v) · [1.3 Sentinels, types, kinds](#13-sentinels-typed-errors-and-kinds) · [1.4 Our `apperr`](#14-the-apperr-package) · [1.5 Boundaries](#15-translate-at-boundaries-expose-nothing-internal) · [1.6 Log once](#16-handle-an-error-once-log-or-return-not-both) · [1.7 Tricky cases](#17-tricky-cases) · [1.8 Panics](#18-panics-and-recover)
- **Part 2 — Logging**: [2.1 slog model](#21-the-slog-model) · [2.2 Setup](#22-setup-logx) · [2.3 Context & request IDs](#23-request-scoped-attributes-via-context) · [2.4 Levels](#24-levels-a-policy-not-a-feeling) · [2.5 Fields](#25-field-conventions) · [2.6 Secrets & PII](#26-secrets-and-pii) · [2.7 Traps (captured)](#27-traps-captured) · [2.8 Cost](#28-cost-and-volume) · [2.9 Libraries](#29-libraries-and-the-standard-log-package)
- **Part 3 — Config**: [3.1 Principles](#31-principles) · [3.2 Precedence & loading](#32-precedence-and-loading) · [3.3 Validation](#33-validate-everything-at-startup-report-everything-at-once) · [3.4 Secrets](#34-secrets-as-a-type) · [3.5 Kubernetes](#35-config-in-kubernetes) · [3.6 Reload?](#36-reload-at-runtime) · [3.7 Traps](#37-config-traps)
- [Putting it together: one request's life](#putting-it-together-one-requests-life) · [Checklist & references](#checklist-and-references)

---

# Part 1 — Errors

## 1.1 The mental model

In Go an error is an **ordinary value** returned up the call stack. Three audiences consume it and need different things:

| Audience | Needs | Must NOT get |
|----------|-------|--------------|
| **Program logic** (callers) | *classification*: retry? not found? conflict? → `errors.Is/As`, a `Kind` | parsing of message text |
| **Operator** (logs) | *full detail*: operation trail, root cause, request id | nothing hidden |
| **API client** | *safe, actionable message* + stable code + request id | SQL text, hostnames, passwords, stack traces |

Design everything around separating those three. One error value, three projections.

## 1.2 Wrapping: `%w` vs `%v`

```go
good := fmt.Errorf("load user: %w", ErrNotFound)   // keeps identity
bad  := fmt.Errorf("load user: %v", ErrNotFound)   // text only
```
**Captured:**
```
%w: errors.Is=true  |  %v: errors.Is=false  | same text: "load user: not found" == "load user: not found"
== on a wrapped error: false (always use errors.Is)
```
* Identical text, different behavior: `%v` silently turns a *typed* error into a *string*, and every `errors.Is(err, ErrNotFound)` downstream returns false. Use `%w` when callers may need to inspect the cause; use `%v` deliberately when you want to **hide** the cause from the API contract (so callers can't depend on your dependency's error types).
* `==` on errors breaks as soon as anyone wraps. Always `errors.Is` / `errors.As`.
* Go ≥ 1.20: multiple `%w` in one `Errorf` and `errors.Join`:
```
two %w in one Errorf: Is(e1)=true Is(e2)=true
errors.As(*os.PathError)=true op=open path=/definitely/not/here | Is(fs.ErrNotExist)=true
```
(`errors.As` needs a **pointer to** the target type; passing a non-pointer or a type that doesn't implement `error` panics — `go vet` catches it.)

**What to put in the wrap message:** *what this layer was doing*, not what went wrong (the cause already says that). `"load user 42: %w"`, not `"failed to load user 42 because: %w"`. Style: lowercase, no trailing punctuation, no `"error:"`/`"failed to"` prefix noise — messages concatenate: `config: open /etc/app.yaml: no such file or directory`.

## 1.3 Sentinels, typed errors, and kinds

| Technique | Example | Use when | Cost |
|-----------|---------|----------|------|
| **Sentinel** | `var ErrNotFound = errors.New("not found")`; `errors.Is` | few, stable, package-level conditions (`io.EOF`, `sql.ErrNoRows`) | part of your public API forever; can't carry data |
| **Typed error** | `type ValidationError struct{ Field string }`; `errors.As` | caller needs *data* (which field, retry-after) | more API surface |
| **Opaque + behavior** | `interface{ Temporary() bool }` checked via `errors.As` | callers only need a *capability* | needs convention |
| **Kind enum** (ours) | `apperr.Kind`: Invalid/NotFound/Conflict/Unavailable/Internal | one app, many layers, need uniform HTTP/retry mapping | one small package to maintain |

For a service, the **Kind** approach scales best: handlers and retry logic switch on `KindOf(err)` instead of knowing every repo's sentinels, and adapters translate foreign errors into kinds exactly once (§1.5).

## 1.4 The `apperr` package

(~120 lines, a leaf; tested.) The core:

```go
type Error struct {
	Kind Kind   // machine-readable class
	Op   string // "order.Service.Create" — where; forms the poor man's stack trace
	Msg  string // SAFE for clients, never secrets/internals
	Err  error  // cause (hidden from clients)
}
func (e *Error) Unwrap() error { return e.Err }
```
Key helpers: `New`, `Wrap` (inherits the cause's kind), `WrapKind` (reclassifies), `KindOf`, `Ops`, `PublicMessage`, `HTTPStatus`, `Retryable`.

**Captured** — a DB driver error with a password in its text, wrapped through three layers:
```
Error():       handler: order.Repo.Get: pg.Get: pq: connection refused to 10.0.0.5:5432 password=hunter2
Ops():         [order.Repo.Get pg.Get]
KindOf:        unavailable  retryable=true  http=503
PublicMessage: "unavailable"  (driver text with the password never reaches clients)
foreign error -> kind=internal public="internal error" status=500
```
Design decisions worth stealing:
* **Zero value = `Internal`.** An error nobody classified is, by definition, a bug → 500, opaque message, error-level log, page someone.
* `PublicMessage` returns the first explicit `Msg`, but **always `"internal error"` for Internal** — a forgotten `Msg` can't leak.
* `errors.Join` keeps *all* problems; `errors.As` finds the first:
```
a: name required
b: qty must be > 0
```
* Go errors carry **no stack trace**. Options: the `Ops` trail (cheap, deliberate, what we use), a log line at the *boundary* with `slog` + `runtime/debug.Stack()` only for panics/Internal, or a third-party stack-capturing library (cost: allocation on every error creation **(measure)**).

## 1.5 Translate at boundaries, expose nothing internal

Two boundaries, one rule each:

**Inbound (library/driver → your domain):** translate foreign errors into kinds **once, in the adapter**:
```go
if errors.Is(err, sql.ErrNoRows) { return apperr.WrapKind("pg.Get", apperr.NotFound, err, "order not found") }
```
Test (captured as passing): `sql.ErrNoRows` and `fs.ErrNotExist` both become `NotFound` *and remain `errors.Is`-reachable*.

**Outbound (domain → client):** one function turns an error into a response — `httpapi.Server.fail` — and it is the only place that decides status, body, and log level. **Captured** (real handler tests):
```
create ok              -> 201 {"id":"o-1","item":"book","qty":2}
not found              -> 404 {"error":{"code":"not_found","message":"order zzz not found","request_id":"req-test-1"}}
invalid (2 problems)   -> 400 {"error":{"code":"invalid","message":"item is required; qty must be 1..1000","request_id":"req-test-1"}}
malformed json         -> 400 {"error":{"code":"invalid","message":"malformed JSON body","request_id":"req-test-1"}}
panic -> 500           -> 500 {"error":{"code":"internal","message":"internal error","request_id":"req-test-1"}}
```
and the **server-side** line for the 404 (what the operator sees, with the trail the client doesn't):
```json
{"level":"INFO","msg":"request rejected","kind":"not_found","status":404,"ops":["order.Service.Get","memrepo.Get"],"err":"order.Service.Get: memrepo.Get: order zzz not found","request_id":"req-test-1"}
```
Notes: the **unknown JSON field** `{"admin":true}` is rejected (`DisallowUnknownFields`) — mass-assignment protection; bodies are capped with `MaxBytesReader`; a 4xx is logged at **Info** (client's fault, not an alert) and a 5xx at **Error** (page-worthy); `Retry-After` is set for retryable kinds. The `request_id` in the body lets a user quote it to support and you grep one id.

## 1.6 Handle an error once: log **or** return, not both

The most common logging bug in Go services. **Captured:** *one* failure through three layers that each "helpfully" log and return:
```
ONE failure produced 3 error lines:
  level=ERROR msg="repo get failed" err="connection refused"
  level=ERROR msg="service get failed" err="repo: connection refused"
  level=ERROR msg="handler failed" err="svc: repo: connection refused"
```
Three alerts, three dashboards counting "errors", one problem. **Rule:** lower layers *return* (adding context via wrapping); the **boundary that finally handles it** (HTTP handler, worker loop, `main`) logs **once** with the full chain. "Handle" means: log, translate to a response, retry, or deliberately ignore — pick one and do it where you have the information to decide.

Corollary: don't log-and-continue silently in the middle of a function unless the failure is genuinely non-fatal *and* you want it visible (the outbox "event not queued" log in `order.Service.Create` is exactly that case — documented as a demo trade-off; the production fix is a transactional outbox).

## 1.7 Tricky cases

**`defer f.Close()` swallows write errors.** For writable resources, `Close` is where buffered data hits disk/network. **Captured:**
```
defer Close() discarded: <nil> | named-return pattern: close: no space left on device
```
```go
func write(c io.Closer) (err error) {
	defer func() { if cerr := c.Close(); err == nil { err = cerr } }() // keep first error, surface Close otherwise
	...
}
```
(For read-only files, ignoring `Close` is fine.)

**Typed-nil trap.** A function returning `error` that returns a nil *pointer* of a concrete error type produces a **non-nil** interface. **Captured:**
```
typed-nil trap: err == nil is false (must be true in correct code)
```
Rule: functions return the interface `error` and `return nil` literally; never `var e *MyErr; ...; return e`.

**Context errors.** `context.Canceled` and `context.DeadlineExceeded` are values you `errors.Is`. Distinguish them: a deadline usually means *"dependency too slow"* (retry/alert), a cancel usually means *"caller left"* (don't alert, don't retry). Go ≥ 1.20 `context.WithCancelCause` lets you say *why*:
```
deadline: Is(DeadlineExceeded)=true Is(Canceled)=false | text="query orders: context deadline exceeded"
cancel cause: ctx.Err()=context canceled  context.Cause=tenant suspended
```
**Retry classification.** Only retry errors you *know* are transient (`Unavailable`, `DeadlineExceeded` to idempotent calls, 429/503 with `Retry-After`); never retry `Invalid`/`Conflict`; always cap attempts, add jitter, and honor the context. Retrying non-idempotent writes needs idempotency keys.

**Errors from goroutines.** A goroutine's error has nowhere to go unless you route it: a channel, `errgroup` (`golang.org/x/sync`, not stdlib), or `errors.Join` under a mutex. The first error should usually cancel the rest via a shared context. `lifecycle.Run` is an example: the first failing `Start` triggers shutdown of everyone (tested: *"component http failed: listen: address already in use"*).

**Wrapping the same error twice** yields stuttering messages (`a: a: x`). Wrap at *layer* boundaries, not at every function.

**Comparing error text** (`strings.Contains(err.Error(), "not found")`) is a bug waiting for a library upgrade. Classify with `Is/As`.

**Error values vs. exceptions for control flow.** `io.EOF`-style "expected" conditions are fine as sentinels; don't use errors for flow that isn't exceptional (e.g. "cache miss" → return `(v, ok)`).

## 1.8 Panics and `recover`

* Panic = programmer error or unrecoverable invariant violation (nil map write, index out of range). Not for expected failures.
* Recover at **goroutine boundaries you own**: the HTTP middleware (`recoverer`) turns a panic into a 500 + error log with `debug.Stack()` and **keeps the process alive**; every `go func()` you spawn needs its own `defer recover()` or a panic there kills the whole process (a `recover` in `main` does not catch other goroutines).
* Re-panic `http.ErrAbortHandler` (stdlib contract).
* Converting to an error: **captured**
```
recovered panic: assignment to entry in nil map
recovered panic: runtime error: index out of range [3] with length 0
```
* **Fatal errors are not panics:** `fatal error: concurrent map writes`, out-of-memory, deadlock detection ("all goroutines are asleep") cannot be recovered (see `maps-and-slices.md`).

---

# Part 2 — Logging

## 2.1 The `slog` model

`log/slog` (stdlib since Go 1.21) separates three things:

```
 your code:  logger.InfoContext(ctx, "order created", "order_id", id, "qty", 3)
                 │ builds a slog.Record (time, level, msg, attrs)
                 ▼
 Handler  (JSON / text / your own wrapper): decides Enabled?, formats, writes to an io.Writer
```
You choose the **handler** once at startup; call sites don't change if you switch JSON ↔ text or add enrichment. Key API: `slog.New(handler)`, `logger.With(...)` (adds constant attrs), `slog.Group`, `LogAttrs` (allocation-light), `slog.SetDefault`, and the `LogValuer` interface (control how a type is logged — §2.6).

## 2.2 Setup (`logx`)

```go
func New(w io.Writer, format string, level slog.Level, service, version string) *slog.Logger {
	opts := &slog.HandlerOptions{Level: level, ReplaceAttr: redactSensitiveKeys}
	var h slog.Handler = slog.NewJSONHandler(w, opts)           // or NewTextHandler for local dev
	return slog.New(ctxHandler{h}).With("service", service, "version", version)
}
```
Choices explained:
* **stdout/stderr, not files** in containers: the platform ships and rotates logs. One writer, injected (tests pass a buffer).
* **JSON in production, text locally** — chosen by config (`ORDERD_LOG_FORMAT`). Same call sites.
* `service` and `version` on **every line** (constant attrs via `With`) — you will filter by them during an incident across a fleet.
* Level is dynamic-capable: a `slog.LevelVar` lets you flip to debug at runtime (e.g. via an admin endpoint) without restart **(pattern; not implemented here)**.

**Captured** (text handler, groups):
```
time=2026-12-14T00:26:15.008+05:30 level=INFO msg="shutdown step" service=orderd version=dev step.name=http step.took=0s
```

## 2.3 Request-scoped attributes via context

Passing a logger through every function signature is noisy; stuffing a logger in `context` is debated. The pattern used here: **put the *value* (request id) in `ctx`, and let a handler wrapper add it** whenever a `...Context(ctx, …)` method is used:

```go
func (h ctxHandler) Handle(ctx context.Context, r slog.Record) error {
	if id := RequestID(ctx); id != "" { r.AddAttrs(slog.String("request_id", id)) }
	return h.Handler.Handle(ctx, r)
}
```
**Captured:**
```json
{"level":"INFO","msg":"order created","service":"orderd","version":"v1.2.3","order_id":"o-1","qty":3,"request_id":"req-42"}
{"level":"INFO","msg":"logged without ctx","service":"orderd","version":"v1.2.3"}      <- no ctx, no request_id
```
Consequences: **use `InfoContext`/`ErrorContext` everywhere inside request paths** — a plain `log.Info` has no ctx and silently loses the id. (`sloglint`/`noctx`-style linters can enforce it **(verify)**.) The middleware sets the id from `X-Request-ID` (capped at 64 chars) or generates one, and echoes it in the response header:
```
echoed: req-test-1 | generated: 23caa69e4724d36f
```
For distributed tracing, add `trace_id`/`span_id` from your tracer's span context in the same wrapper **(OpenTelemetry integration — verify API)**.

## 2.4 Levels: a policy, not a feeling

| Level | Meaning | Who sees / reacts |
|-------|---------|-------------------|
| **ERROR** | *our* code or a dependency failed; a human might need to act; 5xx | alerts/pages; keep it rare and meaningful |
| **WARN** | degraded but handled (retry succeeded, fallback used, deprecated usage) | reviewed in aggregate |
| **INFO** | lifecycle + one line per request/job/state change | default production level |
| **DEBUG** | developer detail, high volume | off by default; enable per-incident |

Concrete policy used here: **4xx = Info** (`"request rejected"`), **5xx = Error**; client cancellations Info; shutdown steps Info; "component returned before shutdown" Warn. If *every* validation failure is ERROR, your error-rate alert becomes noise and gets muted — then it misses the real outage.

## 2.5 Field conventions

* Stable, **snake_case** keys, same meaning everywhere: `request_id`, `order_id`, `user_id`, `err`, `kind`, `status`, `dur_ms`, `component`.
* **Messages are constants** (`"order created"`), data goes in attributes. Then `msg="order created"` is greppable and countable; interpolated messages (`"order o-1 created"`) are not.
* **Durations:** `slog` JSON encodes `time.Duration` as **integer nanoseconds**. **Captured from the first version of this service:**
  ```
  {"msg":"http","method":"GET","path":"/work","status":200,"dur":1501000000}
  ```
  Nobody reads that at 3 a.m. We switched to `dur_ms` (`Milliseconds()`):
  ```
  {"msg":"http","method":"GET","path":"/work","status":200,"dur_ms":800,"request_id":"6e58d1681b5bb5ae"}
  ```
  Same trap applies to *config* dumped as JSON (`"drain_delay":300000000` in the startup line) — a known wart; if it matters, give `Config` a `LogValue()` that renders durations as strings.
* Errors under key `err` (the handler prints `err.Error()`); add `kind` and `ops` for structure (see §1.5 line).
* Don't log whole request/response bodies or large structs by default.

## 2.6 Secrets and PII

Three layers of defence, all exercised by tests:
1. **Types that cannot leak** — `config.Secret` implements `String()`, `GoString()`, `LogValue()`, `MarshalJSON()` all returning `***`. **Captured** startup line (a `Config` logged as an object, db password set to `hunter2`):
   ```
   {"msg":"config loaded","config":{"addr":":8080",...,"db_password":"***"},"pw":"***"}
   ```
   The test asserts `hunter2` appears in none of `fmt.Sprint(c)`, `%+v`, `%#v`, `json.Marshal`, or the slog output.
2. **Key-based redaction** in `ReplaceAttr` (`password`, `token`, `authorization`, `secret`) as a safety net for raw strings. **Captured:** `"password":"***"` on a line where the caller passed `"hunter2"`.
3. **Process:** never log request bodies/headers wholesale; mask emails/phones/IDs if they're PII under your regime; treat logs as a data store with retention and access control.

Also remember **error strings are log content**: the driver error in §1.4 contains `password=hunter2` — it's why `PublicMessage` never returns it to clients, and why DSNs should be built so credentials aren't part of error text **(driver-dependent: verify)**.

## 2.7 Traps (captured)

1. **Duplicate attributes.** Our first run of the real binary printed:
   ```
   "msg":"order created",...,"request_id":"84593ecf1183d1c8","request_id":"84593ecf1183d1c8"}
   ```
   Cause: the service added `request_id` manually **and** the context handler added it. `slog` does **not** de-duplicate keys; JSON consumers take the last (or choke). Fix: one source of truth (the handler); removed the manual attr.
2. **Odd arguments.** `logger.Info("x", "key")` (missing value) logs `!BADKEY=key`. `go vet` has an `slog` analyzer — run it.
3. **Logging after the process decided to exit** — `log.Fatal` calls `os.Exit(1)` and skips `defer`s (and your graceful shutdown). Use `run()` returning an exit code instead (see `project-layout.md` §5).
4. **Writing logs synchronously to a slow sink** blocks request goroutines. stdout to a pipe can block if the collector stalls; if that's a risk, use a buffered/async writer and decide what to drop **(design choice; no implementation here)**.

## 2.8 Cost and volume

* A disabled level is nearly free: check `logger.Enabled(ctx, slog.LevelDebug)` before building expensive attributes, or pass a `LogValuer` that computes lazily.
* `slog.LogAttrs(ctx, level, msg, attrs...)` avoids some allocation vs. the `...any` form **(measure on your version)**.
* Health probes (`/healthz`, `/readyz` every few seconds × replicas) are excluded from the access log in `httpapi.accessLog` — otherwise probes become most of your log volume.
* **Sampling / rate limiting** repeated errors (same message > N/s) at the handler level protects the pipeline during an outage — and the bill.
* Volume math: 1 KB/line × 500 req/s × 86 400 s ≈ 43 GB/day per service from access logs alone. Decide what you actually need (metrics for rates, logs for events, traces for latency breakdown).

## 2.9 Libraries and the standard `log` package

* **Libraries should not own logging policy.** Either accept a `*slog.Logger` (or `slog.Handler`) via options, defaulting to a discard logger, or return errors and let the app log. Never `log.Fatal`/`os.Exit` in a library.
* `slog.SetDefault(l)` also redirects the old `log` package (`log.Printf` lines go through the handler at Info) — useful so third-party code that still uses `log` lands in your JSON stream.
* Keep `logx` as the *only* place that picks handler/format/level; everything else takes a `*slog.Logger` argument (as `order.NewService(repo, events, log)` does).

---

# Part 3 — Configuration

## 3.1 Principles

1. **Config is an immutable struct built once at startup** and passed explicitly (`config.Load(...) → Config → app.Run(ctx, cfg, ...)`). No `viper.GetString` sprinkled through business code; no package-level mutable globals.
2. **Fail fast, fail loud, fail completely**: validate before binding sockets, report *every* problem in one run.
3. **Safe defaults**: the zero-config run should be safe (bounded timeouts, JSON logs, loopback-or-explicit listen) — never "disable auth" as a default.
4. **One source of truth per key**, with a documented precedence.
5. **Secrets are a different type**, never printed, ideally never in env/flags (§3.5).
6. **Units in the name or type**: `time.Duration` values, not `timeout: 30`.

## 3.2 Precedence and loading

`defaults < environment (ORDERD_*) < flags` (flags win — what an operator typed on the command line today beats the container's baked-in env). **Captured:**
```
addr=:7000 (default :8080, env :9000, flag :7000 wins)  level=debug (env)  drain=2s (env)  shutdown=10s (flag)  header=5s (default)
```
Implementation notes (`config.Load(getenv, args, usageOut)`):
* **`getenv` is injected** → tests don't mutate the process environment (which is global and breaks parallel tests).
* Uses `flag.NewFlagSet(..., ContinueOnError)` (not the global `flag.CommandLine`) so parse errors are *returned*, not `os.Exit`ed.
* Files (YAML/TOML/JSON) are an option for big structured config; the same layering applies (defaults < file < env < flags). For ≤ ~15 knobs, env+flags is enough and has no parser dependency. Whatever the source, decode into the **same typed struct**.
* Don't read env vars inside packages other than `config` — that's how undocumented knobs appear.

## 3.3 Validate everything at startup, report everything at once

Nothing is more irritating than fixing one config error, redeploying, and hitting the next. **Captured** (a deliberately bad invocation of the real binary):
```
$ ORDERD_DRAIN_DELAY=soon /tmp/orderd -log-level=loud -shutdown-timeout=1s -drain-delay=3s
configuration error:
env ORDERD_DRAIN_DELAY="soon": time: invalid duration "soon"
log-level "loud": want debug|info|warn|error
shutdown-timeout (1s) must be greater than drain-delay (3s)
exit=2
```
(Test version with four simultaneous problems:)
```
env ORDERD_DRAIN_DELAY="soon": time: invalid duration "soon"
log-format "xml": want json|text
log-level "loud": want debug|info|warn|error
read-header-timeout must be > 0 (slowloris protection)
```
Technique: collect with `errors.Join`; **don't return early on env-parse failures** — my first version did, and the test showed only one problem; fixing it was a one-line change (validate regardless, then join). Exit code **2** = usage/config error (distinct from runtime failure **1**) so supervisors and CI can tell "never going to work, don't restart-loop" from "crashed".

Cross-field rules are config's job too: `shutdown-timeout > drain-delay` encodes a *relationship* (the drain happens inside the shutdown budget — see `graceful-shutdown.md`), which no single-field default can protect.

## 3.4 Secrets as a type

`config.Secret` (string underlying type) is covered in §2.6. The design point: make the *safe* behavior the default and the *dangerous* one explicit — `c.DBPassword.Reveal()` is greppable in code review, whereas `fmt.Println(cfg)` is harmless. The test log shows the contrast: `Reveal() is explicit: "hunter2"`.

Where secrets come from, best to worst: **a mounted file or secret-manager fetch at startup** (not visible in `ps`/`/proc/<pid>/environ`/crash dumps) > environment variable > command-line flag (visible to every user via `ps`; the reference service deliberately has **no** `-db-password` flag, only the env var — that's why `DB_PASSWORD` is env-only above).

## 3.5 Config in Kubernetes
*(Illustrative; not executed here — **verify** against your cluster version.)*

```yaml
env:
  - name: ORDERD_LOG_LEVEL
    value: "info"
  - name: ORDERD_DRAIN_DELAY
    value: "5s"
  - name: ORDERD_SHUTDOWN_TIMEOUT
    value: "25s"              # must stay below terminationGracePeriodSeconds
  - name: ORDERD_DB_PASSWORD
    valueFrom: { secretKeyRef: { name: orderd-db, key: password } }
```
* **ConfigMap/Secret as env** are read **once at container start** — changing them requires a Pod restart (usually via a rollout; Helm users add a checksum annotation so the Deployment rolls). **As mounted files** they update in place eventually (symlink swap, delay of up to about a minute **(verify)**) — but only if your code re-reads them; and `subPath` mounts never update.
* Keep *derived* relationships in sync: `terminationGracePeriodSeconds ≥ preStop + drain + shutdown budget + margin` (worked through in `graceful-shutdown.md`) — a config value in one manifest that silently depends on another is the most common config bug in K8s.

## 3.6 Reload at runtime?

Default answer: **don't** — restart. Reload introduces concurrency (readers racing a writer), partial-apply states, and "which config is this replica running?" confusion. If you must (feature flags, log level, rate limits, routing tables):
* Make the reloadable part a **small separate struct** behind `atomic.Pointer[T]`; build a **new validated** value, swap atomically; readers `Load()` a consistent snapshot (copy-on-write — same pattern recommended for shared maps in `maps-and-slices.md`).
* **Validate before swapping**; keep the old on failure; log both outcomes.
* Trigger by `SIGHUP` or file watch; expose the effective version (hash) in a metric/log line.

## 3.7 Config traps

| Trap | Symptom | Fix |
|------|---------|-----|
| Empty string treated as "unset" | `ORDERD_X=` (explicitly empty) ignored, default used | decide: our `env()` treats `""` as unset — document it, or use `LookupEnv` |
| Booleans parsed loosely (`"yes"`, `"0"`) | surprise enabled flags | `strconv.ParseBool` and reject others |
| Durations as bare ints | `timeout=30` — seconds? ms? | `time.ParseDuration` ("30s") |
| Defaults duplicated in code, flags, docs | docs lie | single `Defaults()`; flag defaults come *from* the struct |
| `os.Getenv` in random packages | hidden knobs | only `config` reads env |
| Config logged raw | secrets in logs | `Secret` type + startup log of *redacted* effective config (we do: `"msg":"starting","config":{…,"db_password":"***"}`) |
| Port as `int` accepted unbounded | `-1`, `70000` | validate ranges |
| Environment differs between `go test` and prod | "works on my machine" | `Load(getenv, args)` injection; table tests |

---

## Putting it together: one request's life

Real server-side log for `POST /orders` (captured from the running binary, `service`/`version` trimmed):
```json
{"level":"INFO","msg":"order created","order_id":"o-1","qty":2,"request_id":"745458c594883e28"}
{"level":"INFO","msg":"http","method":"POST","path":"/orders","status":201,"dur_ms":0,"request_id":"745458c594883e28"}
{"level":"INFO","msg":"event published","type":"order.created","key":"o-1"}
```
and for a missing order:
```
client body : {"error":{"code":"not_found","message":"order nope not found","request_id":"fb160770587152aa"}}
server log  : {"level":"INFO","msg":"request rejected","kind":"not_found","status":404,"ops":["order.Service.Get","memrepo.Get"],"err":"order.Service.Get: memrepo.Get: order nope not found","request_id":"fb160770587152aa"}
```
The client got a stable code and an id; you get the chain and the same id; nobody got a stack trace or a password; the failure was logged **once**, at the boundary, at the level its kind deserves.

## Checklist and references

**Errors**
1. `%w` to preserve, `%v` to deliberately hide; `errors.Is/As`, never `==`/string matching.
2. Classify with a small `Kind`; zero value = Internal; translate foreign errors once in adapters.
3. Wrap with *what this layer was doing*; one wrap per layer.
4. Handle once: lower layers return, the boundary logs.
5. Client messages are explicit and safe; Internal is opaque; always return a request id.
6. `defer Close()` on writers: capture the error. Return literal `nil`. `recover` at goroutine boundaries you own.

**Logging**
7. `slog`, JSON in prod, stdout; `service`+`version` on every line.
8. `...Context(ctx)` calls in request paths; request id via handler, once.
9. Constant messages, snake_case attrs, durations in ms, 4xx=Info/5xx=Error.
10. `Secret`/`LogValuer` types + `ReplaceAttr`; don't log bodies; probes out of access logs; `go vet` runs the `slog` analyzer.

**Config**
11. One `Load(getenv, args)`; defaults < env < flags; immutable struct passed explicitly.
12. Validate everything, return all problems, exit code 2; cross-field invariants.
13. Secrets from files/secret managers; never from flags; never printed.
14. Restart to reconfigure; if you must reload, copy-on-write with validation.

**References**
1. Go blog — *Working with Errors in Go 1.13*; package docs `errors`, `fmt` (verb `%w`), `context`.
2. Go blog — *Structured Logging with slog*; package docs `log/slog` (Handler, LogValuer, HandlerOptions).
3. The Twelve-Factor App — III. Config; XI. Logs.
4. Dave Cheney — *Don't just check errors, handle them gracefully* (the "handle once" idea).
5. Companion: `project-layout.md`, `graceful-shutdown.md`.

*(URLs/titles not fetched; titles from memory — verify.)*
