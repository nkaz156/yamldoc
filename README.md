# YamlDoc
This is a CLI tool to generate markdown documentation from YAML files. I'm writing it because currently nothing like this exists, and I want a way to document my kubernetes homelab. It's roughly inspired by doxygen and tailored to output zensical or docusaurus ready markdown (docusaurus compatibility is a roadmap item).

## Why?
Good software documentation is so nice, and writing it is one of my favorite ways to learn about what I'm doing. If I can clearly explain why I'm doing something and how I'm doing it, it has a place in my code; if not, I need to learn more about it. In making the decision to build my homelab on K8s, and Talos specifically, I chose declarative solutions wherever I could, but I couldn't find a way to do this for documentation.

## Goals:
- Parse YAML comments to describe what that YAML does
- Manage Markdown pages as manually or automatically as the user wants.
  - Basic markdown pages: Static Markdown pages whose content YamlDoc never modifies. Can still contain a header (the YAML block between `---` lines at the top of the file) with an ordering weight.
  - Templated pages: Markdown pages using a templating engine to dynamically configure page content based off of YAML comments. Open: the templating engine (probably Go templates) and the file extension (`.tpl.md`?).
  - Fully auto-generated pages: pages generated entirely from YAML comments. They still get a page file, but it can be just a stub.
- All three types can appear side-by-side in the generated docs directory
- Nav maintained by YamlDoc as an explicit nav, generated from the page files - ordering by weight, where lower is closer to the top/left
- Allow arbitrary docs engine specific markdown - e.g. notices, warnings, etc., configured under custom names in a `.toml` config file
- Development mode, which refreshes the generated markdown based off of changes to the input (comments or templates). To accompany zensical/docusaurus preview server.

## Pages:
Every page on the site has its own Markdown file in the input directory, even if it's just a stub or only has a header. A page exists because its file exists, so two pages can't end up with the same name the way names defined only in comments could.
- Namespace: a page's path with `.` in place of `/`, e.g. `operations/bootstrap/talos.md` is `operations.bootstrap.talos`. YAML comments use namespaces to say which page and section they belong to.
- Header: the page's title and weight live here and nowhere else.
- Page weight (optional): where the page sits in the nav. If left blank, pages are sorted alphabetically. Open: by file name or by title.
- Generated content: sections generated from YAML comments go after any hand-written content on the page. On templated pages, the template selects where they go.
- Stubs: YamlDoc can offer to create a stub when a comment points at a page that doesn't exist yet. It shouldn't do so silently, because a page that was moved would be recreated at its old path. It also must not create pages for section headings, so there needs to be a way to choose which part of a namespace gets a file. Open.
- Moving a page: the namespaces in the YAML comments that point at it need updating, and YamlDoc can list every broken reference. Open idea: a Zed plugin to automate refactors like this, or an existing tool that already does it.

## Comment structure:
### Namespaces:
A YAML comment attaches to a page or a section by namespace. The page is the longest prefix of the namespace that has a page file, and the rest of the namespace names a section on that page.
- `operations.bootstrap.talos` is the page `operations/bootstrap/talos.md`.
- `operations.bootstrap.talos.installation` is the section `installation` on that page.
- The part of the namespace below the page sets the heading level in the rendered output: `installation` renders as a level 2 heading, and each further segment nests one level deeper.
- `talos` can be a section and a page at the same time: it's a section when a comment adds it to the page `operations.bootstrap`, and a page when `operations/bootstrap/talos.md` exists.
### Per yaml document:
A yaml document is the part of a file between `---` markers, or the whole file if there are none. A comment placed above the first `---` applies to every document in the file, and a document's own comment can override it for any key it repeats.
- Required:
  - namespace: what this document's comments attach to, e.g. `operations.bootstrap.talos`
### Per section:
Can be on one or as many lines as needed
- section title
- namespace: the section's namespace, e.g. `operations.bootstrap.talos.installation`
- section weight (optional): determines where on the page this appears. Manual inclusion via templates might be better for flow but I want this in there for full laziness. Open: how sections without a weight are ordered.
- body

