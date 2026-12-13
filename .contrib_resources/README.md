# .contrib_resources

Contributor-facing plans and notes. The repo-root `README.md` is the source of truth for *what* and *why*; [PLAN.md](PLAN.md) here is the implementation plan, the *how*.

## Milestone subplans

Each milestone in PLAN.md's section 8 gets a subplan here when work on it starts, named for the milestone it details and opening with a link back to its milestone section:

    M<n>-<short-name>.md

- `M<n>` is the milestone number from PLAN.md, with no zero-padding: `M5`, not `M05`; a two-digit milestone is `M10`.
- `<short-name>` is the milestone's name, lowercased with spaces as hyphens and qualifiers like "(M)" dropped: `M5-linter.md` for `M5: Linter (M)`, kept to two or three words.

The first subplan should be linked to in `PLAN.md`, and is the milestone's task list. There should be one checkbox per task, as in PLAN.md, linking to the subplan that defines it, e.g. `- [ ] Lint rules — defined in M5_1-lint-rules.md`. Tick a milestone's boxes in PLAN.md as the matching tasks land, and leave a landed milestone's files in place as a record.

For a small milestone the task list is also the only file, with the detail inline. When the detail outgrows about 100 lines, it moves into part files named by adding a part number to the prefix with an underscore, so an underscore always means hierarchy and a hyphen always means a word break:

    M<n>_<n1>-<short-name>.md

Narrow the name to the part's topic when the parts differ (`M2_1-documents.md`), and keep the milestone's name when a split just halves one design (`M2_1-real-sources.md`). Parts do not nest, and past nine parts lexical order breaks (`M5_10` sorts before `M5_2`) — either is a sign to re-cut the milestone rather than split further.

## Other notes

Research and notes not tied to one milestone use plain kebab-case names with no prefix, e.g. `docusaurus-output-research.md`.
