# PR Organizer skill design

Date: 2026-12-22. Status: draft for approval.

PR Organizer splits a large body of agent-written changes into a stack of small pull requests. Each PR lands in a working state, ships its own tests, and explains why it's a separate PR. The engineer approves the split before anything is built.

## Intent

Agent sessions produce large diffs. [bat-admin-dashboard PR 704](https://github.com/bringatrailer-dev/bat-admin-dashboard/pull/704) is the motivating example. It's one commit with 34 files, +1864/-227, and about 1,970 changed lines without `package-lock.json`. It mixes five concerns:

- a `bat-common-react` 2.4.1 to 2.9.0 upgrade
- a new status chip and QA chip colors
- a refactor that moves filter logic into shared store selectors
- a document-text data layer and its dev fixture
- three UI features: gallery search, the Text pill, and the Image Details tabs and panel

PR 704 is hard to review. Code reading also suggests it doesn't land in a working state, though nobody has run it to confirm. In a production build the dev-only fixture is off, but the search box still renders and calls an endpoint that doesn't exist yet.

The figma-to-react skill produced PR 704, but figma-to-react is only one source of large diffs. PR Organizer must work on any large diff.

## Goals

- Split a large diff into a stack of PRs. Each PR passes CI, keeps the app running on the target branch, and ships tests with its code.
- Explain the split: why each layer is separate, and why the layers come in this order.
- Get the engineer's approval of the plan before building any branch.
- Check permissions first, and agree on a manual step for every action the agent can't take.
- Attach screenshots to every PR that changes what the user sees.
- Support a separate invocation that updates the stack after review feedback or a merge.

## Non-goals

- Watching PRs or addressing review comments. `/steward` covers that.
- Writing feature code. The skill writes only in-between file versions, stubs, and flag wiring.
- Video recording. Screenshots are enough.
- GitHub's native stacked PRs (`gh stack`). They can't use a feature branch as the bottom of a stack.

## Anti-goals

These outcomes count as failures even if the PRs open:

- A PR that breaks CI, the build, or the running app on the target branch when merged.
- Tests that land in a different PR from the code they cover.
- A split made only to hit a line count, where a piece can't stand alone.
- Lost work. The top of the stack must match the original change, apart from approved additions.
- Running a command that a permission rule denies by another route, such as `gh stack submit` pushing when `git push` is denied.

## Constraints

Verified on 2026-12-22 unless marked otherwise.

- **Permissions.** The engineer's `~/.claude/settings.json` has 101 deny rules. They include `git push`, `git rebase`, `git restore`, `gh pr create`, `gh pr edit`, `gh extension install`, and `gh api` with write flags.
- **Tooling.** `gh` isn't installed in the engineer's WSL environment.
- **Interactive git.** The agent can't drive interactive git modes such as `git add -p` or `git stash -p`.
- **Target branch.** Stacks usually target a feature branch, not `main`.
- **CI in bat-admin-dashboard.** `lint.yml`, `next-build.yml`, `unit-testing.yml`, and `pull-request-hygiene.yml` run on every PR whatever its base. The hygiene check requires a Jira key at the start of the title and a filled-in `Description` section. `release.yml` runs only on pushes to `main` and `prod`.
- **Env vars in bat-admin-dashboard.** They're registered in `src/config/environment-variables.json` and checked by `src/config/validate-environment.cjs` during the Amplify build. Next.js inlines `NEXT_PUBLIC_` values at build time.
- **Local login in bat-admin-dashboard.** The earlier figma-to-react session couldn't take screenshots because the app redirected to the local WordPress login, and the agent doesn't sign in for the user. `.env.local.example` documents `NEXT_PUBLIC_DEVTEST_COGNITO_REFRESH_TOKEN` as a local-dev login override. TODO(verify): does setting it avoid the redirect?
- **Image uploads.** `gh pr create --attach` uploads images into a PR body. It was added in September 2026 and has a 10 MB limit per image. GitHub has no other documented API for PR image uploads.

## Approaches

| | Approach | Trade-off |
|---|---|---|
| A | **Split after the build.** Works on any diff. | The skill must write in-between file versions that never existed. |
| B | **Plan up front, build one layer at a time** inside figma-to-react. | No code is invented at split time, but it can't handle an existing diff. |
| C | **A plus a draft layer plan** from figma-to-react. | Fewer in-between versions, but ties the split to figma-to-react. |
| D | **One PR with a curated commit series.** | Simple, but CI runs only on the head and the whole change lands in one merge. |
| E | **A feature branch with no flags.** | No flag code, but the final merge to `main` is large. |
| F | **Smaller tickets before the build.** | Small diffs from the start, but depends on human planning first. |

**Chosen: A, with optional hints.** The engineer wants the split to be independent of figma-to-react. The skill accepts an optional handoff file from any producer, and figma-to-react gains a step that writes one. The split must work without it. D and E break the rule that each merge lands working. B can't re-split an existing diff such as PR 704. F happens before any agent runs. The skill may suggest F for very large epics, but F isn't part of the skill.

## Decisions

The engineer made these decisions during brainstorming:

- The split is independent of figma-to-react. figma-to-react output only helps.
- Stacks target a feature branch by default.
- Unfinished UI that depends on a backend that hasn't shipped stays behind an env flag. Each layer is marked inert, flagged, or live.
- Visual proof is screenshots only, with a numbered series for the last visual layer.
- The skill checks permissions before anything else. For each gap, it asks where to put a manual step and how to handle it.
- PRs chain by base branch. `gh stack` isn't used.
- Updating the stack is a separate invocation of the skill that the engineer starts by hand.
- The stack worktree gets the engineer's ignored env files as symlinks. The skill never reads their values.
- Building the skill includes a local trial run on PR 704 that stops before any push.
- The line count is a budget, not a hard rule. The sources for the thresholds are recorded in the skill.
- The engineer approves the plan before any branch is built.
- A file can change in more than one layer. A layer can land a minimal version of a component, such as one that renders a single element or uses placeholder handlers, as long as a later layer replaces it.

## Design

### Skill layout

Proposed layout. The builder may restructure the reference files.

```text
skills/pr-organizer/
  SKILL.md                         # modes, main-mode steps, update-mode steps
  references/
    permission-preflight.md        # capability table, probes, manual-step options
    planning.md                    # analysis, layering rules, sizing budget, plan format
    verification-checklist.md      # P0/P1/P2 checks with commands
    pr-body.md                     # PR title and body format
    handoff-format.md              # optional input any producer can write
```

The skill is generic. Repo-specific facts, such as CI commands, the PR template, and env-var registration, are discovered at runtime. bat-admin-dashboard appears only as an example.

### Local state

The skill keeps its state under `$(git rev-parse --git-common-dir)/pr-organizer/<stack-slug>/`. Files there can't be committed, and every worktree of the repo sees them. The directory holds:

- `stack.json`: the stack record (see [Stack record](#stack-record))
- `plan.md`: the approved plan
- `screenshots/`: captured images
- the handoff file, if the producer wrote it here

### Main mode

#### 1. Permission preflight

Before anything else, check each capability without side effects. Never probe by attempting a write, such as a test push.

| Capability | Needed for | Check |
|---|---|---|
| Create branches, commit, add worktrees, merge | Building layers | Settings rules |
| `git push` | Publishing branches, creating the feature branch on the remote | Settings rules |
| `gh` installed and authenticated | PRs and attachments | `command -v gh`, `gh auth status` |
| `gh pr create` and `--attach` | Opening PRs with screenshots | Settings rules, `gh pr create --help` |
| `gh pr edit` | Changing a PR's base in update mode | Settings rules |
| Write access to the repo | Pushing and opening PRs | `gh api repos/<OWNER>/<REPO> --jq .permissions` (read-only) |
| Install dependencies in a worktree | Running checks per layer | Settings rules |
| Symlink the engineer's ignored env files into the worktree | Running the app and checks in the worktree | Settings rules; ask the engineer before linking |
| Browser automation connected | Screenshots | The agent's browser tool status |
| App reachable without a login prompt | Screenshots | The repo's documented local login override is set (checked without reading its value), or ask |

For Claude Code, read the permission rules from `~/.claude/settings.json`, `.claude/settings.json`, and `.claude/settings.local.json`. For an agent without readable rules, ask the engineer. Report each capability as **available**, **blocked by a rule**, **tool missing**, or **unknown**. Auto mode and organization policy can block more than the files show, so a passing check means "probably allowed."

For each gap, ask two things and record the answers in the plan:

- **Where** the manual step goes: at the point it's needed, or batched into one handoff at the end. Default: batched.
- **How** to handle it:
  - a script the skill writes and the engineer runs, such as `push-stack.sh`
  - one `bash` block per command
  - a narrow allow rule the engineer adds for this run, such as pushes to this stack's branches only
  - skip it and record the gap in the PR body, such as "Screenshots pending"

#### 2. Input preflight

| Input | Required | Default or source |
|---|---|---|
| Changes: uncommitted work, a branch or commit range, or a PR number | Yes | Uncommitted work in the current checkout |
| Target branch | Yes | Ask. Usually a feature branch. Check whether it exists on the remote with `git ls-remote --heads origin <BRANCH>`. |
| Requirements or acceptance criteria | No | Jira ticket, spec files, or a pasted list |
| Handoff file | No | A path the engineer gives, or `pr-organizer/` under the git common dir |
| Jira key | Yes, if the repo's PR check requires one | Handoff file, branch name, or ask |
| Preview env for the target branch | No | Ask. It decides whether flags matter before the merge to `main`. |
| Merge method for the target branch | No | Ask, or read it from the repo settings. Update mode needs it. |

If the requirements are missing, ask for them. Don't infer intent from the code alone.

#### 3. Snapshot

Save the full change as a commit without touching the engineer's index or working tree. For uncommitted work, including untracked files that aren't ignored:

```bash
GIT_INDEX_FILE=<TMP_INDEX> git add -A
TREE=$(GIT_INDEX_FILE=<TMP_INDEX> git write-tree)
git update-ref refs/pr-organizer/<STACK_SLUG>/snapshot "$(git commit-tree "$TREE" -p HEAD -m 'pr-organizer snapshot')"
```

`<TMP_INDEX>` is a path to a temporary index file, and `<STACK_SLUG>` is the stack's short name. For a branch or PR, the snapshot is its head commit. Record the target branch's head commit as the base, and use the merge base when the changes started from an older commit.

#### 4. Analyze

- Run the repo's CI commands on the snapshot first, as a baseline. If the original change fails a check, or code reading shows it wouldn't run on the target branch, list the fix under "Fixes to the original" in the plan. Don't build until the engineer approves it. (Claude's call; not yet confirmed by the engineer.)
- Classify each changed file:
  - **source**
  - **test**
  - **generated:** lockfiles, snapshots, generated types, build output
  - **low-effort:** fixture data, and pure renames detected with `git diff -M`
- Map each test file to the source it covers. Trace imports to find dependencies between files.
- Read requirement IDs from the handoff file, the requirements, and code comments, such as `DTE-REQ-007`.
- Mark each piece:
  - **inert:** nothing renders or calls it yet
  - **flagged:** reachable only when a flag is on
  - **live:** user-visible as soon as it merges
- Decide which flags are needed. A piece needs a flag when it's visible and depends on something that hasn't shipped, such as a backend endpoint.

#### 5. Plan, then wait

Layering rules:

1. Dependency upgrades and shared-component changes come first.
2. Pure refactors that don't change behavior get their own layer, and existing tests prove them.
3. Inert layers come before the layers that use them.
4. Each visible feature is its own layer, flagged when needed.
5. Tests land in the same layer as the code they cover.
6. A file may change across layers. A lower layer may hold a minimal version that a higher layer replaces.
7. Never split only to meet the size budget.

**Sizing budget.** Count additions plus deletions from `git diff --numstat`. Leave out generated files, and report low-effort files separately. Include tests in the count, so the budget never pushes tests out of a PR.

| Layer size | Required |
|---|---|
| Up to 400 lines | Nothing |
| 401 to 800 lines | The plan and the PR body say why it isn't split |
| Over 800 lines | Propose a split, or name why a split is worse, such as an atomic migration or a mechanical rename |

Why these numbers: Google's engineering practices call about 100 lines reasonable and about 1,000 usually too large. The SmartBear/Cisco study found that review quality drops past 200 to 400 lines. The skill states this reasoning in `references/planning.md`, so the agent can quote it when it explains a budget exception.

**Plan contents.** For each layer:

- branch name and PR title
- files, and which ones get an in-between version
- requirements covered
- tests added, or the existing tests that cover it
- release state, and the flag if any
- line counts: source, test, and low-effort
- screenshot plan
- why it's a separate layer

For the whole stack:

- why the layers come in this order
- budget exceptions
- manual steps from the permission preflight
- new code that isn't in the snapshot, such as a flag helper
- fixes to the original: failures from the baseline check and how each will be fixed

New code and fixes to the original together make up the **approved additions** that verification check 1 allows.

Save the plan to `plan.md` and present it in chat. Don't build anything until the engineer approves it.

**Branch names** follow the repo's convention. In bat-admin-dashboard that's `<JIRA_KEY>-<slug>`, so a layer branch would be `<JIRA_KEY>-<N>-<slug>`. **PR titles** start with the Jira key and the layer's position, such as `BAT-8705 [2/7] Status chip for QA checks`.

#### 6. Build

1. Create one worktree for the stack, outside the engineer's checkout, and install dependencies there.
   - Symlink the engineer's ignored env files, such as `.env.local`, from their checkout into the worktree. Find them with `git ls-files --others --ignored --exclude-standard`, filtered to env files. Never read, print, or copy their values. The links match the same ignore rules, so they can't be committed. (Decided by the engineer.)
2. For each layer, in order:
   1. Create the layer's branch from the branch below it. The bottom layer branches from the base commit.
   2. Copy whole files from the snapshot with `git checkout <SNAPSHOT> -- <PATHS>`.
   3. Write in-between versions, stubs, and flag wiring.
   4. Run the commands the repo's CI runs, such as lint, typecheck, tests, and build. Follow the engineer's and the repo's instructions for running tests, such as worker limits. Run one layer's checks at a time.
   5. Commit with a message that describes the layer.
3. If a check fails because of an in-between version, a stub, or flag wiring, fix it in that layer and rerun that layer's checks. If the fix belongs in a lower layer, fix it there and merge it up. If a check fails because of code from the snapshot that the baseline missed, pause the build and ask the engineer before changing it. (Claude's call; not yet confirmed by the engineer.)

Stubs follow the repo's lint rules. For example, if the repo forbids `console.log`, a placeholder handler uses the repo's logger.

#### 7. Screenshots

For each visual layer, check out the layer in the worktree, run the app with its flag on, open the affected view, and capture it. The last visual layer gets a numbered series that walks through the flow, with a caption on each image. Save the images to `screenshots/`. Never commit them.

If the app needs a sign-in, use the repo's documented local login override when the engineer has set it. Otherwise ask the engineer to sign in once in the browser tab. Never enter credentials.

#### 8. Verification checklist

Report each item as passed, failed, or skipped, with the evidence.

| # | Check | Priority |
|---|---|---|
| 1 | The top layer's tree matches the snapshot, apart from the approved additions: `git diff --stat <SNAPSHOT> <TOP_BRANCH>` | P0 |
| 2 | Each layer passed the repo's CI commands | P0 |
| 3 | Each flagged entry point is hidden when its flag is unset, and a test covers the off state | P0 |
| 4 | No stack state, handoff file, screenshot, `.env` file, or env-file symlink is committed | P0 |
| 5 | Each layer's files match the approved plan | P0 |
| 6 | Each layer that changes source ships tests, or the plan names the existing tests that cover it | P1 |
| 7 | Each visual layer has screenshots, and the last visual layer has the series | P1 |
| 8 | Each layer over 400 lines has its justification in the PR body | P1 |
| 9 | PR titles and bodies pass the repo's PR checks, such as a Jira key and required template sections | P1 |
| 10 | No stub from a lower layer survives in the top layer unless the plan approved it | P1 |
| 11 | Each flag is registered the way the repo registers env vars, and the report names its removal trigger | P2 |

Fix P0 and P1 failures before publishing. A P2 failure is either fixed or recorded in the report with the reason.

#### 9. Publish

Push the branches and open the PRs through the manual steps agreed in the permission preflight. The bottom PR targets the target branch. Each later PR targets the branch below it.

The PR body fills the repo's template first. It then adds these sections:

- **Stack:** every PR in order, with links, marking this one
- **Why this is its own PR**
- **Release state:** inert, flagged (with the flag name and how to turn it on), or live
- **Size:** source, test, and low-effort lines, plus the budget justification if needed
- **Screenshots:** attached with `gh pr create --attach`, or "Screenshots pending" if that step is manual

The bottom PR also carries a summary of the whole plan.

The Stack section needs PR numbers, but the PRs above a given PR don't exist yet when it's opened. Whoever publishes, the agent or the engineer's script, first creates every PR bottom-up with branch names in the Stack section. Then it edits each body to replace the branch names with links. If `gh` isn't available, the Stack section keeps the branch names, and a later update-mode run adds the links. (Claude's call; not yet confirmed by the engineer.)

#### 10. Report

Report:

- the PRs opened, or the commands and script waiting for the engineer
- the checklist results
- the manual steps left
- the flags, with their removal triggers
- the update-mode command to use after review

### Stack record

`stack.json` holds:

- the stack slug and Jira key
- the target branch and base commit
- the snapshot ref
- each layer: its branch, PR number, base branch, release state, and flag
- the manual-step choices
- the merge method

If the file is missing, update mode rebuilds what it can from the PR base branches.

### Update mode

The engineer starts it by hand, for example "update the stack: fix X in layer 3" or "layer 1 merged, resync the stack."

1. Run the permission preflight again.
2. Load the stack record.
3. Do one of these:
   - **Review fix:** apply the change to the named layer and run that layer's checks.
   - **Layer merged:** fetch the target branch. If the merge was a squash, merge the target branch into the next layer, then change that PR's base to the target branch. `gh pr edit` is a manual step if it's denied.
   - **Target branch moved:** merge it into the bottom layer.
4. Merge the changed layer up through each layer above it, in order, rerunning each layer's checks. Use merges, never rebase.
5. Rerun the verification items that apply: 2, 3, 6, 9, and 10.
6. Hand over the push step, and update the stack record.

### Handoff file format

Any producer can write this optional Markdown file. Each section is optional.

```markdown
# Handoff: <topic>

## Requirements
- DTE-REQ-003: The Text pill opens Document text; the magnifying glass opens Classification.

## Decisions
- D7: Upgrade bat-common-react to 2.9.0 in its own commit.

## Release state
| Flag | Entry points it hides | Default | Remove when |
| --- | --- | --- | --- |
| NEXT_PUBLIC_FEATURE_DOCUMENT_TEXT | Gallery search field, Text pill, Image Details tabs | Off | The gallery service ships the document-text endpoint |

## Placeholders
- src/modules/gallery/api/document-text-fixture.ts: dev-only fixture; delete when the endpoint ships.

## Verification
- Lint, typecheck, and 666 unit tests passed. Not checked: visual comparison with Figma.
```

### Changes to figma-to-react

1. **Preflight record section 7, "Release state."** It lists each flag, the entry points it hides, its default, and when to remove it. It asks a question when UI is visible and depends on something that hasn't shipped.
2. **Step 14 handoff.** Write the handoff file in the format above to `pr-organizer/` under the git common dir. Tell the engineer they can run PR Organizer on the changes.
3. **Implementation rules.** Gate entry points, not logic, behind the agreed flag. Add one test for each flagged entry point with the flag off.

The batdev plugin's copy of figma-to-react is identical to this repo's copy today. Syncing it is a separate step.

## Worked example: PR 704

This is the split the skill should arrive at, or one close to it. Line counts are approximate.

| # | Layer | Release state | Lines | Screenshots |
|---|---|---|---|---|
| 1 | `bat-common-react` 2.9.0 upgrade and `toaster.tsx` type fix | Live | ~12 (+123 lockfile) | None |
| 2 | Status chip and QA chip colors, plus a chip test (PR 704 has none) | Live | ~150 | Yes |
| 3 | Shared visibility selectors, with 6 call sites updated; no behavior change | Live | ~150 | None |
| 4 | Document-text types, API, fixture, search util, `useDocumentText`, store search state, Select All change, and tests | Inert | ~570 (110 is fixture text) | None |
| 5 | Flag helper and gallery search field, with no-match and error states | Flagged | ~320 | Yes |
| 6 | Image Details tabs, status states, and the Text pill | Flagged | ~350 | Yes |
| 7 | Document text panel: in-image search, highlights, Copy All, match navigation | Flagged | ~420 | Numbered series |

Layer 4 exceeds 400 lines, so its PR says why. 110 of its lines are fixture text, and splitting off the search util would leave a layer that does nothing on its own. `zoomed-image-modal.tsx` changes in both layers 6 and 7.

## Acceptance: trial run on PR 704

Building the skill includes a local trial run on PR 704. (Decided by the engineer.)

- **Input:** the local branch `pr-704-readonly` in bat-admin-dashboard, which holds PR 704's head commit. The target is `origin/main`, PR 704's own base, because no feature branch exists for it.
- **Scope:** run main mode from the permission preflight through verification, then stop. Don't push, open PRs, or change anything on the remote. Write the publish script and PR bodies, but don't run them.
- **Isolation:** do all the work in the stack's worktree. Leave the engineer's bat-admin-dashboard checkout, its current branch, and its uncommitted files untouched.
- **Done when:**
  - every P0 and P1 verification item passes, or is skipped with a reason the engineer accepts
  - the split has the same layer boundaries as the worked example. Line counts can differ, and any other difference needs a reason in the plan.
  - the screenshots are captured, or the report names the blocker. Either way, the report says whether the local login override avoided the redirect.
- **Also test update mode:** make one small change to a lower layer of the trial stack and run update mode to merge it up. This proves the merge-up path without needing a remote.

## Left to the builder

- Splitting the reference files, and the wording of `SKILL.md`.
- Detecting generated files beyond lockfiles and snapshots.
- Whether to reuse one dev server across layers when taking screenshots.
- The exact schema of `stack.json`.
- How to present the plan when it has more than about 8 layers.

## Sources

- [Google engineering practices: small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)
- [SmartBear: best practices for peer code review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/)
- [GitHub: stacked pull requests](https://docs.github.com/en/pull-requests/reference/stacked-pull-requests)
- [GitHub changelog: GitHub CLI media in issues and pull requests](https://github.blog/changelog/2026-09-01-github-cli-media-in-issues-pull-requests-and-comments)
- [GitHub: attaching files with GitHub CLI](https://docs.github.com/en/github-cli/github-cli/attaching-files-with-github-cli)
