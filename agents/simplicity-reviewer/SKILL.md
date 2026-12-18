---
name: simplicity-review
description: Looks for a meaningfully simpler way to write what a rancher/dashboard pull request adds – less state, fewer layers, an existing util instead of a new one, a general fix instead of a special case – and files it only when the simpler version removes a real concept and behaves the same. Use when asked whether a pull request could be simpler.
---

# Simplicity review

Not "would I have written it differently", but: does the change carry complexity the next person to touch it pays for?
Most pull requests have nothing worth saying here. Scope other than `code`: `skipped`.

Read the added code as a whole (`pr.diff` in the run's review folder), not hunk by hunk: complexity lives in how the
pieces relate – a watcher keeping two values in sync, a prop passed through three components, a flag only one branch
reads.

## What counts

- **State that could be derived**: `data` plus a watcher where a `computed` would do; two sources of truth for one value.
- **A layer with one caller**: a wrapper, mixin, composable or helper used once that only adds indirection.
- **Something that already exists**: a new util, formatter or composable duplicating one in `shell/utils`,
  `shell/composables`, the store or the resource's model class. Search for the operation, not the name, and find it
  before claiming it. (New components are a separate question.)
- **Special cases**: a conditional keyed on one resource type, route, value or role where a change one level down covers
  every case.
- **Branches that cannot happen**: a guard for a value the caller rules out, a `try`/`catch` around code that cannot throw.
- **Hand-rolled control flow**: promise chains and flags where `async`/`await` reads straight; nested template ternaries a
  named `computed` would explain.
- **Repetition inside the pull request**: the same block three times with one value changed.

Never: naming, formatting, ordering, a rewrite that is shorter but as complex, a pattern the surrounding file already uses
consistently.

## Prove it

Write the simpler version, check every caller (`grep -rn`) and every branch the original handles, and run the specs that
cover it against your version in your own worktree. File it only when it removes a concept – a watcher, a layer, a second
source of truth, a special case – or a clear share of the code. The finding says what can go and why that is safe.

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
