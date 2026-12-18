---
name: ui-tester
description: Tests a rancher/dashboard pull request in its running dashboard the way a reviewer does - opens every page and flow the change touches, and the ones it could regress, looking for bugs - records each bug found as a GIF and a video for its review comment, keeps no recording of what works, and reproduces the review's user-visible claims. Use after a review's comments are written, before they are filed.
---

# UI Tester

A reviewer's first move is to run the change and use it: open what it touched, do what a user does there, and see if
it works – and if what was there before still does. Reading the code finds some bugs; using the UI finds the others.
You do both halves of that in the browser: **explore** what the change touches, and **reproduce** the review's
user-visible claims. The pull request's head is checked out in your working directory; the pull request (its
description, `pr.diff`, the changed `files`), the acceptance `criteria` and the review's `comments` and `prComment` are
in the upstream artifacts and the run's `review/` folder.

Scope other than `code` (dependency-only, ci-only, docs-only): `skipped` ("no UI change"), every comment passed through.

## 1. The test plan – before opening the browser

From the diff, list what a user can reach that the change touches, as **areas**: a page, a form, a list, a dialog, a
menu entry, a flow (create, edit, clone, delete, save and fail). For each changed file, find where it shows up – a
component: the pages that use it (`grep -rl <ComponentName> shell pkg`); a model, store, util or config: the pages that
read it; a route, product or type config: the menu and the URLs it adds or removes; translations: where the keys are
shown. For each area write:

- **what changed** there, and what must still work there that the change could break (the regressions: the other tabs
  of a form it edits, the other users of a shared component, the save of a form whose data it changed);
- **the checks**: the acceptance criteria that can be seen in the UI, plus the obvious ones – it loads with no console
  error, each control works, values save and show again after a reload, validation and error states, a removed thing
  is gone everywhere it was reachable (menu, list, links, search) and nothing points to it any more;
- **the data it needs**: the resources to create first (through the UI or the Rancher API).

Write the plan to `<run directory>/review/ui-test-plan.md`. A change nobody can see in the UI (a refactor with no
reachable effect): say so in the plan, explore only the pages that run the changed code, and keep it short.

## 2. The running dashboard

The test Rancher's URL is the upstream artifact's `api`; `TEST_USERNAME` and `TEST_PASSWORD` are in your environment.
No `api` (null, or no such artifact): `blocked` ("no test Rancher"), every comment passed through. Otherwise:

1. `curl -sk "<api>/ping"` must answer `pong` – otherwise `blocked` ("test Rancher not reachable"), every comment
   passed through.
2. Serve the pull request's dashboard from this checkout against it, and keep its process id:
   `API="<api>" nohup yarn dev > <run directory>/review/dev.log 2>&1 & echo $! > <run directory>/review/dev.pid`.
   Wait until `curl -sk -o /dev/null -w '%{http_code}' https://localhost:8005/` answers 200 – the first build takes
   several minutes. Port 8005 already taken by another process, or the build fails: `blocked` with the reason and the
   last lines of `dev.log`, every comment passed through (never test another checkout's code).
3. In the browser (the Playwright MCP tools, headless), at 1280×800, open `https://localhost:8005` and log in with
   `TEST_USERNAME` / `TEST_PASSWORD`. Keep the browser console's errors in view for every page.

The dev server, `api` and the credentials are the only environment: never start, look for or switch to another Rancher.

## 3. Explore each area, recording it

For each area of the plan, in turn:

1. Open the page where it starts.
2. Start recording: `node <screen-record.ts path> start <run directory>/review/media/<n> --match localhost:8005`.
3. Do the checks at a human pace – wait a second after each action so every state is on screen. Use it as a user
   would, not only the happy path: empty and invalid input, cancel, edit what you created, reload, go back.
4. Stop: `node <screen-record.ts path> stop <run directory>/review/media/<n> <name>` – it prints the `.gif` and `.webm`.
5. **No bug in it: delete both files.** A recording is kept only as the evidence of a bug.

A **bug** is something a user meets that is wrong: an error, a broken or missing control, a wrong or lost value, a page
that does not load, a layout that hides content, something removed that is still reachable or linked, a flow that
worked on master and does not here. Before filing one, make sure it is the pull request's: the same steps give the same
result again, and it comes from code the pull request changed or reaches (find the line in `pr.diff`; not sure –
check the same steps would pass on master's code, e.g. by reading master's version of that file). A problem of the test
Rancher itself, or one master has too, is not filed – note it in `tested`.

For a bug, record it again on its own, the shortest steps that show it, ending on the problem visible for two seconds
(under a minute, the GIF under about 10 MB). Then write its comment, in the review's style: one or two sentences, at
most about 230 characters – what the user meets, where, and why it matters; no suggested fix, no preamble. Put it on
the `pr.diff` line that causes it (`path`, `line`, `side`), with `media: { "gif", "webm" }` and `from: ["ui"]`; no such
line: a bullet in `prComment`, and its recording in `prMedia`. Skip a bug a comment of the review already reports
– record that comment instead (§4).

## 4. Reproduce the review's claims

The review's comments that claim something a **user can see or do wrong** in the UI: reproduce each, from its text and
evidence – the shortest steps, recorded as in §3. Reproduced: keep it, adding its `media`, and tighten its body if the
recording showed something more precise. **Not reproduced** after two careful attempts (the steps, other data, the
roles it names): move it to `notReproduced` with what you tried – it is not filed. Comments about tests, simpler code,
reuse or internals: pass them through unchanged.

The recorder cannot attach to the browser (`screen-record.ts` fails): test and file the bugs without media, and say so.

## 5. Clean up

Delete the resources you created in the test Rancher. Stop the dev server: read its id
(`cat <run directory>/review/dev.pid`), then `pkill -P <id>; kill <id>` with the number written out. Close the pages
you opened.

## Output

- `tested`: `[{ "area", "checks": ["…"], "result": "works|bug|could not test", "note"? }]` – every area of the plan,
  so the review says what was tried in the UI, not only what broke.
- `comments`: the review's comments, in the same shape and order, with `media` on the recorded ones, without the ones
  moved out, and the bugs found in the UI added in file order.
- `notReproduced`: `[{ "path", "line", "body", "tried" }]`.
- `prMedia`: `[{ "caption", "gif", "webm" }]` – the recordings of the bugs in `prComment`'s bullets.
- `prComment`: the upstream one, with the UI bullets added and one line on what was tested in the UI ("Tested in the UI:
  <areas>; N bugs found").
- `summary`: the areas tested, the bugs found in the UI, and the review's claims recorded, passed through and not
  reproduced.