## Nav and weights
This is intended to eliminate the need to manually configure zensical navigation to get a well-flowing site.
YamlDoc maintains an explicit nav, generated from the page files: folders become sections, page files become pages, and the weight in each page's header sets the order. Zensical `mkdocs-nav-weight` plugin is a native rewrite of [shu307/mkdocs-nav-weight](https://github.com/shu307/mkdocs-nav-weight); it handles page weights, while namespace-level comments determine the order in which auto-generated sections appear on the page.
### Example:
For my kubernetes cluster documentation site, I have a top/horizontal nav bar which delineates pages that relate to cluster architecture (e.g. apps, cluster config, anything GitOps or IaC) and another relating to operations (Bootstrap tasks, clearing stuck namespaces, etc.). Each has a sidebar made up of pages and folders containing topics grouped by similarity.

In the input directory, that layout is the folder structure of the page files:

```
docs-src/
  index.md
  architecture/
    apps.md
    cluster-config.md
  operations/
    bootstrap/
      talos.md              stub: header only, content generated from comments
    stuck-namespaces.md     hand-written, no comments point at it
```

If I want to include information on how I bootstrap talos (defined in `topf.yaml`, I can just make a comment in `topf.yaml` explaining the process)

## Directory structure:
- Source directory: the YAML directory to scour for comments. String or list of strings, which can be a path or a regex.
- Input directory: where the page files live, including stubs. Configurable in the toml file
- Output directory: Where the generated markdown goes, with the same folder structure as the input directory

## Comment syntax
A marker line opens a block, the consecutive `#` lines after it are the body (arbitrary markdown), and the block ends when the comments do.

```yaml
#yamldoc: operations.bootstrap.talos
---
#yamldoc: installation weight=10
# The control plane is bootstrapped first. Workers
# join it later using the token below.
bootstrapToken: abc123
#yamldoc: joining
# Workers wait for this certificate before they join.
workerCert: def456
```

This renders on the `operations/bootstrap/talos` page as:

````markdown
## Installation

The control plane is bootstrapped first. Workers join it later using the token below.

```yaml
bootstrapToken: abc123
```

## Joining

Workers wait for this certificate before they join.

```yaml
workerCert: def456
```
````

- Scope: a marker directly above `---` sets what the document after it attaches to. Above the first `---`, it applies to every document in the file.
- Section name: `installation` is relative to that namespace. The section title comes from the last part of the name, and each further part nests one heading level deeper, so `installation.nodes` becomes a level 3 heading. A later block with the same name appends to the same section.
- Attached YAML: a block attaches to the YAML directly below it. A block above `name:` includes one pair, and a block above `spec:` includes everything under it. A placeholder on its own line in the body moves that YAML earlier or between paragraphs.
- Line-end tags: 
  ```yaml
  spec:
    values:
      l2announcements:
        enabled: true #yamldoc: Enables L2 announcement
  ```
  `enabled: true #yamldoc: Enables L2 announcements` documents that one pair, with the rest of the line as its body. In the docs the key is fully qualified, e.g. `spec.values.l2announcements.enabled: true` rather than `enabled: true`.
- Start/end markers: for a range that doesn't line up with one YAML node, such as two items in a list.
- Table output: a marker above a mapping could render its children as a table, using each child's line comment as the description.

### Open choices
| Choice | Options | Notes |
| --- | --- | --- |
| Marker spelling | `#yamldoc: ` on marker lines and a trailing `#yamldoc: ` on a YAML line, or something shorter | What the examples use is a placeholder |
| Included YAML by default | Include the YAML below each block unless the marker says otherwise, or include it only where a placeholder is present | Leaning toward include by default, since showing the line being described is the common case. The example above assumes it |
| Headings inside a body | Pass them through as written, or require every heading to come from a section name | Requiring names keeps the page outline consistent with the namespaces |
| Blank lines | End a block at a blank line, or allow blank lines inside a block | If a blank line ends the block, a paragraph break needs a bare `#` line |
| Where a line-end tag's text goes | The section of the most recent block in the document, or the document's namespace | The first option makes a tag depend on what came before it |
| How comments are read | Parse the YAML, or scan lines | A `#` line inside a `\|` block is content, not a comment, so markers must only be recognized outside block scalars and quoted strings |
