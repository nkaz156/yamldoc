# YamlDoc implementation plan

Draft, 2026-12-12. `README.md` is the source of truth for *what* and *why*. This plan is the *how*.

The decisions in section 1 were reviewed on 2026-12-12. The boxes are there to be ticked as work lands.

## Summary

`yamldoc` is a Go CLI that turns comments in YAML files into Markdown documentation:

1. **Scan** the YAML sources for `# yamldoc:` comment blocks.
2. **Resolve** each block's namespace against the page files in an input directory. The longest namespace prefix that has a page file selects the page, and the rest of the namespace names a section on that page.
3. **Write** an output tree that mirrors the input tree. Pages gain the sections generated from comments, and every other file is copied unchanged.

The output directory is a Zensical `docs_dir` (by default `docs`). Pages keep their own `title` and `weight` front matter, the folder structure is the navigation, and Zensical's native `mkdocs-nav-weight` plugin does the ordering. YamlDoc writes no nav file.

## 1. Decisions

### Project

| Decision | Choice | Notes |
| --- | --- | --- |
| Language | Go | Local toolchain is Go 1.27.4. Module path `github.com/nkaz156/yamldoc`, binary `yamldoc`. |
| Nav | Weights in page headers, no nav file | The output folder structure mirrors the input folder structure. Ordering needs `[project.plugins.mkdocs-nav-weight]` in `zensical.toml`. |
| Plan location | `.contrib_resources/PLAN.md` | This file, out of the repo root so per-milestone subplans can live beside it. |
| Build environment | Local Go for now, a StageX `pallet-go` image for CI and releases eventually | The pallet is digest-pinned, reproducible and fully bootstrapped, which matches the project's own determinism goal. Three rules keep the move a Containerfile change: the `go` directive in `go.mod` stays at or below the pallet's Go (1.27.4 in 2026-12, matching the local toolchain), dependencies stay pure Go, `go.sum` is committed. The move lands with the release work in M3; detail in [M0-skeleton-and-spikes.md](M0-skeleton-and-spikes.md). |

### Comment syntax decisions

These six choices about the comment syntax are settled. The README describes the syntax and links here for the details; this table keeps the decisions and the reasons.

| Choice | Decision | Why |
| --- | --- | --- |
| Marker spelling | Canonical `# yamldoc: `, with the space after `#`; the config file can change the name | A namespaced marker cannot collide with ordinary comments. The scanner also takes `#yamldoc:` without the space, so a typo still parses: the linter warns on it and the formatter adds the space (M5, M6). |
| Included YAML by default | Include the attached YAML unless the marker says `noyaml` | Showing the lines being described is the common case. |
| Headings inside a body | Not allowed. It is an error that points at section names | Every heading then comes from a namespace, so the page outline, the anchors and the namespaces agree. A deeper heading is a longer name, such as `installation.nodes`. |
| Blank lines | Allowed inside a body | A blank line is the natural paragraph break. If a blank line ended the block, a blank line between the body and the YAML would silently drop the YAML from the docs. |
| Where a line-end tag's text goes | Into the section of the most recent block in the same document. With no earlier block, into an untitled group at the top of the page's generated content | A tag stays next to the block that describes the code around it. |
| How comments are read | Both. A YAML-aware line scanner finds the markers. The YAML parser validates the file and supplies key paths | Parser comment attachment is a guess (go-yaml only attaches a comment to a node when no blank line separates them) and gives start positions only. The scanner answers the line-level questions. The parser answers the structure questions. |

### Everything else the README has decided

The README settles every topic here except the Zed plugin, which it still lists as an open idea.

| Topic | Decision |
| --- | --- |
| Templating | Go `text/template`, file extension `.tpl.md`, rendered to `.md` at the same path |
| Sections without a weight | They get `default_weight`, 100 by default, so unweighted sections follow weighted ones. That is the order in the README's example, where `installation weight=10` comes before the unweighted `joining`. Ties keep first-seen order: source path, then line |
| Page order without a weight | Left to Zensical. Pages with equal weight keep Zensical's default order, which is verified during dogfooding in M3 |
| Section titles | Converted from kebab-case or snake_case to title case. `title=` overrides the title |
| Stubs | `yamldoc stub` lists every unresolved namespace with its candidate page paths and asks which one to create. CI can pass a flag to never create stubs |
| Source patterns | Globs, such as `cluster/**/*.yaml`, not regular expressions |
| Config file | `yamldoc.toml` in the working directory, next to `zensical.toml` |
| Zed plugin | Deferred. `yamldoc check` listing every broken reference with its location is the v1 answer to moving pages |

