# M3: Page management and dogfooding

Defined by [M3: Page management and dogfooding (M)](PLAN.md#m3-page-management-and-dogfooding-m) in PLAN.md. This file is a stub: the task list now, the detail when the milestone starts.

## Tasks

- [ ] `yamldoc stub`
- [ ] Stale output reporting and `--clean`
- [ ] `--dry-run` and a drift check for CI
- [ ] Warnings for a non-integer `weight` and for a missing `mkdocs-nav-weight` plugin when weights are in use
- [ ] Run it on the homelab repository next to `zensical serve`, and fix what hurts. Verify the order of folders and of pages with equal weight

## Releases and the StageX pallet

This is where the build environment decision (PLAN section 1) lands: CI and the release artifacts move onto [`stagex/pallet-go`](https://stagex.tools/packages/pallet/go), and v0.1.0 ships through GoReleaser and a Homebrew tap.

The application-build pattern follows the StageX pallet quickstart:

https://docs.stagex.tools/get-started/quickstart/

Linked rather than copied, so any change to the instructions stays true here.

The project-specific decisions are already made in [M0-skeleton-and-spikes.md](M0-skeleton-and-spikes.md) under Build environment: the `go` directive in `go.mod` stays at or below the pallet's Go, dependencies stay pure Go for a static `CGO_ENABLED=0` binary, `go.sum` is committed with a networked `go mod download` and a `--network=none` build, and the pallet is pinned by digest. What M3 still decides:

- The GoReleaser split: what builds inside the pallet Containerfile, what GoReleaser packages.
- The digest to pin, from the registry tags — they are the source of truth, not the package index.
- How the Homebrew tap consumes the release: formula from a tarball or a bottle.

Exit: as PLAN.md — the homelab docs build with no errors, the Zensical nav reads in the intended order, v0.1.0 is tagged, and releases come out of the pallet.
