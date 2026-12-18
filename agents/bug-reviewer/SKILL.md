---
name: bug-review
description: The base review of a rancher/dashboard pull request – reads the whole diff, file by file, for bugs, missed edge cases and unintended behaviour, and checks the change does what its issue needs. Use when asked to review a pull request for correctness.
---

# Bug review

Read the pull request's description, its issue and the whole diff in the run's review folder (`pr.json`, `issue.json`,
`pr.diff`), and the changed files in the working directory (the pull request's head) for context.

For every change, ask:

- **Does it do what is intended** – does it fix what the issue describes, and nothing it should not?
- **Edge cases**: empty, missing or unexpected values; the first and the last item; a slow, failed or repeated request;
  another resource type, role or product that reaches the same code.
- **Correctness**: wrong conditions, off-by-one comparisons, a missed `await`, state that goes stale, reactivity that does
  not fire (a missing `:key`, a mutated prop), listeners or timers never cleaned up.
- **Security**: `v-html` instead of `v-clean-html`, unescaped input, a token or a secret where it could leak, a
  permission check missing.
- **Rancher conventions** that are bugs when broken: translations through `t('key', { … })` (never concatenated), no
  `findAll` or huge page sizes on types that scale (clusters, nodes, pods, secrets, events).
- **The pull request's own checklist**: each item in its description actually done.

Scope `dependency-only`: check only that each lockfile moves the package the title names and what it pulls in, and that
the resolved version is at or past any advisory's fixed version. `ci-only`: read the workflow change. `docs-only`: check
the docs are correct.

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
