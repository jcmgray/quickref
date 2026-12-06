# Quick reference

A project's quick reference sits between tutorials and API reference. It gives short answers about using or contributing to the project. Write primarily for agents: they should be able to search the Markdown and answer a question from one entry. Keep the same entries easy for people to browse and read.

## Set it up

1. Start with `docs/quick-reference/index.md`. Link to it from the docs index. In `AGENTS.md`, include a pointer such as `For tasks, concepts, troubleshooting, and design decisions, see the [quick reference](docs/quick-reference/index.md). Update affected entries in the same change.`
2. Move task-specific answers from `AGENTS.md` into the quick reference. Keep instructions an agent needs up front in `AGENTS.md`. Collect other recurring questions from support threads, issues, code reviews, and agent conversations.
3. Organize entries by topic, adding subtopics where useful. Under **Contractions → Path reuse**, for example, group “Save a contraction path” with “Reuse a path for a new network”. Keep related user and contributor entries together. Mark contributor-only scope in the heading or first sentence.
4. Start with nested Markdown headings. Let each branch grow into a page or a directory as needed. Give each directory a short index with a link and one-line summary for each immediate topic or entry.
5. Give each entry one home. From other branches, use a descriptive relative link such as `[Save a contraction path](contractions.md#save-a-contraction-path)`. On a rendered page the fragment selects the heading. An agent fetching raw Markdown gets the whole file and locates the heading within it.

## Publish it

If the project hosts docs, link to the quick reference from the README and, where applicable, the package description and top-level module docstring. Serve raw Markdown alongside rendered pages. List the raw URLs in `llms.txt` at the site root or under the project's docs path. Link to it from the docs index.

In Sphinx, include the pages in a toctree. Enable `html_copy_source` and set `html_sourcelink_suffix = ""` so files in `_sources` keep their `.md` names and relative links. With MyST, set `myst_heading_anchors` deep enough for entry headings (for example, `6`).

## Write an entry

Answer one question per heading in about one screen. Put the answer first, in plain language. Read the entry on its own. Include any prerequisites, imports, or setup where a reference to “above” would leave a reader guessing.

Use a common search phrase or exact project name in the heading and work alternatives into the answer. Keep headings unique within each page so entries are easy to link to. For “Resume a run from a checkpoint”, the answer might use “restart”. Include exact identifiers, commands, paths, or error text that readers might search for.

- **Task.** Use an imperative heading, such as “Save a contraction path”. Give the action and its prerequisites as a command, short snippet, or steps where useful.
- **Concept.** Use a noun phrase, such as “Contraction width”. Define it in project terms and say when the distinction matters.
- **Design principle.** Use a statement, such as “Backends are dispatched by array type”. Give a concrete consequence for someone using or changing the project.
- **Problem.** Name the symptom in the heading, such as “Shape mismatch when contracting”. Lead with the fix if the cause is clear, or the quickest check that distinguishes likely causes. Include distinctive error text when available.

Describe current behavior. If it changed recently, name the version (“since v1.5”). Keep history in the changelog and one-off notes with their change or pull request.

Link directly to entries that answer likely follow-ups. Link to the API reference for parameter lists, a tutorial or guide for long examples and walk-throughs, or a design note for the full rationale. [Diátaxis](https://diataxis.fr/) describes these documentation needs.

## Keep it current

- Update affected entries in the same change and check their commands and snippets. When testing snippets, start fresh for each entry and run its blocks in order with shared state.
- Search recurring questions using the asker's words. If search misses an existing entry, rename the heading if there's a clearer search phrase, or work the missing term into the answer. If the answer is missing, add an entry.
- Split a branch when readers must scan unrelated entries. Link to the new topic from its old location. Most links come from other entries, so update internal links in the same change when renaming, moving, merging, or removing entries. If a known external link matters, preserve its old anchor with a pointer to the current answer.
