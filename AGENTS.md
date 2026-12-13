# AGENTS.md

YamlDoc: a Go CLI that turns `# yamldoc:` comments in YAML files into Markdown documentation. There is no code yet; the repo is currently plans and specs.

## Where to look

- `README.md` — source of truth for *what* and *why*: goals, the page model, comment syntax, nav and weights.
- `.contrib_resources/PLAN.md` — the implementation plan, the *how*: settled decisions (section 1), the precise syntax the code must follow (section 2), and milestones with checkboxes (section 8). Tick a box in PLAN.md as its task lands.
- `.contrib_resources/README.md` — conventions for contributor files: milestone subplan naming (`M5-linter.md`, parts like `M2_1-documents.md`) and unprefixed kebab-case research notes.
- `.contrib_resources/M*.md` — per-milestone subplans and design details, linked from their milestone sections in PLAN.md.

When adding or changing plans, follow the naming rules in `.contrib_resources/README.md` and keep README vs PLAN split: behavior and rationale go in the README, implementation detail in PLAN.md or a subplan.
