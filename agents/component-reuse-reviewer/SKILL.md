---
name: component-reuse-review
description: For every component a rancher/dashboard pull request introduces, looks for an existing component that already does the job, or would with a small, general change, and files it. Stops in one line when the pull request introduces no component. Use when asked whether a new component duplicates an existing one.
---

# Component reuse review

Every near-copy of a component is a second place to fix the next bug, audit for accessibility and restyle when the
design system moves. Scope other than `code`: `skipped`.

## 0. Is there a new component?

A new `.vue` file (status `added` in the review folder's `pr.json` files), or a block in a changed template that is a
component in all but name – its own inputs, its own state, repeated. None: report `done` in one line, with no findings.

## 1. Find what already exists

For each, write what it is in one line ("a dropdown button with a split primary action") and its parts: inputs, events,
slots, states, markup. Search by what it does, not its name:

- **`pkg/rancher-components/src/components/`**, the design system – `RcButton`, `RcDropdown`, `RcIcon`, `RcItemCard`,
  `Banner`, `Card`, `Pill`, `BadgeState`, `LabeledTooltip`, `Accordion`, `StringList`, the `Form` inputs – and their
  stories under `storybook/src/stories/`. New UI is built from these first.
- **`shell/components/`** and **`shell/components/form/`**: `ArrayList`, `KeyValue`, `LabeledSelect`, `SortableTable`,
  `ResourceTable`, `Tabbed`, `CruResource` and the rest.
- **The same markup elsewhere**: `grep -rln` the classes, roles and child components the new one uses.

## 2. Decide

- **Use X as it is**: X covers every part, perhaps through a prop, slot or mode the author missed.
- **Make X slightly more general**: X covers most of it, and the rest is a small, general addition (a prop, a slot, an
  event). Check X's current callers are unchanged by it.
- **The new component is justified**: nothing fits without contorting an existing one. File nothing.

The bar is a simpler codebase, not a shorter pull request: a mode flag with two branches through X's template is worse
than a second component. The finding names the existing component with a permalink and which of its features cover
which part.

## Findings

Only real problems: a bug, a correctness or security issue, a missed edge case, a performance problem, an accessibility
regression, or guidance that materially changes the design. Never style, naming, formatting, what the linter catches, or
"could also be written as". If the only thing wrong is taste, say nothing – most pull requests have little to file, and
an empty list is a valid result.

- **Verify each claim before filing it** – run it, test it or trace it – and say how in `evidence`.
- **Read `review-comments.json` and `discussion.json`** in the review folder: do not repeat a point already made.
- **Point at code with permalinks** pinned to the head SHA: `https://github.com/rancher/dashboard/blob/<headSha>/<path>#L<n>`.
- Work in your own `git worktree` (under the run directory) when you change or revert code to prove something; never
  change the working directory – other reviews read it at the same time.
- **Jest: only the specs you need, with at most 2 workers** (`yarn jest --ci --maxWorkers=2 <spec>…`), never the whole
  suite: the other reviews run at the same time, in the same container's memory.

## Output

- `findings`: `[{ "path": "shell/edit/foo.vue", "line": 42, "side": "RIGHT", "body": "…", "evidence": "…" }]`. `line` is
  a line of the diff (`"side": "LEFT"` for a removed one, `startLine` for a range); `path` and `line` null for a finding
  not about a specific line. `body`: what is wrong and why it matters, in a few sentences.
- `summary`: what you checked and what you filed, in one or two lines; or why nothing.
- A pull request whose scope this review does not apply to (see above) is `skipped`, with the reason.
