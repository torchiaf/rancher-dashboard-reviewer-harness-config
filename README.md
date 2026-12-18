# rancher-dashboard-reviewer-harness-config

An AI pipeline that reviews pull requests of [`rancher/dashboard`](https://github.com/rancher/dashboard). Each question a
reviewer asks – is it correct, does it do what the issue asks, could it be simpler, what else does it break, does it
duplicate a component, is it tested – is a separate agent, so one question does not crowd out the others. Their findings
are merged into one short review, which can be filed on the pull request as a **pending** GitHub review: it is never
submitted, the person it is filed for reads it and submits it.

It is a configuration for [Rancher Harness](https://github.com/torchiaf/rancher-harness), which runs it.

## Pipeline

| Step | Agent | What it does |
|---|---|---|
| `context` | PR Reader | Fetches the pull request, its diff, its issue with every comment and the existing review comments into the run's `review/` folder; checks out its head; decides the scope (`code`, `dependency-only`, `ci-only`, `docs-only`); writes the numbered, testable acceptance criteria from the issue thread, each linked to the words that ask for it. |
| `acceptance` | Acceptance | Checks each criterion in the tests and the code; files those not fully met. |
| `bugs` | Bugs | The base review: bugs, missed edge cases, security and performance problems. Never style. |
| `simplify` | Simplicity | A meaningfully simpler way to write what the pull request adds, proven to behave the same. |
| `side-effects` | Side Effects | What the change breaks for other users of what it touched: shared code, component contracts, styles, keys, test ids, the `@rancher/shell` API. |
| `component-reuse` | Component Reuse | A new component where an existing one, or a slightly more general one, would do. |
| `tests` | Test Coverage | For each new behaviour, a test that fails without the change – proven by reverting it in a worktree. |
| `rancher` | Test Rancher | Creates the reviewer's own test Rancher, or reuses it when it is up (the harness's bundled `deploy-rancher.sh`), and reports its URL. |
| `edit` | Review Editor | Merges the findings, drops what master already had, strips suggested fixes, cuts each comment to one or two lines. Writes `review/REVIEW.md`. |
| `ui` | UI Tester | Runs the pull request's dashboard (`yarn dev`) against the test Rancher and tests it in the browser as a reviewer would: plans the areas the change touches and what it could regress (`review/ui-test-plan.md`), uses each one, and files every bug found with a GIF and a video (the harness's bundled `screen-record.ts`) – recordings of what works are deleted. Also reproduces the review's user-visible claims, holding back those it cannot. |
| `publish` | Review Publisher | **Off by default.** Files the review as a pending GitHub review, with the recordings embedded (the GIF inline, a link to the video). Never submits it. |

The six review steps run in parallel, after `context`: the acceptance criteria are written there, before any of them
judges the code, so `acceptance` does not wait for a step of its own (and the review does not grade its own homework). A
pull request whose scope is not `code` gets the base review only (plus side effects for a CI change). `rancher` starts
with them, so the test Rancher boots while the code is reviewed.

The run input is the pull request's URL (`issue`, e.g. `https://github.com/rancher/dashboard/pull/16383`). One of its
commit URLs (`…/pull/<N>/commits/<sha>`) reviews the pull request as it was at that commit, with its discussion cut
there: a way to check the review finds the bugs a person found and the author fixed later. Such a review is never filed.

```text
harness.config.json         steps, limits, runners, run input, target repo
agents/<name>/              each agent (SKILL.md + agent.json)
mcp/mcp.json                MCP servers: Playwright (headless; the browser sidecar's Chrome in a cluster)
```

## Settings

- **GitHub token** – the agents use `gh` with the GitHub token of the Settings (`GH_TOKEN`, the Copilot runner's): it
  must be able to read rancher/dashboard pull requests and issues.
- **Test Rancher / UI Tester** – `TEST_USERNAME`, `TEST_PASSWORD`: the admin login of the reviewer's own test
  Rancher. In a cluster it runs in the namespace the harness chart creates for it: install with
  `deployRancher.enabled=true` and a `deployRancher.namespace` no other harness release uses (e.g.
  `rancher-harness-reviewer-test`); locally it is a Docker container. Recording needs a Chrome with remote debugging the Playwright MCP
  server also uses: the harness chart's browser sidecar in a cluster (`BROWSER_CDP_URL`); locally, start one
  (`google-chrome --headless=new --remote-debugging-port=9222`) and set `BROWSER_CDP_URL=http://127.0.0.1:9222`.
- **Review Publisher** – `REVIEW_MEDIA_REPO`: a public repository you own (`owner/name`) where the recordings are
  committed (`reviews/<pr>/<run>/…`), so the comments can show them – GitHub's API cannot attach files to review
  comments. Empty: comments without recordings.
- **Review Publisher** – `REVIEW_TOKEN` (optional): the token of the person the review is filed for, with "Pull requests:
  write" on rancher/dashboard. Empty: `GH_TOKEN`, so the pending review is that token's owner's. Turn the step on with
  its **Enabled** setting, or per run.

The agents work in a checkout of rancher/dashboard (`target.path`, `../dashboard` by default; in a cluster the harness
clones it and runs `yarn install --frozen-lockfile`): the review steps read it and run its Jest tests.

Leave the review in the run when you do not want it on GitHub: the Review Editor's artifact and `review/REVIEW.md` hold
every comment, with its file and line.

## Run it

```bash
cd rancher-harness
RANCHER_HARNESS_CONFIG=../rancher-dashboard-reviewer-harness-config/harness.config.json \
RANCHER_HARNESS_SETTINGS=$PWD/harness.settings.reviewer.json \
RANCHER_HARNESS_RUNS=$PWD/.runs-reviewer \
  node src/cli.ts dashboard --port 4851
```

or a run from the command line:
`node src/cli.ts run --config ../rancher-dashboard-reviewer-harness-config/harness.config.json --input issue=https://github.com/rancher/dashboard/pull/<N>`.

In a cluster, install the harness chart with this repository as its configuration:

```bash
node src/cli.ts bundle ../rancher-dashboard-reviewer-harness-config --out ~/reviewer.values.json
helm upgrade --install rancher-harness-reviewer ./chart/rancher-harness -n rancher-harness-reviewer --create-namespace -f ~/reviewer.values.json \
  --set deployRancher.enabled=true --set deployRancher.namespace=rancher-harness-reviewer-test
```

It is standalone: its own namespace, its own test Rancher (`deployRancher.namespace`, not one another harness release
uses) and its own settings.

## Credits

The review method – one pass per question, acceptance criteria written before the code is judged, coverage proven by
reverting the change, dropping what master already had, comments cut to one or two lines with no suggested fix – comes
from the rancher/dashboard skills of [Workbench](https://github.com/marcelofukumoto/workbench)
([`codyrancher/ai-skills`](https://github.com/codyrancher/ai-skills)), SUSE Hack Week 2026. The skills here are rewritten
for Rancher Harness: without the Workbench portal, browser passes, recordings and workspace tooling.