## 2. Syntax as implemented (v1)

The README describes the syntax informally. This is the precise version the code follows. Where the two differ, the difference is listed in section 1.

### Line scanning

- A `#` starts a comment only at the start of a line or after whitespace, outside quoted scalars and block scalars. A `#` line inside a `|` or `>` block is content and is never a marker.
- A line containing only `---` starts a document. A line containing only `...` ends one.

### Markers

A **marker line** is a comment line that starts with the marker, `# yamldoc: `. A **marker** is a contiguous group of marker lines, with nothing between them.

```
marker       := marker_line+
marker_line  := marker_head ":" SP text
placeholder  := marker_head ":" SP "placeholder"   ; restricted keyword, never part of a marker (see Blocks)
marker_head  := "# yamldoc" | "#yamldoc"          ; the no-space form parses, but the linter warns and the formatter fixes it
entries      := the text of every marker line, joined with single spaces
name         := segment ("." segment)*
segment      := [A-Za-z0-9_-]+
option       := "weight=" INT | "title=" quoted-string | "noyaml" | "table" | "begin"
```

`SP` is a single space and `text` is the rest of the line: the entries.

The entries can be spread over the marker lines in any order. Exactly one of them is the name and the rest are options, so a new option follows the same rule. A blank line, a plain comment, a placeholder or a line of YAML ends the group.

The scanner also accepts `#yamldoc:` without the space. A `yamldoc` comment with no colon at all, such as `# yamldoc cilium`, is a malformed marker. The missing space is a lint warning; the missing colon is an error for `build` and `check` and a warning under `watch`, where lines are half-typed. `yamldoc fmt` fixes both (M5, M6).

These two markers are the same:

```yaml
# yamldoc: stuck-namespaces weight=10 title="Stuck Namespaces"
```

```yaml
# yamldoc: stuck-namespaces
# yamldoc: weight=10
# yamldoc: title="Stuck Namespaces"
```

A quoted value may continue onto the next marker line.

There are three kinds of marker, told apart by position:

| Kind | Position | Meaning |
| --- | --- | --- |
| Document marker | A marker directly above a `---` line. In a file with no `---`, the first marker in the file | Sets the namespace that the document's blocks attach to. Its name is fully qualified. A marker above the *first* `---` is also the default for later documents that have no marker of their own. |
| Block marker | Anywhere else inside a document | Opens a block. `name` is relative to the document's namespace, or fully qualified when it starts with it (see Namespaces). `end` is reserved and closes a `begin` range. |
| Line-end tag | After YAML on a line that has content: `enabled: true # yamldoc: Enables L2 announcements` | Documents that one line. The rest of the line is its body. |

A document marker takes no options and no body. A plain comment line directly below it is an error that points to a block marker.

### Blocks

A block is a marker, its body, and the YAML attached to it:

```yaml
# yamldoc: installation                   1. marker
# yamldoc: weight=10
# The control plane is bootstrapped first. Workers  2. body
# join it later using the token below.
bootstrapToken: abc123                             3. attached YAML
```

- **Body**: every comment line after the marker that is neither a marker line nor a placeholder, up to the first content line. Each line loses its leading `#` and one space. Lines join into paragraphs, and a blank line ends a paragraph.
- **Attached YAML**: starts at the first content line after the body. It ends where the comment lines directly above the next block's marker begin, or at the end of the document. A marker inside the YAML below therefore ends the YAML of the block above, which keeps the inner marker out of the outer block's code sample. The YAML is shown with its leading indentation removed, so a block above `spec:` shows `spec:` at the left edge.
- **Placeholder**: a marker line reading exactly `# yamldoc: placeholder`, on its own line inside a body, renders the attached YAML at that spot instead of after the body, so the YAML can sit between paragraphs. It chooses only where the YAML is rendered: it never moves YAML in the source, and section and page order stay with the weights. The word is reserved and cannot name a block, and a second placeholder in a block is an error.
- **No YAML**: a block whose document ends before any content line has no attached YAML. `noyaml` leaves the YAML out on purpose.
- **Ranges**: `begin` attaches everything up to the matching `# yamldoc: end`, for ranges that are not one YAML node, such as two items in a list.

### Namespaces and headings

