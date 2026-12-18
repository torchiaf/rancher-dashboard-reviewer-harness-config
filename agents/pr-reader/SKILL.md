---
name: pr-reader
description: Reads a rancher/dashboard pull request – description, diff, linked issue and its whole thread, existing review comments – into the run's review folder, checks out its head in the working directory, decides how much review it needs, and writes the acceptance criteria it is judged against. Use first, before any review of the pull request.
---

# PR Reader

Everything a review of the pull request needs, fetched once so the review passes read files instead of calling GitHub.
The pull request is the `issue` run input (a `https://github.com/rancher/dashboard/pull/<N>` URL).

**A pinned commit.** The input can be one of the pull request's commits,
`https://github.com/rancher/dashboard/pull/<N>/commits/<sha>` – a review of the pull request **as it was** at that
commit, e.g. to replay an earlier version. Then everything below is read at that commit, never at the current head:
`<sha>` is the head, the diff and files are those of that commit, and the discussion is cut at that moment, so the
review knows only what a reviewer knew then. The SHA is not one of the pull request's commits
(`gh api repos/rancher/dashboard/pulls/$N/commits --paginate --jq '.[].sha'`): `blocked`.

## 1. Fetch it

Write to `<run directory>/review/` (create it):

```bash
R=<run directory>/review; mkdir -p $R; N=<number>
gh pr view $N -R rancher/dashboard --json number,url,title,body,author,state,isDraft,baseRefName,headRefName,headRefOid,files,closingIssuesReferences,labels > $R/pr.json
gh pr diff $N -R rancher/dashboard > $R/pr.diff
gh api repos/rancher/dashboard/pulls/$N/comments --paginate > $R/review-comments.json
gh pr view $N -R rancher/dashboard --json reviews,comments > $R/discussion.json
```

Pinned to `<sha>`, also:

```bash
T=$(gh api repos/rancher/dashboard/commits/<sha> --jq .commit.committer.date)   # the cut-off
git fetch origin pull/$N/head "$(jq -r .baseRefName $R/pr.json)"
git diff "$(git merge-base FETCH_HEAD <sha>)" <sha> > $R/pr.diff                # replaces the current diff
```

Replace `files` with `git diff --name-status` of the same range, and drop every review, review comment, conversation
comment and issue comment created after `T` from `review-comments.json`, `discussion.json` and `issue.json` – later
ones may already discuss the bugs the review has to find.

**The issue.** `closingIssuesReferences`, else `Fixes #N`, `Closes #N` or `Part of #N` in the body, else an issue link in
the body. Fetch its whole thread – every comment, not only the opening post – with
`gh issue view <I> -R <owner/repo> --json number,url,title,body,labels,milestone,comments > $R/issue.json`. Note whether
the pull request is only **part of** the issue. No issue: say so, and leave `issue` null.

## 2. Check out its head

In your working directory (the rancher/dashboard checkout): `gh pr checkout $N --detach` (or
`git fetch origin pull/$N/head && git checkout --detach FETCH_HEAD`), then confirm `git rev-parse HEAD` is the
`headRefOid`. Pinned: `git checkout --detach <sha>` and confirm `git rev-parse HEAD` is `<sha>`. When `package.json` or `yarn.lock` changed, run `yarn install --frozen-lockfile`. Change nothing else.

## 3. Decide the scope

From the changed files:

- `dependency-only`: every file is a lockfile, or a `package.json` whose changed lines are only version pins.
- `ci-only`: every file is under `.github/`.
- `docs-only`: only Markdown or `docusaurus/` content.
- `code`: anything else.

## 4. Write the acceptance criteria

A review that only reads the diff measures the code against itself. Write down what the change was supposed to do,
before anyone looks at what it does, from the issue and its whole thread. No issue: derive them from the pull request's
description, and say so – it is a weaker standard. A pull request that is only **part of** its issue is held to the
part it claims; mark the rest "not in this PR". Scope other than `code`: no criteria (empty list).

### What goes in

- **What was asked**: the expected behaviour, and where the issue's reproduction steps end, turned the right way round
  ("the Name field shows an inline required error", not "no error appears").
- **What the thread changed**: a maintainer or the assignee (`MEMBER`, `OWNER`, `COLLABORATOR`) narrowing, widening or
  redefining the ask overrides the opening post. Read every comment: the one that settles "done" is often the last.
- **A design**: a Figma link or a mock becomes one criterion, "matches <link>".
- **Non-functional asks somebody made**: roles and permissions, a Rancher version, performance, accessibility,
  translations.
- **A few implied criteria**, only where the change would plainly be judged on them: the original flow still works, the
  roles the issue names can do it, a visual change holds in light and dark. No boilerplate ("tests pass"): every
  criterion must be one this pull request could fail.
- **Leave out** +1s, workarounds, speculation nobody adopted. Complaints next to the issue go under out of scope.

When the thread disagrees with itself and nobody settled it, list both readings as an open question; pick neither.

One behaviour per criterion, in the order a reviewer would test them. Every criterion carries its source – the link to
the issue body or comment, and the words that ask for it, quoted; without it, a criterion is an opinion.

Also write them as `<run directory>/review/acceptance-criteria.md`, for people.

## Output

- `pr`: `{ number, url, title, author, base, headSha, isDraft }` – `headSha` the commit reviewed. Pinned, also
  `pinned: true` and `latestHeadSha` (the pull request's current head, `headRefOid`).
- `scope`: one of the four above, and in `summary` the reason in one line.
- `issue`: `{ url, title, partOf }` (`partOf: true` when the pull request is only part of it), or null.
- `files`: the changed paths, each with `status` (added, modified, removed, renamed) and whether it is a test.
- `criteria`: `[{ "id": "AC1", "text": "…", "source": "<url>", "quote": "…", "kind": "stated|agreed|design|implied", "checkBy": "…", "inThisPr": true }]`.
- `openQuestions`: what a human has to settle, each with both readings and their links.
- `outOfScope` (optional): what was left out of the criteria on purpose, with its link.
- `summary`: the pull request in one or two sentences, the number of criteria, and what the review folder holds.

A pull request that cannot be read (private, gone, no access) is `blocked`, with the reason.
