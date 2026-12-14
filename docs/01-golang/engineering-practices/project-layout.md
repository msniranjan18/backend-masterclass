# Go Project Layout — Package Design That Survives Year Three

> Companion code: `eng-examples.tar.gz` (module `eng`, service `orderd`, ~850 lines + tests). Everything marked **captured** is real output from Go 1.24.7 (`go test -race`, real binary runs). Dockerfile/Makefile/Kubernetes snippets are illustrative and **not executed here** (no Docker/cluster); they carry **(verify)** where version-specific.

## Contents
1. [The one rule: layout follows dependencies](#1-the-one-rule-layout-follows-dependencies)
2. [Growth stages — don't start at stage 4](#2-growth-stages--dont-start-at-stage-4)
3. [What the toolchain enforces vs. what is folklore](#3-what-the-toolchain-enforces-vs-what-is-folklore)
4. [The reference service, package by package](#4-the-reference-service-package-by-package)
5. [Composition root and a testable `main`](#5-composition-root-and-a-testable-main)
6. [Interfaces: where they live](#6-interfaces-where-they-live)
7. [Enforce the layout with a test](#7-enforce-the-layout-with-a-test)
8. [Tricky scenarios](#8-tricky-scenarios)
9. [Layout for a multi-service IaaS monorepo](#9-layout-for-a-multi-service-iaas-monorepo)
10. [Build, version, tooling](#10-build-version-tooling)
11. [Anti-pattern gallery](#11-anti-pattern-gallery)
12. [Checklist and references](#12-checklist-and-references)

---

## 1. The one rule: layout follows dependencies

Most layout debates ("`pkg/` or not?", "`models/` folder?") miss the point. A Go package is a **unit of compilation, encapsulation, and dependency**. A good layout is one where:

1. **Dependencies point one way** (inward, toward the domain) and the compiler can reject cycles for you.
2. **Each package has one reason to change** and a name that says what it provides (`order`, `lifecycle`), not what it contains (`models`, `utils`, `common`, `helpers`).
3. **Only one place knows every concrete type** (the composition root); everything else sees small interfaces.

```
                  cmd/orderd           (main: flags, signals, exit code)
                       │
                  internal/app         (composition root: the ONLY package that imports all adapters)
            ┌──────────┼─────────────┬──────────────┐
      internal/httpapi │       internal/outbox   internal/lifecycle
   (transport adapter) │      (background worker) (start/stop ordering)
            │          ▼
            └──► internal/order  ◄── domain: types, rules, the interfaces IT needs (Repo, Events)
                       │
            internal/apperr   internal/config   internal/logx      ← leaves: import nothing of ours
```
Read the arrows as "imports". `order` (the business logic) imports no HTTP, no config, no wiring. You can test it with a fake `Repo` and never start a server. That is the whole payoff, and §7 turns it into a failing test if someone breaks it.

## 2. Growth stages — don't start at stage 4

| Stage | Shape | When it is right | Move on when… |
|-------|-------|------------------|---------------|
| 1 | `main.go` + `go.mod` | script, spike, < ~300 lines | you want to unit-test logic without `main` |
| 2 | flat `package main`, several files (`store.go`, `handler.go`) | one binary, one team, < ~3k lines | files start importing each other's globals; tests need a server |
| 3 | `cmd/<bin>/main.go` + `internal/<pkg>/…` | real service; this guide's reference | you add a 2nd binary sharing code |
| 4 | multiple binaries + shared `internal/platform` + `api/` + `deploy/` | monorepo (§9) | a piece needs independent versioning → *then* consider a second module |

Over-structuring early is as costly as under-structuring late: five packages with one 30-line file each, and an `interfaces` package that every other package imports (a hidden cycle), are the classic symptoms.

## 3. What the toolchain enforces vs. what is folklore

| Thing | Status |
|-------|--------|
| `internal/` | **Compiler-enforced.** Code under `a/b/internal/x` is importable only from within `a/b/…`. Your single strongest encapsulation tool: nothing under `internal/` can become someone's accidental public API. |
| `cmd/<name>/` | Convention, but universal; `go install ./cmd/...` and every tool expects it. |
| `testdata/` | **Tool-enforced:** the go tool ignores directories named `testdata` (and `_*`, `.*`) when expanding `./...`. |
| `vendor/` | Tool-recognised (`-mod=vendor`). |
| `pkg/` | **Folklore.** Means "importable by others", but `internal/` already says the opposite explicitly. Use it only if you really publish a library from the same repo. |
| `golang-standards/project-layout` | A popular GitHub repo — **not** an official Go standard, and the Go team has said so. The official guidance is the Go doc *"Organizing a Go module"* (go.dev/doc/modules/layout) **(verify wording)**. |
| `api/`, `deploy/`, `scripts/`, `docs/`, `test/` | Conventions for non-Go assets. Fine; keep them out of Go package directories. |

Rule of thumb: **put everything under `internal/` until someone outside the repo asks to import it.** Moving a package *out* of `internal/` later is a compatible change; moving one *in* after people depend on it is a breaking one.

## 4. The reference service, package by package

```
eng/
├── go.mod                      module eng, go 1.24
├── cmd/orderd/main.go          51 lines   flags/env -> logger -> signals -> app.Run -> exit code
└── internal/
    ├── app/        app.go      80   composition root: build adapters, register components in dependency order
    ├── order/      order.go    97   DOMAIN: Order, Service, Repo/Events interfaces, MemRepo adapter
    ├── httpapi/    httpapi.go  162  transport: routes, JSON, middleware, error->HTTP mapping
    ├── outbox/     outbox.go   67   background worker with drain-on-stop
    ├── lifecycle/  lifecycle.go 101 start components, stop in reverse with one shared deadline
    ├── apperr/     apperr.go   120  error kinds + op trail (leaf)
    ├── config/     config.go   123  defaults < env < flags, validation, Secret (leaf)
    ├── logx/       logx.go     52   slog setup, request-id in context (leaf)
    └── archtest/   arch_test.go     the dependency rules as a test
```
(Line counts are non-test lines, measured.) What each package is **responsible for**, and — as important — **forbidden from knowing**:

| Package | Owns | Must not know |
|---------|------|---------------|
| `order` | business rules, validation, the shape of `Repo`/`Events` | HTTP, config, wiring, how events are published |
| `httpapi` | decode/encode, status codes, middleware, request IDs | how `order` stores things; the outbox; startup |
| `outbox` | queue + drain contract | HTTP, domain types beyond its own `Event` |
| `lifecycle` | ordering and deadlines of start/stop | what the components do |
| `apperr` | `Kind`, wrapping helpers, public-message rule | anything else in the repo |
| `config` | parsing/validation/precedence, `Secret` | anything else in the repo |
| `app` | **everything concrete**: `net.Listen`, `http.Server`, which adapter implements which interface | business rules |

Notice `MemRepo` currently lives in `order` for brevity. In a real service the Postgres adapter would be `internal/postgres` (imports `order`, implements `order.Repo`), and `order` would keep only the interface. The direction of the import is the thing to preserve: **adapters import the domain, never the reverse.**

## 5. Composition root and a testable `main`

`main` does as little as possible, in a shape that is itself testable:

```go
func main() { os.Exit(run(os.Args[1:], os.Getenv, os.Stdout, os.Stderr)) }

func run(args []string, getenv func(string) string, stdout, stderr io.Writer) int {
	cfg, err := config.Load(getenv, args, stderr)
	if err != nil { fmt.Fprintln(stderr, "configuration error:\n"+err.Error()); return exitConfig } // 2
	log := logx.New(stdout, cfg.LogFormat, lvl, "orderd", version)
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()
	...
	if err := app.Run(ctx, cfg, log, app.Options{}); err != nil { return exitRuntime }          // 1
	return exitOK                                                                                  // 0
}
```
Why this shape:
* **`os.Exit` only in `main`.** `os.Exit` skips deferred calls; `log.Fatal` calls it. Having `run` return an int keeps all `defer`s working and lets tests call `run` directly.
* **Dependencies are parameters** (`getenv`, writers), so tests never touch real env vars or stdout.
* **Exit codes are a contract** with supervisors/CI. Captured from the real binary: bad config → `exit=2`; clean drain after SIGTERM → `exit=0`; startup/runtime failure → `1`.
* `app.Run(ctx, cfg, log, Options)` is where tests inject hooks (`OnListen` to learn the `:0` port, `Publish` to observe events) without any global.

**Why no globals and no `init()` wiring.** Package-level `var db *sql.DB` set in `init()` makes tests order-dependent and parallel-hostile, hides the dependency graph, and makes "start twice in one process" (tests!) impossible. Pass dependencies explicitly. If wiring grows painful (> ~15 constructors), consider a DI generator (e.g. `google/wire`, compile-time) **(verify project status)** — but hand-written wiring in one file is usually clearer and is what large Go codebases mostly do.

## 6. Interfaces: where they live

Go's rule of thumb: **"accept interfaces, return structs; define the interface where it is *used*."**

```go
// package order  — the CONSUMER declares what it needs, as small as possible
type Repo interface {
	Put(ctx context.Context, o Order) error
	Get(ctx context.Context, id string) (Order, error)
}
```
* `order.Service` depends on a 2-method `Repo`. Postgres, in-memory, and a test fake all satisfy it without importing `order`'s internals. (See `interfaces.md` for the mechanics.)
* **Don't** create `internal/interfaces` or `repository/interfaces.go` shared by everyone: it recreates the cycle you were avoiding and bloats interfaces to the union of everyone's needs.
* **Don't** define an interface for every struct "for mocking". Add one when there are **two real implementations** or a **test boundary** (DB, clock, network). A concrete type is fine otherwise.
* Return concrete types from constructors (`func NewService(...) *Service`); callers can narrow to an interface themselves.

## 7. Enforce the layout with a test

A layout rule that is not checked will be violated in the first rushed Friday PR. `internal/archtest` parses imports with `go/parser` and encodes the rules as data:

```go
var rules = map[string][]string{               // package -> import prefixes it MUST NOT use
	"internal/order":   {"net/http", mod + "internal/httpapi", mod + "internal/app", mod + "internal/config"},
	"internal/apperr":  {mod + "internal"},    // leaf: depends on nothing of ours
	"internal/httpapi": {mod + "internal/app", mod + "internal/outbox"},
	...
}
```
**Captured** (what the code actually imports, from the test log):
```
internal/apperr      imports (ours): []
internal/config      imports (ours): []
internal/httpapi     imports (ours): [internal/apperr internal/logx internal/order]
internal/lifecycle   imports (ours): []
internal/logx        imports (ours): []
internal/order       imports (ours): [internal/apperr internal/outbox]
internal/outbox      imports (ours): []
```
**Proving it bites:** I temporarily added `_ "net/http"` to `order.go`:
```
arch_test.go:64: internal/order must not import net/http
FAIL	eng/internal/archtest
```
and reverted. A real lesson from writing it: my first matcher used `strings.HasPrefix(p, "eng/internal/app")`, which also matched `eng/internal/apperr` — **match import paths on `/` boundaries** (`p == f || HasPrefix(p, f+"/")`). The test caught my own rule bug the first time it ran.

(Alternatives: `go-arch-lint`/`depguard` in `golangci-lint` do this declaratively **(verify names/config)**.)

## 8. Tricky scenarios

### 8.1 "I have an import cycle" — three honest fixes
`order` needs to notify; `notify` needs `order.Order` → cycle. Do **not** reach for `interfaces/`. In order of preference:
1. **Invert with a consumer-side interface** (what `order.Events` does: `order` knows only `Enqueue(outbox.Event)`; the worker imports nothing of `order`).
2. **Move the shared type down** into the lower-level package (or a tiny `event` package both import).
3. **Merge** the two packages — if they can't be used apart, they were one package.
A cycle is the compiler telling you your dependency picture is wrong, not a nuisance.

### 8.2 `utils`/`common` gravity
`common` starts with one `Min()` and ends as the package everything imports and that imports everything. It cannot be a leaf because "common" has no cohesive reason to exist. Name by capability: `apperr`, `lifecycle`, `logx`. If something is truly tiny and generic, copy it ("a little copying is better than a little dependency") or use `slices`/`maps`/`cmp` from the stdlib.

### 8.3 Stutter and naming
`order.OrderService` stutters (`order.Order` is fine: the type *is* the package's subject). Prefer `order.Service`, `httpapi.Server`, `config.Load`. Package names: short, lowercase, no underscores, no plural, no `util`. The import path's last element **is** the package name — keep them equal.

### 8.4 Where do fakes and test helpers live?
* Fakes for an interface: in the **test file** of the consumer (2-method `Repo` is 15 lines), or `internal/<pkg>test` / `internal/order/ordertest` when many packages share it (like `net/http/httptest`).
* Shared fixtures: `testdata/` (ignored by the build).
* Black-box tests: `package order_test` in the same directory — they import your package like a user does and catch accidental API gaps. (This guide's tests use `_test` packages for apperr/config/logx/httpapi.)

### 8.5 One module or many?
Default: **one `go.mod` per repo.** Multiple modules (or a `go.work` workspace) buy independent versioning at the price of dependency-skew bugs and a release dance. Split only when a component has a different release cadence or an external consumer needs to import it without pulling the rest.

### 8.6 Generated code
Put generated files next to what they serve with a `// Code generated … DO NOT EDIT.` header (linters skip them), commit them *or* regenerate in CI — pick one. Typical: `api/v1/*.proto` → `internal/gen/…`. Keep generators pinned (see §10 tools).

### 8.7 The "domain package imports its own DB driver" smell
Symptom: `order` tests need Postgres. Cause: `database/sql` and SQL strings inside the domain. Fix: adapter package (`internal/postgres`) implementing `order.Repo`; domain tests use `MemRepo`; one integration test suite runs the same contract tests against both implementations.

## 9. Layout for a multi-service IaaS monorepo
*(Design sketch; not executed.)* Control-plane + node agent, shared platform code:

```
iaas/
├── go.mod
├── api/                       # contracts: OpenAPI / proto, versioned (api/compute/v1/...)
├── cmd/
│   ├── api-server/            # REST/gRPC front door
│   ├── scheduler/             # placement
│   ├── compute-agent/         # runs on each hypervisor node (libvirt)
│   └── ctl/                   # CLI
├── internal/
│   ├── instance/              # DOMAIN: lifecycle state machine, quotas hooks   (imports no transport)
│   ├── volume/  network/  image/   # one package per bounded context
│   ├── scheduler/             # filters + weighers (pure functions, heavily unit-tested)
│   ├── agent/                 # reconcile loop; imports instance + a hypervisor interface
│   ├── hypervisor/libvirt/    # adapter implementing agent.Hypervisor (see kvm guide: domgen)
│   ├── storage/postgres/      # adapters
│   ├── platform/              # cross-cutting, LEAVES: apperr, config, logx, lifecycle, metrics, tracing
│   └── transport/{rest,grpc}/ # thin adapters per protocol
├── deploy/{helm,kustomize,systemd}/
├── migrations/                # SQL, forward-only
├── hack/ or scripts/          # dev scripts
└── docs/ adr/                 # architecture decision records
```
Rules that scale: each `cmd/*` has its own `internal/app`-style composition root (or `internal/apps/<bin>`); `platform/*` are leaves enforced by the arch test; bounded-context packages talk through interfaces/events, never by importing each other's storage; the **agent never imports the API server**, and vice versa (they share only `api/` contracts).

## 10. Build, version, tooling

```bash
go build -trimpath -ldflags "-s -w -X main.version=$(git describe --tags --always)" -o bin/orderd ./cmd/orderd
```
* `-X main.version=…` — captured: the real binary logged `"version":"1.0.0"` on every line after `-ldflags "-X main.version=1.0.0"`. `debug.ReadBuildInfo()` also exposes VCS revision with no flags **(verify fields)**.
* `-trimpath` for reproducible builds; `CGO_ENABLED=0` for static binaries (watch DNS/cgo-dependent libs).
* Pin dev tools in the module so everyone runs the same version: Go ≥ 1.24 `tool` directive (`go get -tool …`, `go tool <name>`) replaces the old `tools.go` blank-import trick **(verify)**.
* Minimal Makefile targets: `test` (`go test -race ./...`), `lint` (`golangci-lint run`), `build`, `run`, `gen`. CI = those targets, nothing more.

Container (illustrative, not built here):
```dockerfile
FROM golang:1.24 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o /out/orderd ./cmd/orderd
FROM gcr.io/distroless/static-debian12:nonroot       # (verify tag)
COPY --from=build /out/orderd /orderd
ENTRYPOINT ["/orderd"]                                # exec form: the binary is PID 1 and receives SIGTERM (see graceful-shutdown.md)
```

## 11. Anti-pattern gallery

| Anti-pattern | Why it hurts | Instead |
|--------------|--------------|---------|
| `models/`, `controllers/`, `services/`, `repositories/` at top level (layer-cake) | every feature touches 4 packages; cycles; nothing cohesive | package per capability; layers *inside* it only if needed |
| One 6,000-line `main.go` / `server.go` | untestable, merge conflicts | stage 3 |
| `utils`, `common`, `helpers`, `base` | gravity well, cycles | name by capability |
| Interface-per-struct + generated mocks everywhere | noise, brittle tests | interfaces at real seams; fakes |
| Global singletons (`var DB`, `init()` connects) | hidden deps, test pollution | constructor injection |
| `internal/` nowhere; everything exported | accidental public API | default to `internal/` |
| Config read via `os.Getenv` scattered across code | undiscoverable, untestable | one `config.Load`, pass struct |
| Domain types with `json`/`gorm`/`proto` tags for 3 different consumers | coupling to every transport | map at the adapter boundary |
| Premature microservices in separate modules | version skew | modular monolith first, split when forced |

## 12. Checklist and references

1. `cmd/` thin; `run()` returns an exit code; `os.Exit` only in `main`.
2. Everything under `internal/` by default.
3. Domain imports no transport/DB/config; adapters import the domain.
4. Interfaces declared at the consumer, small, with ≥ 2 implementations or a test seam.
5. One composition root; no globals; no `init()` wiring.
6. Leaf packages (`apperr`, `config`, `logx`, `lifecycle`) import nothing of yours — and a test says so.
7. Names describe capability; no `util`/`common`; no stutter.
8. One module unless there's a proven release-cadence reason.
9. Version stamped at build; tools pinned; CI runs `go test -race ./...`.

**References**
1. Go documentation — "Organizing a Go module" (go.dev/doc/modules/layout).
2. Go blog — *Package names*; Effective Go — "Package names", "Interfaces".
3. Go release notes 1.24 (`tool` directive in go.mod).
4. Ben Johnson — *Standard Package Layout* (the "domain at the root, adapters in subpackages" idea).
5. Companion: `errors-logging-config.md`, `graceful-shutdown.md`, `Golang/language-internals/interfaces.md`.

*(URLs/titles were not fetched; titles are from memory — verify before citing.)*