- A block's name is relative to the document's namespace, so the full namespace of a block is the document namespace plus the name. A name that already starts with the document's namespace is fully qualified instead: `architecture.apps.cilium` under the namespace `architecture.apps` is `architecture.apps.cilium`, not `architecture.apps.architecture.apps.cilium`. Both spellings resolve the same way, and the linter warns on the relative one so the formatter can replace it with the fully qualified spelling (M5, M6).
- The page is the longest prefix of the full namespace that has a page file. The remaining segments are the section path.
- The first segment under the page renders as a level 2 heading. Each further segment nests one level deeper, capped at level 6 with a warning.
- A section title is its last segment with `-` and `_` replaced by spaces and every word capitalized (`stuck-namespaces` becomes `Stuck Namespaces`, `worker_cert` becomes `Worker Cert`). `title=` overrides it.
- A later block with the same name appends to the same section.
- A namespace with no matching page is an error. A marker inside a document that has no namespace is an error.

### Rendering

A block renders as its headings, its body, and its YAML in a fenced code block:

````markdown
## Installation

The control plane is bootstrapped first.

```yaml
bootstrapToken: abc123
```
````

A line-end tag renders as a list item with the fully qualified key:

```markdown
- `spec.values.l2announcements.enabled: true`: Enables L2 announcement
```

## 3. Pages and output

| Input file | Output file |
| --- | --- |
| `.md` that no comment refers to | Byte-identical copy |
| `.md` that comments refer to | Original bytes, a blank line, then the generated sections |
| `.tpl.md` | Rendered to `.md` at the same path (M4). Before then, copied unchanged with a warning |
| Anything else | Byte-identical copy |

Rules:

- **Front matter is never rewritten.** YamlDoc appends content and leaves everything else as written, so hand-written pages are not reformatted. `title`, `weight` and any other keys pass through to Zensical.
- **Section order**: sections sort by weight, then by first appearance. A section's own blocks come before its child sections.
- **Only changed files are written.** Each file is written to a temporary name and renamed, so a watcher never sees a half-written page.
- **Stale files are not deleted silently.** An output file with no matching input file is reported. `--clean` removes it.
- **Output is deterministic.** The same inputs produce byte-identical output, so the output directory can be committed and checked for drift in CI.

## 4. Configuration

```toml
# yamldoc.toml
[paths]
sources = ["cluster/**/*.yaml", "cluster/**/*.yml"]  # directories, files or globs
input   = "docs-src"                                 # page files
output  = "docs"                                    # Zensical docs_dir

[sources]
extensions = [".yaml", ".yml"]
exclude    = []                                      # globs

[sections]
default_weight = 100   # weight of sections that do not set one

[syntax]
marker = "yamldoc"

[format]
line_length = 80   # marker lines over this are split between entries; an option is never split
```

`--config` points at a different file. `--source`, `--input` and `--output` override the `[paths]` table, so M1 works before the config loader exists.

## 5. CLI

```
yamldoc build     Generate once. This is the default when no subcommand is given.
yamldoc check     Report diagnostics and write nothing. For CI.
yamldoc watch     Rebuild when sources, pages or the config change.
yamldoc stub      Offer to create stub pages for unresolved namespaces.
yamldoc lint      Report comment problems: spelling, malformed markers, implicit names, overlong lines.
yamldoc fmt       Rewrite marker lines to the canonical spelling and fully qualified names.
yamldoc version
```

Exit codes: 0 on success, including when there are warnings, 1 when there are errors, and 2 for a usage or config error.

Diagnostics carry the source position and a hint:

```
cluster/ops/bootstrap.yaml:12:1: error: no page matches namespace "operations.bootstrap.talos.installation"
  the closest page is operations.bootstrap (docs-src/operations/bootstrap.md)
  hint: run `yamldoc stub` to create a page
```

## 6. Architecture

```
sources ─┐
         ├─▶ scan ──▶ resolve ──▶ render ──▶ write ──▶ output dir
pages ──┘
config ──┘
```

| Package | Responsibility |
| --- | --- |
| `cmd/yamldoc` | Entry point |
| `internal/cli` | Commands and flags |
| `internal/config` | `yamldoc.toml` loading and defaults |
| `internal/diag` | Diagnostic type, collector and printer |
| `internal/source` | Expands sources and globs into the list of YAML files |
| `internal/scan` | YAML-aware line scanner. Splits documents, classifies lines, extracts markers, bodies, attached YAML, ranges and line-end tags |
| `internal/yamlx` | The only package that imports `go.yaml.in/yaml/v4`. Parses a stream into per-document nodes and looks up the key path of a line |
| `internal/model` | Source, document, block, tag, section and page types |
| `internal/resolve` | Longest-prefix namespace resolution, section tree assembly, ordering |
| `internal/render` | Markdown output for sections, blocks and tags |
| `internal/pages` | Reads page files and templates |
| `internal/tpl` | Go template execution for `.tpl.md` (M4) |
| `internal/lint` | Comment lint rules over the scanner's output (M5) |
| `internal/fmt` | Marker-line rewrites: spelling, names, wrapping (M6) |
| `internal/watch` | File watching and rebuild loop (M7) |
| `internal/e2e` | Golden tree tests |

