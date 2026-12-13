# .contrib_resources

Contributor-facing plans and notes. The repo-root `README.md` is the source of truth for *what* and *why*; [PLAN.md](PLAN.md) here is the implementation plan, the *how*.

## Milestone subplans

Each milestone in PLAN.md's section 8 gets a subplan here when work on it starts, named for the milestone it details:

    M<n>-<short-name>.md

- `M<n>` is the milestone number from PLAN.md, with no zero-padding: `M5`, not `M05`. A two-digit milestone is `M10`.
- `<short-name>` is the milestone's name, lowercased with spaces turned into hyphens and trailing qualifiers like "(S)" dropped: the subplan for `M5: Linter (M)` is `M5-linter.md`.
- Keep the short name to two or three words: `M7-watch.md`, not `M7-watch-mode-rebuild-loop.md`.

A subplan carries the detail PLAN.md leaves out: task breakdowns, designs, edge cases, open questions. Every file opens with a link back to its milestone section in PLAN.md. PLAN.md's checkboxes stay the status of record, and a landed subplan remains here as a record of how the work was done.

Aim to keep a subplan under about 100 lines. Start with one file and split it only when a draft outgrows that, by adding a part number to the prefix. The part number joins with an underscore while the name keeps its hyphens, so an underscore always means hierarchy and a hyphen always means a word break:

    M<n>_<n1>-<short-name>.md

When the parts cover different topics, narrow the name to the part's topic: `M2_1-documents.md`, `M2_2-line-end-tags.md`. When a split just halves one long design, keep the milestone's name and let the number tell the parts apart: `M2_1-real-sources.md`, `M2_2-real-sources.md`. Parts do not nest: reaching for `M2_1_1` means the milestone should be re-cut, not that it needs another level. Past nine parts even lexical order breaks, with `M5_10` sorting before `M5_2`, which is one more reason to re-cut instead of splitting that far.

## Other notes

Research and notes not tied to one milestone use plain kebab-case names with no prefix, e.g. `docusaurus-output-research.md`.
