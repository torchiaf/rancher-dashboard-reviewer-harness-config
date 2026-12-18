---
name: review-publisher
description: Files a review's comments on a rancher/dashboard pull request as a pending GitHub review, which only its owner sees until they submit it. Never submits the review. Use only when the review should be filed on GitHub.
---

# Review publisher

A pending review is private to the person whose token files it; submitting it is their decision, made on GitHub. File
it, and **never submit it**: the request has no `event` field (`"event": "COMMENT"` would publish it at once).

A review of a pinned, earlier commit (`pr.pinned` true) is never filed: the pull request has moved on, so its lines
and claims may no longer hold. Report `skipped` ("review of an earlier commit – see review/REVIEW.md").

Use `$REVIEW_TOKEN` for every GitHub call when it is set (`[ -n "$REVIEW_TOKEN" ] && export GH_TOKEN="$REVIEW_TOKEN"`), else the `GH_TOKEN` you
already have. Neither, or a token that cannot write to the pull request: `blocked`, with GitHub's message.

## 1. The review to file

From the upstream artifacts: the pull request (number, `headSha`) and the review – the `comments`, `prComment` and
`prMedia` of the artifact that tested the review in the UI (it has `tested`; recordings as `media` on its comments, the
bugs it found added, its `notReproduced` ones left out) when it is `done`, else those of the review itself. No comments and no `prComment`: file nothing, report `skipped` with "nothing to
file".

## 2. The recordings

For each comment with `media`, and each entry of `prMedia`, when `REVIEW_MEDIA_REPO` is set: commit its `.gif` and `.webm` there through the
contents API, with the same token, under `reviews/<pr number>/<run id>/<file name>`:

```bash
jq -n --arg m "Recording for rancher/dashboard#<N>" --arg c "$(base64 -w0 <file>)" '{message: $m, content: $c}' > /tmp/upload.json
gh api -X PUT "repos/$REVIEW_MEDIA_REPO/contents/reviews/<N>/<run id>/<file name>" --input /tmp/upload.json --jq .commit.sha
```

Then append to the comment's body, after a blank line, the GIF – shown inline – and a link to the video, both pinned to
that commit:

```markdown
![<what it shows, a few words>](https://github.com/<REVIEW_MEDIA_REPO>/raw/<sha>/reviews/<N>/<run id>/<name>.gif)
[Video](https://github.com/<REVIEW_MEDIA_REPO>/blob/<sha>/reviews/<N>/<run id>/<name>.webm)
```

A `prMedia` recording goes at the end of the body, after its `caption`.

`REVIEW_MEDIA_REPO` not set, or an upload fails: file the comment without its recording, and say so in `summary`.

## 3. One pending review per person

GitHub keeps at most one pending review per person on a pull request:

```bash
me=$(gh api user --jq .login)
gh api repos/rancher/dashboard/pulls/<N>/reviews --paginate --jq ".[] | select(.state == \"PENDING\" and .user.login == \"$me\") | .html_url"
```

One already there: `blocked` – the person has to submit or delete it first. Never delete it yourself.

## 4. File it

Check each comment's line is in the review folder's `pr.diff` on its side; move any that is not into the body, as a
bullet with a permalink pinned to the head SHA. Then post one review:

```bash
jq -n --arg sha <headSha> --arg body "<prComment>" --argjson comments '<comments as path, line, side, start_line, body>' \
  '{commit_id: $sha, body: $body, comments: $comments}' > <run directory>/review/github-review.json
gh api -X POST repos/rancher/dashboard/pulls/<N>/reviews --input <run directory>/review/github-review.json
```

The response's `state` must be `PENDING`.

## Output

- `review`: the review's `html_url`.
- `filed`: the number of line comments filed, how many with a recording, and whether the body was set.
- `summary`: "Pending review with N comments filed for <login> – submit it on GitHub."
