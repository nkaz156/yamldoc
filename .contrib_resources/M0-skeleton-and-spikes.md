# M0: Skeleton and spikes

Defined by [M0: Skeleton and spikes (S)](PLAN.md#m0-skeleton-and-spikes-s) in PLAN.md. This file is the task list; the detail follows. M0 sets up the repo and the two spikes — it generates no documentation yet.

## Tasks

- [ ] Scaffold: `go.mod`, `cmd/yamldoc` with `version`, `.gitignore`, CI (gofmt, `go vet`, `go test -race`, build), Renovate
- [ ] `internal/diag`
- [ ] `internal/yamlx`: per-document nodes with positions, covered by a test
- [ ] `internal/scan` spike: line classification with block scalar and quote handling, covered by a test
- [ ] Golden test harness in `internal/e2e`

## Build environment

M0 uses the local toolchain (Go 1.27.4), and CI installs Go with `actions/setup-go`. No containers yet.

The eventual build environment is a StageX pallet, [stagex/pallet-go](https://stagex.tools/packages/pallet/go): a digest-pinned, fully bootstrapped, reproducible, multi-party-signed Go build image. It fits this project twice over — the toolchain behind CI and the releases can be independently rebuilt and verified, and it matches the project's own promise of byte-identical output (section 3). The release work in M3 (GoReleaser, Homebrew tap) is the natural moment to move; CI can adopt the pallet any time before that.

The registries tag pallet images by Go version and by StageX release: on both Docker Hub and Quay, `1.27.4`, `sx2026.11.1` and `latest` currently name the same image (pushed 2026-11-28, manifest list digest `sha256:eb410b1af44aa9f10188f54bf5a84935ad8d0ebc1593fca2a011f3c3716ba469`). The stagex.tools package index can lag the registries, so the tags are the source of truth for what a pallet ships.

The migration is a Containerfile, not a code change, if three rules hold from day one:

- The `go` directive in `go.mod` stays at or below the pallet's Go, and no `toolchain` directive exceeds it. The pallet sets `GOTOOLCHAIN=local`, so a newer requirement fails the build rather than downloading a toolchain. The pallet currently ships 1.27.4 — the same as the local toolchain — so the directive simply follows the local Go version; when a StageX release lags a Go release, the directive holds back instead of moving. Renovate does not bump the directive; it moves by hand, in step with the pallet. Dependencies carry the same limit — one that demands a newer Go blocks the pallet.
- Dependencies stay pure Go, so `CGO_ENABLED=0` produces a static binary and the runtime image needs no libc. All four planned libraries are.
- `go.sum` is committed, a networked step runs `go mod download`, and the build step runs with `--network=none`.

The shape, leaning on the pallet's own defaults (`GO_LDFLAGS="-w -s -buildid="`, `SOURCE_DATE_EPOCH`):

```
FROM docker.io/stagex/pallet-go@sha256:<digest> AS build
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN --network=none CGO_ENABLED=0 go build -trimpath \
    -ldflags "-X main.version=${VERSION}" \
    -o /yamldoc ./cmd/yamldoc

FROM scratch
COPY --from=build /yamldoc /yamldoc
```

Go cross-compiles inside the amd64 pallet (`GOOS`/`GOARCH`), which covers the darwin release targets without needing an arm64 pallet. The digest moves with every StageX release, so it is pinned at adoption and re-pinned on upgrades; the exact GoReleaser split — what builds inside the pallet, what GoReleaser packages — is decided in M3.

## Scaffold

- `go.mod`: module `github.com/nkaz156/yamldoc`, binary `yamldoc`, `go 1.27.4` per Build environment.
- `cmd/yamldoc`: the cobra root command and `version`, which prints the version set at build time, `dev` when unset. `var version = "dev"` in `main`, rewritten with `-ldflags "-X main.version=..."`; GoReleaser sets it at release.
- `.gitignore`: the locally built binary.
- CI: `.github/workflows/ci.yml` on GitHub Actions, `ubuntu-latest`, on push and pull request. One job with a Go matrix of the `go.mod` floor (`go-version-file: go.mod`) and `stable`: checkout, setup-go, `gofmt -l .` must print nothing, `go vet ./...`, `go test -race ./...`, `go build ./...`.
- Renovate: `renovate.json5` on `config:recommended`. The gomod manager keeps the dependencies current; the config keeps the `go` directive out of automatic bumps (the exact option is settled when the file is written).

## internal/diag

- `Pos{File string; Line, Col int}`, 1-based, lives here so scan, model and render share one position type; the model sketch in PLAN section 6 re-uses it.
- `Diagnostic{Pos, Severity, Message, Hint}`, with `Severity` of `Warning` or `Error`.
- `Collector` appends and keeps insertion order; `HasErrors()` reports whether any error is present.
- `Printer` writes the PLAN section 5 shape to an injected writer — `file:line:col: error: message`, hint lines indented two spaces — covered by a test.
- Exit codes belong to the CLI in M2; M0 ships the types.

## internal/yamlx

- The only package that imports `go.yaml.in/yaml/v4` (v4.0.0).
- A loader wrapper parses a stream document by document (`yaml.NewLoader`, `Load` until exhausted) into nodes.
- The test stays in the tree as the record of what the library does: `Line`/`Column` values for keys, nested mappings, list items and multi-document streams, and comment attachment — head and line comments reach a node only when no blank line separates them, the fact the "How comments are read" decision rests on. The test turns that decision's guess into a checked fact.
- The wrapper's surface stays small; M2 adds the key-path lookup.

## internal/scan spike

- A spike classifier answers the line-level questions: where comments start (`#` at the start of a line or after whitespace, never inside quoted or block scalars), where documents start and end (`---` and `...`, same rule), and which comment lines are markers.
- Table-driven tests named for the cases PLAN section 7 lists: markers inside block scalars, `---` inside strings, `#` inside quotes and inside plain scalars such as URLs, flow collections spanning lines, CRLF endings, a byte order mark.
- The API is throwaway — M1 re-cuts it when markers, bodies and attached YAML arrive — but the tests stay, and if the spike holds up, M1 grows it instead of rewriting it.

## Golden test harness in internal/e2e

- A case is a directory under `internal/e2e/cases/<name>/`: the inputs the current pipeline takes, plus a `want/` tree. No config file is assumed — that arrives in M2, and a case carries whatever the pipeline of the day takes.
- The pipeline reads through `io/fs` and writes through the small output interface, so a case runs on in-memory trees: the inputs load from the case directory into an `fstest.MapFS`, output files collect in memory, and the comparison walks `want/` on disk against the collected output, byte-for-byte, reporting mismatched paths with a small unified diff for text files.
- `go test ./internal/e2e -update` regenerates `want/`.
- The pipeline is injected. M0 proves the machinery with a pass-through runner and one `copy` case; M1 swaps in the real pipeline and adds the README-example case.

## Exit

`go test ./...` passes, including `go test -race ./...` in CI, and the spike tests stay in the tree as the record of what the libraries do.