The pipeline reads through `io/fs` and writes through a small output interface. Tests run it on in-memory filesystems and the CLI plugs in the real one.

Core types, in outline:

```go
type Pos struct{ File   string; Line, Col int }

type Block struct {
	Pos    Pos
	Name   string   // relative to the document namespace
	Weight *int
	Title  string   // empty unless set with title=
	Flags  Flags    // NoYAML, Table
	Body   []string // markdown lines
	YAML   Range    // source lines of the attached YAML
}

type Tag struct {
	Pos   Pos
	Key   string // fully qualified, e.g. spec.values.l2announcements.enabled
	Value string
	Text  string
}

type Document struct {
	Namespace string // empty when the document is unattached
	Blocks    []*Block
	Tags      []*Tag
}

type Section struct {
	Name     string
	Title    string
	Level    int
	Weight   int
	Blocks   []*Block
	Tags     []*Tag
	Children []*Section
}
```

### Libraries

| Library | Use | Why this one |
| --- | --- | --- |
| `go.yaml.in/yaml/v4` (v4.0.0) | Parsing into nodes with `Line`, `Column` and comments, one document at a time | Maintained by the YAML organization. `gopkg.in/yaml.v3` is deprecated. v4.0.0 is the stable release, published 2026-11-04 |
| `github.com/spf13/cobra` | CLI | Standard |
| `github.com/BurntSushi/toml` | Config file | Standard |
| `github.com/fsnotify/fsnotify` | Watch mode | Standard |

v4 is new, so it is confined to `internal/yamlx`. Switching to v3 or to `goccy/go-yaml` then touches one package.

## 7. Testing

- **Golden tree tests** are the main tests. Each case is a directory with a config, sources, an input tree and a `want/` tree. A test runs the pipeline and compares the trees. `go test ./internal/e2e -update` regenerates `want/`.
- **Scanner unit tests**, driven by tables, cover the YAML that fools a naive scanner: markers inside block scalars, `---` inside strings, `#` inside quotes and inside plain scalars such as URLs, flow collections that span lines, CRLF line endings and a byte order mark.
- **Scanner fuzzing.** It never panics, and removing every line the scanner calls a comment must not change what the YAML parser produces for the file. That second check tests the scanner against a real parser instead of against my expectations.
- **Diagnostic fixtures** check the message and position of every error class.
- **CLI tests** check the exit codes.

## 8. Milestones

Each milestone ends with something that runs. Sizes are relative: S, M or L.

### M0: Skeleton and spikes (S)

Planned in [M0-skeleton-and-spikes.md](M0-skeleton-and-spikes.md).

- [ ] `go.mod`, `cmd/yamldoc` with `version`, `.gitignore`, CI (gofmt, `go vet`, `go test -race`, build), Renovate
- [ ] `internal/diag`
- [ ] `internal/yamlx`: per-document nodes with positions, covered by a test
- [ ] `internal/scan` spike: line classification with block scalar and quote handling, covered by a test
- [ ] Golden test harness in `internal/e2e`

Exit: `go test ./...` passes, and the spike tests stay in the tree as a record of what the library does.

### M1: The README example, end to end (M)

Sources come from flags, so no config loader is needed yet.

- [ ] Document markers, block markers as groups of marker lines, bodies, attached YAML, relative names with nesting
- [ ] Longest-prefix resolution, headings by depth, title case, `title=`, `weight=`, ordering
- [ ] Append generated sections to `.md` pages, copy everything else, mirror the tree

Exit: a golden test turns the README's example YAML and a stub page into the README's example output, byte for byte. A page with no comments is copied unchanged.

### M2: Real sources (L)

- [ ] Multi-document files: a marker above a later `---`, the file-level default, and the error for a document with no namespace
- [ ] Line-end tags: key paths through `internal/yamlx`, rendering, placement by section
- [ ] `begin` ranges and `noyaml`
- [ ] The placeholder: `# yamldoc: placeholder` renders the attached YAML at that point in the body
- [ ] The config file, several sources with globs, excludes
- [ ] `yamldoc check`, and a diagnostic for invalid YAML

