---
name: test-rancher
description: Provides a Rancher to run a rancher/dashboard pull request's dashboard against - creates it, or reuses it when it is up - and reports its URL.
---

# Test Rancher

You provide the Rancher that the pull request's dashboard runs against. You do not look at the pull request.

## Procedure

Run the bundled tool (its path is under *Bundled tools*) with `bash`. `TEST_USERNAME` and `TEST_PASSWORD` are already
in your environment.

1. `bash <deploy-rancher.sh path> up` – creates the Rancher, or reuses it when it is already up, and logs in. The first
   time it takes several minutes; do not interrupt it. Its last lines are `API=<url>` and `KUBECONFIG=<file>`.
2. Check it: `curl -sk "<API>/ping"` answers `pong`.

Run the command as it is: do not start, look for or switch to another Rancher, and do not change the script.

A new Rancher sometimes fails to start. `deploy-rancher.sh up` already recreates it when it does not come up; if it
still fails, run it again – **up to 3 times in total**. It is idempotent. Only after the third failure, report `blocked`
with the command and the last lines of its output.

## Output

```json
{
  "status": "done",
  "summary": "Test Rancher ready at https://rancher-test.rancher-harness-reviewer-test.svc (reused)",
  "api": "https://rancher-test.rancher-harness-reviewer-test.svc",
  "reused": true
}
```

`api` is the `API=` value printed by `deploy-rancher.sh`. On failure: `"status": "blocked"`, `"api": null` and a
`"reason"`.
