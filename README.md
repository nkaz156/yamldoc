# YamlDoc
This is a CLI tool to generate markdown documentation from YAML files. I'm writing it because currently nothing like this exists, and I want a way to document my kubernetes homelab. It's roughly inspired by doxygen and tailored to output zensical or docusaurus ready markdown (docusaurus compatibility is a roadmap item).

## Why?
Good software documentation is so nice, and writing it is one of my favorite ways to learn about what I'm doing. If I can clearly explain why I'm doing something and how I'm doing it, it has a place in my code; if not, I need to learn more about it. In making the decision to build my homelab on K8s, and Talos specifically, I chose declarative solutions wherever I could, but I couldn't find a way to do this for documentation.

## Goals:
- Parse YAML comments to describe what that YAML does
- Manage Markdown pages as manually or automatically as the user wants.
  - Basic markdown pages: Static Markdown pages that the YamlDoc engine doesn't touch. Can still contain an index/header with ordering weight.
  - Templated pages: Markdown pages using a templating engine (Probably go templates) to dynamically configure page content based off of code comments. `.tpl.md` extension? 
  - Fully auto-generated pages: pages generated entirely from code comments.
- All three types can appear side-by-side in the generated docs directory
- Automatic generation of zensical nav based on markdown headers - ordering by weight, where lower is closer to the top/left
  - if using in full-auto mode, use comment-based weights, if by markdown file, use the file's header
- Allow arbitrary docs engine specific markdown - e.g. notices, warnings, etc., configured under custom names in a `.toml` config file
- Development mode, which refreshes the generated markdown based off of changes to the input (comments or templates). To accompany zensical/docusaurus preview server.

## Comment structure:
### Heritable per yaml file:
Yaml file refers to a section separated by `---` if one exists, or a unique file. If the comment is placed above the first `---`, it applies to everything in the document, but can be overridden by a YAML section if that section containes a duplicated key
- Required:
  - page title
  - page parent
- Optional:
  - page weight (may be defined in MD file header, or if left blank, sorted alphabetically)
### Per section:
Can be on one or as many lines as needed
- section title
- heading level (corresponding with MD)
- section weight (optional): determines where on the page this appears. Manual inclusion via templates might be better for flow but I want this in there for full laziness
- body

## Nav and weights
This is intended to reduce the need to manually configure zensible navigation to get a well-flowing site.
### Example:
For my kubernetes cluster documentation site, I have a top/horizontal nav bar which delineates pages that relate to cluster architecture (e.g. apps, cluster config, anything GitOps or IaC) and another relating to operations (Bootstrap tasks, clearing stuck namespaces, etc.). Each has a sidebar made up of pages and folders containg topics grouped by similarity.

## directory structure:
- Source directory: the YAML directory to scour for comments. String or list of strings, which can be a path or a regex.
- Input directory (optional): use if using static or templated markdown files, configurable in the toml file
- Output directory: Where the generated markdown goes
