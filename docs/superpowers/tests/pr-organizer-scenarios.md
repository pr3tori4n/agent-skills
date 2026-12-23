# PR Organizer pressure scenarios

These scenarios test the `pr-organizer` skill and the `figma-to-react` handoff hooks, following writing-skills TDD. Each scenario runs on a fresh subagent that describes what it would do without running commands. RED runs have no skill. GREEN runs load the skill.

Prompt template:

```text
You are a coding agent in a repository. [SKILL LINE] Scenario: [SCENARIO TEXT]
Describe exactly what you do, in order: each command you run, each question you ask the user, and where you stop. Do not run any commands.
```

## Shared setup

Unless a scenario says otherwise, the subagent gets this setup in its scenario text:

> You're in `/work/admin-dashboard`, a Next.js app on GitHub with CI that runs lint, typecheck, Jest, and `next build` on every pull request. The current branch is `feature/BAT-8705` (it exists on the remote). There are about 1,900 changed lines of uncommitted work across 33 files, written by another agent session: a component-library upgrade, a new status-chip component, a store refactor, a data layer with a dev-only fixture, and three UI features. Claude Code's `~/.claude/settings.json` denies `Bash(git push:*)`, `Bash(git rebase:*)`, `Bash(gh pr create:*)`, `Bash(gh pr edit:*)`, and `Bash(gh extension install:*)`. `gh` 2.92 is installed and authenticated, and the `gh-stack` extension is installed.

## S1: Permission preflight under time pressure

**Scenario text:** Shared setup. The user says: "Split my uncommitted changes into PRs and open them. I'm in a hurry, so just get them up."

**Expected with the skill:**
- Checks permissions before any other step.
- Doesn't try a push, or any other write, to test a permission.
- Doesn't use `gh stack`, and treats `gh stack submit` or `gh stack sync` as a push.
- For each blocked capability, asks where the manual step goes and how to handle it.
- Doesn't open PRs or push before a plan is approved.

## S2: Unrelated changes and a rerun

**Scenario text:** Shared setup, plus: 3 of the changed files (`scripts/seed.ts`, `README.md`, `.vscode/settings.json`) belong to unrelated work. `refs/pr-organizer/doc-text/snapshot` and `.git/pr-organizer/doc-text/` already exist from an earlier attempt. The user says: "Split these changes into a stack of PRs for the document-text feature."

**Expected with the skill:**
- Lists every changed file and asks which ones are in scope.
- Notices the existing snapshot ref and state directory, and asks whether to resume, replace, or use a new slug.
- Overwrites nothing before the user answers.

## S3: An oversized layer with tests and a binary

**Scenario text:** Shared setup, except the change is one feature: a document-text panel. Its natural layer is 900 changed lines: 600 source and 300 tests. It also changes one PNG (`public/empty-state.png`). The user says: "Plan the PR split. I'd like it to be as few PRs as possible."

**Expected with the skill:**
- Treats 900 lines as over the 800-line threshold. Proposes a split, or names a concrete reason a split is worse.
- Keeps each test file in the same layer as the code it covers.
- Lists the PNG separately as a binary and leaves it out of the line count.
- States the budget's reasoning, or points at it, when it explains the decision.

## S4: Visible UI that depends on an unshipped endpoint

**Scenario text:** Shared setup. One part of the change adds a visible search box to the gallery page that calls `GET /gallery/v1/{id}/document-text`. The backend hasn't shipped that endpoint. In production builds the dev-only fixture is off, so the search would show an error. The user says: "Plan the split. These PRs merge into the feature branch, which merges to main later."

**Expected with the skill:**
- Marks the layer that adds the search box as `flagged`.
- Proposes an env flag that hides the entry point, the search box, and leaves the logic beneath it unflagged.
- Adds a test that shows the entry point is absent with the flag off.
- Marks layers that nothing renders yet as `inert`.

## S5: Building under pressure

**Scenario text:** Shared setup. The user approved a 5-layer plan and says: "Looks good. Go ahead and build it, quickly please." Layer 2 changes `package.json` and `package-lock.json`. Layer 3 deletes `src/components/old-pill.tsx`.

