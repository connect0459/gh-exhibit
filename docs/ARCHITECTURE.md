# Architecture Overview

This document gives agents and new contributors a fast, accurate picture of gh-exhibit. Update it as the codebase evolves.

`gh-exhibit` follows onion architecture. This document describes the layers, the dependency rule between them, and the boundary conventions that keep the rule meaningful. The behavior of the tool is specified in `docs/specs/README.md`.

## 1. Project Structure

```text
gh-exhibit/
├── cmd/gh-exhibit/   # main.go: the composition root
├── internal/
│   ├── presentation/   # CLI entrypoint (cobra commands, flag parsing)
│   ├── application/    # Orchestrates domain operations; no business rules of its own
│   ├── domain/         # Entities, value objects, repository interfaces — the core
│   ├── infrastructure/ # Implements domain repository interfaces (GitHub API, filesystem)
│   └── registry/       # Wires concrete infrastructure types into abstract types
├── docs/             # ARCHITECTURE.md, specs/README.md (current behavior), todo.md
├── .github/          # CI, release workflow, issue and PR templates
└── justfile          # Developer commands
```

## 2. High-Level System Diagram

```text
presentation → application → domain ← infrastructure
```

- `domain` depends on nothing else in this project.
- `application` depends only on `domain`.
- `infrastructure` implements interfaces defined in `domain/repositories`
  (dependency inversion) — it does not export its own concrete types.
- `presentation` depends only on `application`.

No layer imports a concrete type from a layer it doesn't own. Cross-layer calls go through the abstract types defined in `domain`.

## 3. Core Components

### 3.1. Frontend

Not applicable. gh-exhibit is a command line tool distributed as a `gh` extension. The presentation layer is `internal/presentation/cli`.

### 3.2. Backend Services

#### 3.2.1. Layers

- **Name**: `presentation`, `application`, `domain`, `infrastructure`, `registry` under `internal/`
- **Description**: Responsibilities are listed in section 1. `cmd/gh-exhibit/main.go` is the composition root; `registry` builds the application services from concrete infrastructure.
- **Technologies**: Go, `go-gh`
- **Deployment**: A single binary released through GoReleaser

#### 3.2.2. Infrastructure types stay unexported

An `internal/infrastructure` implementation must not export its struct type. Only the interface it satisfies (defined in `internal/domain/repositories`) and a `New...` constructor returning that interface are exported. This keeps the concrete type substitutable and keeps callers from depending on infrastructure details the interface doesn't promise.

Wrong: the concrete type is exported, so callers can reference fields and methods the interface doesn't declare:

```go
type EvidenceRepository struct {
    client requester
    sleep  sleeper
}

func NewEvidenceRepository(opts api.ClientOptions) (*EvidenceRepository, error) {
    client, err := api.NewRESTClient(opts)
    if err != nil {
        return nil, fmt.Errorf("new REST client: %w", err)
    }
    return &EvidenceRepository{client: client, sleep: realSleep}, nil
}
```

Right: the struct is unexported, and the constructor returns the domain-layer abstract type:

```go
type evidenceRepository struct {
    client requester
    sleep  sleeper
}

// NewEvidenceRepository returns the repositories.EvidenceRepository
// abstraction, hiding the concrete implementation.
func NewEvidenceRepository(opts api.ClientOptions) (repositories.EvidenceRepository, error) {
    client, err := api.NewRESTClient(opts)
    if err != nil {
        return nil, fmt.Errorf("new REST client: %w", err)
    }
    return &evidenceRepository{client: client, sleep: realSleep}, nil
}
```

`internal/infrastructure/github` and `internal/infrastructure/persistence` follow this convention.

#### 3.2.3. Boundaries convert types, not just direction

Aligning dependency direction (inversion, coding to interfaces) is necessary but not sufficient for isolating change. An interface shaped by infrastructure concerns (a GitHub API response shape, a filesystem layout) still couples callers to that shape, whichever way the arrow points. What stops a change from propagating past a layer is a type conversion at the boundary: untrusted input (HTTP responses, file contents) is decoded into a domain type before it travels further inward, rather than merely validated and passed through unchanged. Value object constructors (e.g. in `internal/domain/valueobjects`) are where this conversion happens, so a raw string or int can't cross into domain or application code without passing through one.

## 4. Data Stores

### 4.1. Exported evidence directory

- **Name**: the directory under `--output` (default `.`)
- **Type**: Local files (Markdown, raw JSON evidence, downloaded attachments under `assets/`)
- **Purpose**: The exported files are the audit-trail record. `internal/infrastructure/persistence` writes them.
- **Key schemas**: the layout is defined in `docs/specs/README.md`.

## 5. External Integrations / APIs

- **GitHub REST API**
  - **Purpose**: Fetch an issue or pull request's discussion and search for issues and pull requests
  - **Integration method**: Library calls through `go-gh` (`github.com/cli/go-gh`), implemented in `internal/infrastructure/github`

## 6. Deployment & Infrastructure

- **Distribution**: A `gh` extension (`gh extension install connect0459/gh-exhibit`)
- **Release**: GoReleaser (`.goreleaser.yml`), triggered by a `v*` tag push through `.github/workflows/release.yml`
- **CI/CD**: GitHub Actions (`.github/workflows/ci.yml`) runs formatting, `go vet`, `golangci-lint`, build and `go test ./... -race -cover`
- **Monitoring and logging**: not applicable

## 7. Security Considerations

- **Authentication**: `go-gh` supplies `gh`'s own authentication and configuration. gh-exhibit does not handle tokens itself.
- **Untrusted input**: HTTP responses and file contents are decoded into domain value objects at the boundary (see 3.2.3).
- **Output safety**: details on sanitizing rendered content and attachment filenames are in `docs/specs/README.md`.

## 8. Development & Testing Environment

- **Local setup**: `just setup` installs the pre-commit hooks. See `CONTRIBUTING.md`.
- **Testing**: `just test` runs `go test ./... -race -cover`
- **Code quality**: `gofmt`, `go vet` and `golangci-lint`. `just verify` runs everything CI runs.

## 9. Future Considerations / Roadmap

Open design decisions and the implementation plan live in `docs/todo.md`.

## 10. Project Identification

| Item | Detail |
| --- | --- |
| **Project name** | gh-exhibit |
| **Repository** | <https://github.com/connect0459/gh-exhibit> |
| **Language** | Go |
| **Architecture** | Onion Architecture |
| **Last updated** | 2026-12-07 |
| **Maintainer** | [connect0459](https://github.com/connect0459) |

## 11. Glossary / Acronyms

| Term | Description |
| --- | --- |
| **Evidence** | The raw JSON a document was rendered from, saved next to the Markdown |
| **Value object** | An immutable domain type validated at construction |
| **Composition root** | The place that wires concrete implementations together (`cmd/gh-exhibit/main.go` with `registry`) |
| **`gh`** | GitHub's official command line tool |
| **`go-gh`** | The library that gives Go programs `gh`'s authentication and API access |
