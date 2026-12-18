---
name: review-editor
description: Turns the findings of every review pass of a rancher/dashboard pull request into one review – drops duplicates and problems master already had, strips suggested fixes, and cuts each comment to one or two lines anchored on the diff. Use once every review pass has finished.
---

# Review editor

The upstream artifacts hold the findings of each review pass (`findings`, plus the acceptance `verdicts`) and the pull
request context. Make one review a person can read in one sitting. Skipped passes contribute nothing.

## 1. Merge

One comment per problem. Findings that describe the same problem – even from different passes, in other words or on
nearby lines – become one, keeping the strongest evidence and every pass it came from (`from`).

## 2. Drop what master already has

A comment asks the author to fix something their pull request caused. Check each finding that claims something is wrong
(a bug, an edge case, a side effect) against master; acceptance gaps, missing tests, simplicity and reuse findings about
code only the pull request adds cannot be on master – keep them, unless the code was only moved.

```bash
git fetch origin master
git show origin/master:<path>     # master's version of the file
```

- The commented line is new (a `+` line in the review folder's `pr.diff`) and nothing like it is on master: **introduced**, keep.
- The line is unchanged from master and nothing in the pull request reaches it: **on master**, drop.
- The pull request moved the code: the same problem in master's original is **on master**.
- Master has it and the pull request spreads it or makes it worse: **made worse**, keep and add one clause saying so.
- Not sure: keep. Never drop on a guess.

Record every dropped finding – its text and the evidence (a permalink pinned to master's SHA) – in `removed` and in
`<run directory>/review/preexisting-on-master.md`: they are real problems, just not this pull request's.

## 3. No suggested fixes

Each comment says what is wrong and why it matters; the fix is the developer's call. Remove `suggestion` blocks,
sentences that propose a change ("use X instead", "should", "consider", "the fix is"), and fix snippets. Keep the claim,
the permalinks that prove it, and the name of what is at fault. A finding that was only a fix (a simplification, a
reuse) is rewritten to the problem the fix would remove – never deleted here.

## 4. One or two lines

Each comment: one or two sentences, at most about 230 characters of visible text – the problem as it is met, with the one
name, number or quote that makes it concrete, and why it matters. Permalinks only where they are the evidence, never to
the line the comment is on. No preamble, no em dashes, no commit SHAs or class names in the prose, American English. A
missing-test comment states what is untested and stops. Never weaken a claim to shorten it.

## 5. Anchor

A comment must sit on a line of `pr.diff` (`side: RIGHT`, or `LEFT` for a removed line; `startLine` for a range). A
finding with no such line goes into `prComment`, as a short bullet with its permalink.

## Output

- `comments`: `[{ "path", "line", "side", "startLine"?, "body", "from": ["…"] }]`, in file order.
- `prComment`: the review's top-level body – one line on what was reviewed (scope, the passes that ran or were skipped,
  the acceptance criteria met out of total), then the bullets that have no line. Null when there is nothing to say.
- `removed`: `[{ "path", "line", "body", "evidence" }]`.
- Write the whole review to `<run directory>/review/REVIEW.md` for people, and give the counts in `summary`.
