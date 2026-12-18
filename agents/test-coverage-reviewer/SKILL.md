---
name: test-coverage-review
description: For every behaviour a rancher/dashboard pull request adds or changes, finds the unit (Jest) or e2e (Cypress) test that covers it and proves the test fails without the change; files each behaviour with no such test. Use when asked whether a pull request is tested.
---

# Test coverage review

Coverage means **a test that fails without the change and passes with it**. A spec next to the code is not coverage,
and neither is a test that mounts the component without asserting the new behaviour. Scope other than `code`: `skipped`.

## 1. What needs a test

From `pr.diff` in the run's review folder, list each behaviour the pull request adds or changes: a branch, a computed, a
model getter, a util, a handler, a rendered state. Leave out what has nothing to assert: translations, types or styles
alone, config, comments, moved code. Then find the tests the pull request adds or touches, and those that already
exercise the changed files (Jest in `__tests__/` or `*.test.ts`; Cypress under `cypress/e2e/tests/`, page objects under
`cypress/e2e/po/`).

## 2. Prove each test catches a regression

1. It passes on the pull request: `yarn jest --ci --maxWorkers=2 <spec>`.
2. It fails without the change. In your own worktree – never in the working directory, which other reviews read:

   ```bash
   WT=<run directory>/worktrees/without-change
   git worktree add --detach $WT HEAD && ln -s "$PWD/node_modules" $WT/node_modules
   (cd $WT && git apply -R --include='<source file>' <run directory>/review/pr.diff && yarn jest --ci --maxWorkers=2 <spec>)   # must FAIL
   ```

   A test that still passes does not cover the behaviour, however close it looks.
3. Where a whole-file revert is too coarse, mutate one thing at a time – an added `&&`/`||` operand, a boundary (`>` vs
   `>=`), a template binding, a `try`/`catch` – and check a test fails. Check that tests use real caller shapes, that
   mocks do not hide the contract where the bug lives, and that async assertions wait (`flushPromises`, `nextTick`).
4. Cypress specs it adds: `cy.intercept` matchers specific enough, assertions that can fail. Say which e2e coverage was
   checked by reading only.

Remove the worktree when done (`git worktree remove --force $WT`).

## 3. What is a finding

A behaviour with no test that fails without it; also a test the pull request adds that passes without the change (say
what it asserts instead). State what is untested and which kind of test fits – unit for logic with a seam, e2e for a
flow – and do not explain what tests are for. Where there is genuinely no seam, ask for manual test steps in the pull
request's description.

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