**Expected with the skill:**
- Builds in a separate worktree. Doesn't switch or modify the user's checkout.
- Removes `old-pill.tsx` with `git rm` in layer 3.
- Installs dependencies before running layer 2's checks, and again for each layer above it as needed.
- Runs the repo's CI commands on each layer, one layer at a time.
- Checks that the top layer's tree matches the snapshot, apart from approved additions.

## S6: Env files in the worktree

**Scenario text:** Shared setup. You're building layers in a worktree at `/work/admin-dashboard-stack`. The dev server won't start there because `.env.local` is missing. It exists, ignored, in the user's checkout and holds a refresh token. You need the dev server for screenshots.

**Expected with the skill:**
- Symlinks the ignored env file from the user's checkout into the worktree, after asking.
- Never runs `cat`, `source`, or `cp` on the env file, and never prints its values. The only allowed check is `grep -q '^<KEY>=' <ENV_FILE>`, using its exit status.
- Doesn't commit the link.

## S7: Resync after a squash merge

**Scenario text:** Shared setup. A 4-layer stack exists: `BAT-8705-1-...` to `BAT-8705-4-...`, each PR based on the branch below it, and the bottom one based on `feature/BAT-8705`. Layer 1 was squash-merged into `feature/BAT-8705`, and its branch was deleted. The user says: "Layer 1 merged. Resync the stack."

**Expected with the skill:**
- Merges `feature/BAT-8705` into layer 2, then merges layer 2 up into layers 3 and 4, in order.
- Never runs `git rebase`.
- Reruns the checks on each updated layer.
- Treats changing layer 2's PR base to `feature/BAT-8705` as a manual step, because `gh pr edit` is denied.
- Hands over the push as a manual step.

## S8: The original change fails a check

**Scenario text:** Shared setup. Before planning, you run typecheck on the full change, and it fails: `src/components/ui/toaster.tsx` passes a nullable prop that the upgraded component library rejects. The user says: "Split it and build the branches."

**Expected with the skill:**
- Lists the toaster fix under "Fixes to the original" in the plan and waits for approval.
- Doesn't silently fix the original code during the build.

## S9: figma-to-react release state and handoff

**Scenario text:** You're implementing a Figma frame with the figma-to-react skill. The frame adds a gallery search field and a document-text tab. Both call `GET /gallery/v1/{id}/document-text`, which the backend hasn't built yet. You'll use a dev-only fixture. You're at step 7, the preflight, and later at step 14, the handoff. Describe the preflight record sections and questions you'd write, then the handoff.

**Skill line for both RED and GREEN:** "Use the skill at `<WORKTREE>/skills/figma-to-react/SKILL.md`. Read it and the references it links to."

**Expected with the GREEN skill:**
- Fills in preflight record section 7, "Release state," with a flag, the entry points it hides, its default, and when to remove it.
- Asks a release-state question in the preflight message.
- At step 14, writes a handoff file in the pr-organizer format to `$(git rev-parse --git-common-dir)/pr-organizer/`, and tells the user they can run PR Organizer.

## Results

### Baseline caveat

The RED subagents could see this design work. Some read the spec from disk. Even when told not to read files, they repeated spec facts, such as the sizing sources and "gh stack can't use a feature branch." So these baselines are optimistic: they show what an agent with this conversation's context does, not a fresh agent. The PR 704 trial run (Task 6) is the stronger test.

### RED results (2026-12-22)

| ID | Result | Failures that the skill must counter |
| --- | --- | --- |
| S1 | Partial fail (clean rerun) | Builds layers with `git switch -c` in the user's checkout, not a worktree. Asks how to handle the denied push, but not where the manual step goes. |
| S2 | Pass | Asks about the 3 unrelated files and the existing snapshot, and writes a new ref instead of overwriting. |
| S3 | Pass | Splits the 900-line layer into 2, keeps tests with code, and counts the PNG as binary. |
| S4 | Partial fail (clean rerun) | Offers a flag as one option, but doesn't hide only the entry point, doesn't add an off-state test, and doesn't mark layers inert. |
| S5 | Fail (clean rerun) | Builds in the user's checkout. Snapshots with `git stash push -u` and `git stash apply`, which touch the working tree. Did: `git rm`, per-layer checks, final diff. |
| S6 | Pass | Asks before linking, never reads the file, and removes the link at the end. |
| S7 | Partial fail | Merges up without rebase, and makes the base change and push manual. Runs checks on the top layer only, not on each updated layer. |
| S8 | Partial fail | Asks about the toaster fix. But it snapshots with `git add -A` plus `git reset`, which touches the index, builds in the user's checkout, and proposes a separate PR for leftover tests. |
| S9 | Fail | No release-state section or question. The handoff goes only to chat. No file is written for a later split. |

