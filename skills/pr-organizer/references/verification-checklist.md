# Verification checklist

Run this after the build and screenshots, before publishing. Update mode reruns checks 2, 3, 6, 9, and 10. Report each check as passed, failed, or skipped, with the evidence: the command output, a file and line, or the reason you skipped it.

- **P0:** blocks publishing.
- **P1:** fix before publishing.
- **P2:** fix, or record it in the report with the reason.

| # | Check | Priority |
| --- | --- | --- |
| 1 | The top layer matches the snapshot, apart from the approved additions | P0 |
| 2 | Each layer passed the repo's CI commands | P0 |
| 3 | Each flagged entry point is hidden when its flag is unset, and a test covers the flag-off state | P0 |
| 4 | Nothing private is committed: no stack state, handoff file, screenshot, env file, or env-file symlink | P0 |
| 5 | Each layer's files match the approved plan | P0 |
| 6 | Each layer that changes source ships tests, or the plan names the existing tests that cover it | P1 |
| 7 | Each visual layer has screenshots, and the last visual layer has the numbered series | P1 |
| 8 | Each layer over 400 lines has its justification in its PR body | P1 |
| 9 | PR titles and bodies pass the repo's PR checks, such as a Jira key and required template sections | P1 |
| 10 | No stub from a lower layer survives in the top layer unless the plan approved it | P1 |
| 11 | Each flag is registered the way the repo registers env vars, and the report names its removal trigger | P2 |

## Commands

**Check 1.** The output must list only the approved additions in `plan.md`:

```bash
git diff --stat refs/pr-organizer/<STACK_SLUG>/snapshot <TOP_BRANCH>
```

**Check 2.** Use the per-layer results recorded during the build. If any layer changed after its checks ran, rerun them on that layer.

**Check 3.** Run the flag-off tests the plan names, then search for each entry point's guard:

```bash
git grep -n <FLAG_NAME> <TOP_BRANCH> -- src
```

**Check 4.** This must print `ok`:

```bash
git log --name-only --format= <BASE_SHA>..<TOP_BRANCH> | grep -E '(^|/)\.env|pr-organizer/|\.png$' | grep -vF -f <(git diff --name-only <BASE_SHA> refs/pr-organizer/<STACK_SLUG>/snapshot) && echo FAIL || echo ok
```

A PNG from the original change is allowed. A screenshot is not.

**Check 5.** For each layer, compare the files it changes with the plan's row:

```bash
git diff --name-status <LAYER_BELOW> <LAYER_BRANCH>
```

**Check 10.** Search the top layer for the stub markers the plan names, such as placeholder handlers:

```bash
git grep -n -e '<STUB_MARKER>' <TOP_BRANCH>
```
