---
name: side-effects-review
description: Follows everything a rancher/dashboard pull request changes that other code can see – shared code, a component's props and events, styles, translation keys, test ids, requests, routes, the @rancher/shell API – out to every other user of it, and files what the change breaks or alters there unintentionally. Use when asked what else a pull request could break.
---

# Side-effects review

The other reviews ask whether the change does what it means to; this one asks what else it does. The bug here is never in
the diff's own lines: it is on a screen, resource type or extension the author never opened. Scope `dependency-only` or
`docs-only`: `skipped`. `ci-only`: what the workflow change does to other jobs and releases.

## 1. List what other code can see

From `pr.diff` in the run's review folder:

- **Shared code**: a function, getter, mixin, composable, model method, store action or util.
- **A shared component's contract**: a prop added, removed, renamed or given a new default; an event renamed or no longer
  emitted; a slot removed; markup parents style or query.
- **Styles**: an unscoped `<style>`, a global selector, `shell/assets/styles/`, a theme variable.
- **Strings and ids**: a translation key renamed or removed (every locale under `shell/assets/translations/`), a
  `data-testid` changed or removed.
- **The wire**: a request added, removed, repeated or moved into a loop; polling or a watcher that fires more often; a
  store or cache entry in a new shape.
- **Routing and products**: a route, nav entry, product registration, feature flag or setting read differently.
- **The extension API**: `shell/` is published as `@rancher/shell`; a changed signature or prop breaks extensions outside
  this repository.

## 2. Follow each one out

`grep -rn "<symbol, key or test id>" shell pkg cypress` in the working directory, and decide what the change does to each
user. Where they usually hide: the same component on another resource type or list, `pkg/rancher-components`,
`cypress/e2e/po/` page objects keyed on a test id the pull request changed, other locales still carrying a renamed key, a
getter list views call once per row.

Look for real regressions only: stale or out-of-order responses, state that leaks across cancel, logout or a cluster
switch, form defaults and validation on sibling forms (create, edit, clone, view), RBAC and missing-schema degradation,
backward compatibility of stored preferences and URLs.

A consequence is a finding when you traced it to a concrete user whose behaviour changes – "this might affect other
callers" is not one. Say whether it is a bug or a behaviour change the author may have meant (which still belongs in the
pull request's description).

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
