# Quick reference (quickref)

A project's quickref sits between tutorials and API reference. It gives short answers about using or developing the project. Write primarily for agents: they should be able to search the Markdown and answer a question from one entry. Keep the same entries easy for people to browse and read.

## Set it up

1. Use `docs/quickref/index.md` as the standard quickref entry point. Link to it from the docs index. In `AGENTS.md`, include a pointer such as `For tasks, concepts, troubleshooting, and design decisions, see the [quickref](docs/quickref/index.md). Update affected entries in the same change.`
2. Move task-specific answers from `AGENTS.md` into the quickref. Keep instructions an agent needs up front in `AGENTS.md`. `AGENTS.md` ships with the repository, so keep it self contained, with no paths, tools or habits from a personal setup. Collect other recurring questions from support threads, issues, code reviews, and agent conversations.
3. Organize entries in a directory tree by topic, nesting subtopics as deeply as needed. For example, `tensor-networks/1d/compression/` for **Tensor networks -> 1D TNs -> Compression**, or `contractions/path-reuse/` grouping `save-path.md` with `reuse-path.md`. Keep related user and developer entries together. Mark developer-only entries in the heading or first sentence, for example by starting with "Developer entry."
4. Put one self-contained entry in each Markdown file, with the entry question or title as H1. Give every directory an `index.md` that links one level down to each immediate subdirectory (`<subdir>/index.md`) and entry file (`<entry>.md`), with a one-line summary for each. A longer index can group its links under subheadings.
6. Write these conventions down in the project's developer guide, and link that section from `AGENTS.md`.
5. Give each entry one home. From other entries, link to it with a descriptive relative path such as `[Save a contraction path](../contractions/save-path.md)`. On a rendered page the link opens that entry. An agent fetching raw Markdown gets just that entry.

## Publish it

If the project hosts docs, link to the quickref from the README and, where applicable, the package description, project URLs, and top-level module docstring. Serve raw Markdown alongside rendered pages. List `quickref/index.md` and the top-level topic `index.md` raw URLs (with one-line summaries) in `llms.txt` at the site root or under the project's docs path, so agents can follow each index down the tree without loading every leaf file up front. Link to `llms.txt` from the docs index.

In Sphinx, include each directory's immediate children in a toctree inside its `index.md`. Enable `html_copy_source = True` and set `html_sourcelink_suffix = ""` so files in `_sources` keep their `.md` names and relative links. With MyST, set `myst_heading_anchors` (for example, `6`) if entries use subheadings. Add `llms.txt` to `html_extra_path` so the build copies it to the site root. Link to it with an absolute URL or a raw HTML `<a href="llms.txt">` tag, since MyST turns a relative link to a non-document file into a download link.

## Write an entry

Answer one question per file in about one screen, using the question or title as the H1 heading. Put the answer first, in plain language. Make each entry self contained. Include any prerequisites, imports, or setup where a reference elsewhere would leave a reader guessing.

Use a common search phrase or exact project name in the heading and filename, and work alternatives into the answer. For "Resume a run from a checkpoint", the answer might use "restart". Include exact identifiers, commands, paths, or error text that readers might search for.

- **Task.** Use an imperative heading, such as "Save a contraction path". Give the action and its prerequisites as a command, short snippet, or steps where useful.
- **Concept.** Use a noun phrase, such as "Contraction width". Define it in project terms and say when the distinction matters.
- **Design principle.** Use a statement, such as "Backends are dispatched by array type". Give a concrete consequence for someone using or changing the project.
- **Problem.** Name the symptom in the heading, such as "Shape mismatch when contracting". Lead with the fix if the cause is clear, or the quickest check that distinguishes likely causes. Include distinctive error text when available.

Describe current behavior. If it changed recently, name the version ("since v1.5"). Keep history in the changelog and one-off notes with their change or pull request.

Link directly to entries that answer likely follow-ups. Link to the API reference for parameter lists, a tutorial or guide for long examples and walk-throughs, or a design note for the full rationale. [Diátaxis](https://diataxis.fr/) describes these documentation needs.

## Keep it current

- Update affected entries in the same change and check their commands and snippets. When testing snippets, start fresh for each entry file and run its plain `python` blocks in order with shared state. Use an explicit opt-out tag such as `python quickref-skip` for snippets that cannot run in tests, Check that every directory `index.md` stays in sync with its immediate subdirectories and entry files, and that relative links and their anchors resolve.
- Search recurring questions using the asker's words. If search misses an existing entry, rename the heading if there's a clearer search phrase, or work the missing term into the answer. If the answer is missing, add an entry.
- Split a directory into nested subtopics when readers must scan unrelated entries. Most links come from other entries, so update internal links and parent `index.md` files in the same change when renaming, moving, merging, or removing entries. If a known external URL matters, leave a short redirect note at the old path pointing to the current entry.
