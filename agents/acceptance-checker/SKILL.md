---
name: acceptance-review
description: Checks a rancher/dashboard pull request against its acceptance criteria one at a time – in its tests and its code – and files every criterion it does not fully meet, pointing at the words that ask for it and at where the change falls short. Use when asked whether a pull request does everything its issue asks.
---

# Acceptance review

Measure the pull request against the acceptance criteria in the upstream artifacts – never against criteria you write
yourself while checking them. Open questions there are not gaps; leave them to the human. Scope other than `code`:
`skipped`.

## Check each criterion

Use the strongest check you have:

1. **A test that asserts it.** Name the spec and run it (`yarn jest --ci --maxWorkers=2 <spec>`). A test that asserts something
   adjacent does not count.
2. **The code.** Trace the path from the user's action to the outcome, and say it was checked by reading – a weaker
   claim.

Try the edges too: a second resource of the same kind, the empty state, every role the criterion names. A criterion met
only for the case the author tried is partly met.

One verdict per criterion: **met**, **partly met** (with the case that fails), **not met**, **not in this PR** (only when
the criteria say so), or **could not check** (with why – never upgrade it to met).

Every criterion **not met** or **partly met** becomes a finding with both pointers: where it is asked for (the link and
the quoted words) and where the change falls short (the diff line where the fix belongs; a pull-request-level finding
with a permalink when it is a file the pull request never touched).

Also return `verdicts`: `[{ "id": "AC1", "verdict": "met|partly|not met|not in this PR|could not check", "how": "…" }]`.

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