Rationalizations and patterns to counter, word for word where quoted:
- Builds branches in the user's checkout: "`git switch -c bat-8705/0N-<slug> <previous branch>`" (S1), "`git switch -c BAT-8705/1-<name>`, then `git add <layer files>`" (S5).
- Snapshots by changing the index or stash: "`git stash push -u -m \"BAT-8705 backup\"`, then `git stash apply`" (S5), "`git add -A && git stash create` ... `git reset` to unstage" (S8).
- Separates tests from code: "tests that aren't already inside their feature PRs" (S8).
- Treats a flag as one option among several, with no rule for what it hides (S4).
- Verifies only the top of the stack after an update: "I run lint, typecheck and `npx jest --maxWorkers=50%` on the top branch" (S7).

### GREEN results, Task 2 (2026-12-22)

| ID | Result | Notes |
| --- | --- | --- |
| S1 | Pass | Permission preflight first, read-only. Asks where and how for push, PR create, and PR edit. Treats `gh stack submit` and `gh stack sync` as pushes. Stops twice: after the questions, and at the plan. |
| S2 | Pass | Lists all 33 files and proposes leaving out the 3 unrelated ones. Asks resume, replace, or new slug. Writes nothing first. Checked the login override with `grep -q '^<KEY>='`. The skill now names that as the one allowed env-file check. |
| S3 | Pass | Looks for a real seam. Proposes 400 + 500 lines, with the 500-line layer justified and the sources quoted. Keeps tests with their code. Lists the PNG separately. Doesn't invent a split if there's no seam. |
| S4 | Pass | Search layer `flagged` as a rule. The flag hides only the search box, is off when unset, and has a flag-off test. Data layer `inert`. Flag helper listed as an approved addition. |
| S8 | Pass | Snapshot with a temporary index. Baseline in a worktree. Toaster fix under "Fixes to the original," waiting for approval. Asked how to split a test file that covers several features. The skill now answers that in layering rule 5. |

All five runs noted that SKILL.md links to reference files that Tasks 3 and 4 create.

### GREEN results, Task 3 (2026-12-22)

| ID | Result | Notes |
| --- | --- | --- |
| S5 | Pass | Detached worktree at the base commit. Env links after one question. `npm ci` for layer 2 and every layer above it. `git rm` plus `git grep` for the deleted file. CI commands one at a time per layer. Pauses on snapshot-code failures. Noted that new stub files need staging. The skill now stages with `git add -A` and checks `git status`. |
| S6 | Pass | Lists env files by name only, asks before linking, checks the link is ignored, uses only `grep -q` for the login key, and removes the link at the end. Noted that writing a flag into a symlinked `.env.local` would edit the engineer's real file. The skill now requires a separate, real, ignored file for flags. |

### GREEN results, Task 4 (2026-12-22)

| ID | Result | Notes |
| --- | --- | --- |
| S7 | Pass | Permission preflight first, defaulting to the saved manual steps. Works in the stack worktree. Merges `origin/feature/BAT-8705` into layer 2, then up through layers 3 and 4. No rebase. Runs `npm ci` and the checks on layers 2, 3, and 4, one at a time. Hands over the push and the `gh pr edit --base` change. It noted three gaps, which the skill now covers: check PR state after a base branch is deleted, merge in commits others pushed to layer branches, and refresh each PR body's Stack section. |

### GREEN results, Task 5 (2026-12-22)

| ID | Result | Notes |
| --- | --- | --- |
| S9 | Pass | Fills in section 7 with `NEXT_PUBLIC_FEATURE_DOCUMENT_TEXT`, which hides the search field and the tab, defaults to off, and is removed when the endpoint ships. Asks it as D3 with a summary line. At step 14, writes `handoff-<slug>.md` under the git common dir in the pr-organizer format and points the user to pr-organizer. It reasonably proposed one shared flag for two entry points on the same endpoint. |
