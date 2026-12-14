# Engineering Practices (Go)

Three guides that describe **one reference service** (`orderd`, module `eng`, ~850 lines + tests) from three angles. Everything runs: `tar xzf eng-examples.tar.gz && cd eng && CGO_ENABLED=1 go test -race ./...`.

| Guide | Question it answers | Key artifacts |
|-------|--------------------|---------------|
| [project-layout.md](project-layout.md) | Where does code go, and who may import whom? | `cmd/` + `internal/`, composition root, arch test that fails on a bad import |
| [errors-logging-config.md](errors-logging-config.md) | How do failures, log lines and settings stay consistent and safe? | `apperr` kinds, `slog` + request ids, `config` precedence/validation/`Secret` |
| [graceful-shutdown.md](graceful-shutdown.md) | How does the process stop without losing work? | `lifecycle` (ordered stop, shared deadline), drain, K8s termination race |

Read in that order; each builds on the previous. Related: `Golang/language-internals/{interfaces,generics,maps-and-slices}.md`, `kubernetes-advance.md`.

**Honesty:** Go code, tests, and the `orderd` binary were executed (Go 1.24.7, linux/amd64) and outputs are quoted as captured. Kubernetes manifests, Docker, systemd and gRPC snippets are illustrative and not executed here; version-specific points are tagged **(verify)**.