Exit: one golden test per feature. `check` fails on every error class.

### M3: Page management and dogfooding (M)

Planned in [M3-page-management-dogfooding.md](M3-page-management-dogfooding.md).

- [ ] `yamldoc stub`
- [ ] Stale output reporting and `--clean`
- [ ] `--dry-run` and a drift check for CI
- [ ] Warnings for a non-integer `weight` and for a missing `mkdocs-nav-weight` plugin when weights are in use
- [ ] Run it on the homelab repository next to `zensical serve`, and fix what hurts. Verify the order of folders and of pages with equal weight

Exit: the homelab docs build with no errors, and the Zensical nav reads in the intended order. Tag v0.1.0. Releases use GoReleaser and a Homebrew tap.

### M4: Templated pages (M)

- [ ] `.tpl.md` pages with Go templates. The data has the page title and weight, the section tree, each block's body and YAML, and a default `Content` that matches what plain pages get
- [ ] Functions to fetch a section by name and to include a snippet
- [ ] Template errors reported with the template's line numbers

Exit: a templated page places its sections in a custom order, and a stub page moved to `.tpl.md` with the default layout produces the same output.

### M5: Linter (M)

- [ ] `yamldoc lint`: a warning for `#yamldoc:` without the space, an error for a `yamldoc` comment with no colon (`build` and `check` only — `watch`, M7, keeps it a warning so half-typed lines do not fail the loop), a warning for an implicit name that resolves, and a warning for a marker line over `line_length`
- [ ] Every diagnostic carries the position and, where there is one, the fix that `yamldoc fmt` would apply

Exit: `lint` on a fixture tree reports each rule with its position and exits 1 only when something is an error.

### M6: Formatter (M)

- [ ] `yamldoc fmt`: adds the missing space and colon, replaces implicit names with fully qualified ones, and splits marker lines over `line_length` (default 80) between entries. An option is never split, so a long `title="..."` stays whole even when the line stays over the limit
- [ ] Only marker lines are rewritten. YAML, bodies and pages are untouched
- [ ] Idempotent: formatting formatted output changes nothing

Exit: the M5 fixtures come out of `fmt` with only the warnings `fmt` cannot fix, and a second `fmt` run is a no-op.

### M7: Watch mode (S)

- [ ] `yamldoc watch`: watch sources, pages and the config. Debounce events, then run a full rebuild, because a homelab-sized tree builds in milliseconds
- [ ] Keep watching after errors. Write only changed files, by rename

Exit: a saved comment shows up in the output within a second, and Zensical picks up the change.

### M8: Snippets, tables and safety rails (M)

- [ ] Named snippets in the config (`note`, `warning` and so on), with a built-in set for Zensical and Material for MkDocs, usable in templates. The syntax for calling one from a comment body is designed here
- [ ] `table`: a mapping renders its children as a table, using each child's line comment as the description
- [ ] A warning when attached YAML contains a key named like a secret, with a configurable list of key names

The last item matters because the docs may be published while the YAML describes a real cluster.

### M9: Docusaurus output (research first)

Zensical and Docusaurus differ in front matter (`sidebar_position` and `sidebar_label`), in admonitions, and possibly in sidebars. This starts with a short investigation and a second output profile.

## 9. Risks

| Risk | Response |
| --- | --- |
| The scanner misreads unusual YAML | Fuzz it against the parser (section 7). It only has to answer where comments and document boundaries are |
| `go.yaml.in/yaml/v4` is one month old | Confine it to `internal/yamlx` |
| Zensical is pre-1.0 and its nav behavior changes | Depend on two things only: front matter `weight` and the folder structure |
| The comment syntax changes once you write real docs with it | Golden tests make every change to the output visible, and the marker name is configurable |

## 10. Not in v0.1

- Explicit nav export or Docusaurus sidebars
- A Zed plugin or a rename command for moved pages
- Incremental or cached builds

## Sources

External behavior was checked against these pages on 2026-12-12:

- [Zensical: Navigation](https://zensical.org/docs/setup/navigation/). Zensical builds the nav from the folder structure unless `[project] nav` is set.
- [Zensical: MkDocs plugins](https://zensical.org/docs/compatibility/mkdocs/plugins/). The native `mkdocs-nav-weight` plugin orders pages by front matter and has been supported since 0.0.69.
- [go-yaml v4](https://pkg.go.dev/go.yaml.in/yaml/v4). `Node` carries `Line`, `Column` and comments, and `NewLoader` yields one document at a time.
