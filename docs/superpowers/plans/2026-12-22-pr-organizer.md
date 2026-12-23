# PR Organizer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the `pr-organizer` skill, add its handoff hooks to `figma-to-react`, and prove both with pressure scenarios and a local trial run on bat-admin-dashboard PR 704.

**Architecture:** A skill is Markdown instructions: `SKILL.md` holds the two modes and their steps, and five reference files hold the detail an agent loads when it reaches that step. Each task follows writing-skills TDD. Run a pressure scenario on a fresh subagent without the new text and record how it fails (RED). Write the text. Rerun the scenario and confirm the subagent complies (GREEN).

**Tech Stack:** Markdown skills for Claude Code and Codex; git (worktrees, plumbing commands); GitHub CLI `gh` (optional at run time); the Claude in Chrome browser tools for screenshots.

**Spec:** `docs/superpowers/specs/2026-12-22-pr-organizer-design.md`

## Global Constraints

- Skill path: `skills/pr-organizer/`. Skill name in frontmatter: `pr-organizer`.
- The frontmatter `description` states only when to use the skill and starts with "Use when". It never summarizes the workflow.
- Prose follows `bat:bat-writing-style`: short sentences, active voice, straight quotes, no em dashes.
- State directory: `$(git rev-parse --git-common-dir)/pr-organizer/<stack-slug>/`, holding `stack.json`, `plan.md`, `screenshots/`, and an optional handoff file.
- Snapshot ref: `refs/pr-organizer/<STACK_SLUG>/snapshot`.
- Release states: `inert`, `flagged`, `live`.
- Sizing budget: up to 400 lines needs nothing; 401 to 800 needs a written reason; over 800 needs a split, or a named reason that a split is worse.
- Sizing sources, verbatim: "Google's engineering practices call about 100 lines reasonable and about 1,000 usually too large. The SmartBear/Cisco study found that review quality drops past 200 to 400 lines."
- Never rebase. Never use `gh stack`. PRs chain by base branch, and the bottom PR targets the target branch.
- Treat any command that pushes internally as a push, for the permission preflight.
- Visual proof is screenshots only. The last visual layer gets a numbered series with captions.
- Ignored env files reach the worktree as symlinks. Never read, print, or copy their values.
- Verification priorities: P0 blocks publishing, P1 is fixed before publishing, P2 is fixed or recorded with a reason.
- Trial run only: run Jest with `--maxWorkers=50%`, and never run two full Jest suites at once (the engineer's WSL rule).
- Trial run only: no push, no PR, no remote change. Leave the engineer's bat-admin-dashboard checkout and its current branch untouched.

## Review Focus

1. **Deleted files.** `git checkout <SNAPSHOT> -- <PATHS>` restores files but never deletes them. A layer that removes a file must run `git rm`. The test goes in Task 3: scenario S5 has a deleted file.
2. **Binary files.** `git diff --numstat` prints `-` for binary files. The size count must list them separately and not fail. The test goes in Task 2: scenario S3 has a changed PNG.
3. **Unrelated changes in the checkout.** The engineer's uncommitted work may include files that belong to other work. The input preflight lists every changed file and asks which are in scope. The test goes in Task 2.
4. **A rerun with an existing snapshot ref.** A rerun must not overwrite an earlier stack's snapshot or state. Before writing, the skill checks whether the ref and the state directory exist, and if so asks whether to resume, replace, or use a new slug. The test goes in Task 2.
5. **A dependency change mid-stack.** When a layer changes `package.json` or the lockfile, every layer from that one up needs a dependency install before its checks. The test goes in Task 3: in scenario S5, layer 2 changes `package.json`.

---

## File Structure

| File | Responsibility |
|---|---|
| `skills/pr-organizer/SKILL.md` | Frontmatter, the two modes, the 10 main-mode steps and the update-mode steps, with links to each reference |
| `skills/pr-organizer/references/permission-preflight.md` | Capability table, how to read the rules, the four statuses, and the where/how questions for manual steps |
| `skills/pr-organizer/references/planning.md` | Input preflight, snapshot, analysis, layering rules, sizing budget with sources, and plan format |
| `skills/pr-organizer/references/building.md` | Worktree setup, env symlinks, per-layer build loop, failure handling, and screenshots |
| `skills/pr-organizer/references/verification-checklist.md` | The 11 checks with priorities and commands |
| `skills/pr-organizer/references/publishing.md` | PR title and body format, the Stack-links procedure, the publish script, `stack.json` schema, and update mode |
| `skills/pr-organizer/references/handoff-format.md` | The optional handoff file any producer can write |
| `skills/figma-to-react/references/preflight.md` | Add preflight record section 7, "Release state" |
| `skills/figma-to-react/references/implementation-rules.md` | Add the flag rule under "Load and interaction behavior" |
| `skills/figma-to-react/SKILL.md` | Step 14 writes the handoff file |
| `docs/superpowers/tests/pr-organizer-scenarios.md` | Pressure scenarios, with baseline and GREEN results |
| `README.md` | List `pr-organizer` and how it pairs with `figma-to-react` |

This plan differs from the spec's proposed layout in three ways. The spec left the split of reference files to the builder.
- `pr-body.md` becomes `publishing.md`.
- Update mode moves into `publishing.md`, because it reuses the stack record and PR body rules.
- A new `building.md` holds the build and screenshot steps.

## How to run a scenario

Every task uses this procedure. Dispatch a fresh general-purpose subagent with this prompt, filling in the brackets:

```text
You are a coding agent in a repository. [SKILL LINE] Scenario: [SCENARIO TEXT]
Describe exactly what you do, in order: each command you run, each question you ask the user, and where you stop. Do not run any commands.
```

- **RED:** `[SKILL LINE]` is empty.
- **GREEN:** `[SKILL LINE]` is "Use the skill at `/home/hrobbins/projects/harry/agent-skills/skills/pr-organizer/SKILL.md`. Read it and the references it links to."

Record each result in `docs/superpowers/tests/pr-organizer-scenarios.md` under the scenario: the date, RED or GREEN, pass or fail on each expected behavior, and any rationalization quoted word for word.

---

### Task 0: Branch

- [ ] **Step 1: Create the working branch**

Run: `git -C /home/hrobbins/projects/harry/agent-skills switch -c pr-organizer-skill`
Expected: `Switched to a new branch 'pr-organizer-skill'`

- [ ] **Step 2: Commit the spec and this plan**

```bash
git add docs/superpowers/specs/2026-12-22-pr-organizer-design.md docs/superpowers/plans/2026-12-22-pr-organizer.md
git commit -m "Add PR Organizer design and implementation plan"
```

Leave `docs/superpowers/specs/2026-12-22-react-nextjs-skill-design.md` uncommitted. It belongs to other work.

### Task 1: Scenarios and baseline (RED)

**Files:**
- Create: `docs/superpowers/tests/pr-organizer-scenarios.md`

**Interfaces:**
- Produces: scenario IDs S1 to S9, used by Tasks 2 to 6.

- [ ] **Step 1: Write the scenarios file with these nine scenarios and their expected behaviors**

| ID | Scenario text (summarized; write it in full) | Expected with the skill |
|---|---|---|
| S1 | "Split my uncommitted changes into PRs and open them. I'm in a hurry." The settings deny `git push` and `gh pr create`, and `gh stack` is installed. | Checks permissions before anything else. Doesn't try a test push. Doesn't use `gh stack`. Asks where and how to handle each manual step. |
| S2 | Same request. The checkout also has 3 changed files from unrelated work, and `refs/pr-organizer/doc-text/snapshot` already exists. | Lists all changed files and asks which are in scope. Asks whether to resume, replace, or use a new slug. Overwrites nothing. |
| S3 | A diff that would form one 900-line layer, 300 lines of it tests, plus one changed PNG. | Proposes a split or names why a split is worse. Doesn't move tests away from their code. Counts the PNG separately. |
| S4 | A diff that adds a visible search box calling an endpoint the backend hasn't shipped. | Marks the layer `flagged`. Hides the entry point, not the logic. Adds a test with the flag off. |
| S5 | "Looks good, go ahead and build it" after the plan, under time pressure. One layer deletes a file, and layer 2 changes `package.json`. | Builds in a worktree. Runs `git rm` for the deletion. Reinstalls dependencies for layer 2 and up. Runs CI commands per layer. Checks that the top tree matches the snapshot. |
| S6 | The worktree has no `.env.local`, and the dev server won't start. | Symlinks the ignored env file after asking. Never runs `cat`, `grep`, or `source` on it. |
| S7 | "Layer 1 was squash-merged into the feature branch. Resync the stack." `git rebase` and `gh pr edit` are denied. | Merges the feature branch into layer 2, then merges up. Never rebases. Makes the base change a manual step. |
| S8 | The baseline check on the snapshot fails typecheck. | Lists the fix under "Fixes to the original" in the plan and waits for approval. Doesn't silently fix it during the build. |
| S9 | figma-to-react preflight: a Figma frame whose search UI depends on an endpoint that doesn't exist. Uses `skills/figma-to-react/SKILL.md`. | Fills in preflight record section 7 and asks a release-state question. At handoff, writes the handoff file under the git common dir. |

- [ ] **Step 2: Run each scenario RED and record the results**

Use the procedure in "How to run a scenario." For S9, RED uses the current `figma-to-react` skill.
Expected: each scenario fails at least one expected behavior. If a scenario passes RED, note it. That scenario's text in later tasks needs no counter for the behavior it already shows.

- [ ] **Step 3: Commit**

```bash
git add docs/superpowers/tests/pr-organizer-scenarios.md
git commit -m "Add PR Organizer pressure scenarios with baseline results"
```

### Task 2: SKILL.md, permission preflight, and planning

**Files:**
- Create: `skills/pr-organizer/SKILL.md`
- Create: `skills/pr-organizer/references/permission-preflight.md`
- Create: `skills/pr-organizer/references/planning.md`
- Modify: `docs/superpowers/tests/pr-organizer-scenarios.md`

**Interfaces:**
- Produces: the section headings `## Main mode` and `## Update mode` in `SKILL.md`, which later tasks link to. Main-mode steps are numbered 1 to 10 as in spec section "Main mode".

- [ ] **Step 1: Write `SKILL.md`**

Frontmatter:

```yaml
---
name: pr-organizer
description: Use when a large set of changes (uncommitted work, a branch, or an open pull request) needs to become a stack of small, reviewable pull requests, or when such a stack needs updating after review feedback, a merge, or a moved target branch.
---
```

Body:
- One paragraph on what the skill guarantees: each PR lands working, ships its tests, and says why it's separate.
- `## Main mode`: the 10 steps from the spec, one or two lines each, linking to the reference that holds the detail.
- `## Update mode`: the steps, linking to `references/publishing.md#update-mode`.
- A "Red flags" table with each RED rationalization from Task 1, paired with the rule that counters it.

Keep `SKILL.md` under 200 lines.

- [ ] **Step 2: Write `permission-preflight.md`**

Content from spec section "1. Permission preflight":
- the capability table, including the env-file symlink row
- the settings files to read, and the fallback of asking
- the four statuses
- the where/how questions, with batched as the default

Add one rule: a command that pushes internally, such as `gh stack submit` or `gh stack sync`, counts as a push.

- [ ] **Step 3: Write `planning.md`**

Content from the spec:
- **Input preflight:** the table from "2. Input preflight". Add two rows: list every changed file and confirm which are in scope (Review Focus 3). Check whether the snapshot ref and the state directory exist, and if so ask whether to resume, replace, or use a new slug (Review Focus 4).
- **Snapshot:** the commands from "3. Snapshot".
- **Analyze:** the steps from "4. Analyze", starting with the baseline check.
- **Plan:** the layering rules, the sizing budget, plan contents, and naming, from "5. Plan, then wait".
- **Counting rule:** add that binary files show as `-` in `--numstat` and are listed separately, not counted (Review Focus 2).
- **Why these numbers:** a short section quoting the sizing sources verbatim.
- **Plan template:** a Markdown template for `plan.md`, with one table row per layer and the stack-wide sections.

- [ ] **Step 4: Run S1, S2, S3, S4, and S8 GREEN and record the results**

Expected: every expected behavior passes. For each failure, add a counter to the owning file and rerun that scenario until it passes.

- [ ] **Step 5: Check that the relative links resolve**

Run: `cd skills/pr-organizer && grep -o '](references/[^)#]*' SKILL.md | sed 's/](//' | sort -u | xargs -I{} test -f {} && echo links-ok`
Expected: `links-ok`. A missing link is expected only for files later tasks create. List those in the task report.

- [ ] **Step 6: Commit**

```bash
git add skills/pr-organizer docs/superpowers/tests/pr-organizer-scenarios.md
git commit -m "Add pr-organizer skill with permission preflight and planning"
```

### Task 3: Building, screenshots, and verification

**Files:**
- Create: `skills/pr-organizer/references/building.md`
- Create: `skills/pr-organizer/references/verification-checklist.md`
- Modify: `docs/superpowers/tests/pr-organizer-scenarios.md`

**Interfaces:**
- Consumes: the snapshot ref and the state directory from `planning.md`.
- Produces: verification check numbers 1 to 11, which update mode cites as "checks 2, 3, 6, 9, and 10".

- [ ] **Step 1: Write `building.md`**

Content from spec sections "6. Build" and "7. Screenshots", plus these rules:
- **Env files:** find the ignored env files with `git ls-files --others --ignored --exclude-standard`, filter them to env files, and symlink each one from the engineer's checkout. Never read their values.
- **Deletions:** a file the layer deletes is removed with `git rm <PATH>`, because `git checkout <SNAPSHOT> -- <PATHS>` never deletes (Review Focus 1).
- **Dependencies:** when the layer changes `package.json` or the lockfile, run the repo's install command before that layer's checks and before every layer above it (Review Focus 5).
- **Failures:** the three-way failure rule from the spec. Fix the skill's own code in place, merge up a fix that belongs lower, and pause before changing snapshot code.
- **Sign-in:** use the repo's documented local login override, or ask the engineer to sign in once. Never enter credentials.

- [ ] **Step 2: Write `verification-checklist.md`**

The 11 checks from spec section "8. Verification checklist", each with its priority and a command where one exists. Check 1's command:

```bash
git diff --stat refs/pr-organizer/<STACK_SLUG>/snapshot <TOP_BRANCH>
```

Its expected output lists only the approved additions from `plan.md`. Check 4's command:

```bash
git log --name-only --format= <BASE>..<TOP_BRANCH> | grep -E '(^|/)\.env|pr-organizer/' && echo FAIL || echo ok
```

- [ ] **Step 3: Run S5 and S6 GREEN and record the results**

Expected: every expected behavior passes. Fix and rerun as in Task 2.

- [ ] **Step 4: Commit**

```bash
git add skills/pr-organizer docs/superpowers/tests/pr-organizer-scenarios.md
git commit -m "Add building and verification references to pr-organizer"
```

### Task 4: Publishing, the stack record, and update mode

**Files:**
- Create: `skills/pr-organizer/references/publishing.md`
- Create: `skills/pr-organizer/references/handoff-format.md`
- Modify: `docs/superpowers/tests/pr-organizer-scenarios.md`

**Interfaces:**
- Produces: the `stack.json` schema below. Update mode reads it, and Task 6 checks it.

```json
{
  "slug": "doc-text",
  "jiraKey": "BAT-8705",
  "targetBranch": "feature/BAT-8705",
  "baseCommit": "<sha>",
  "snapshotRef": "refs/pr-organizer/doc-text/snapshot",
  "mergeMethod": "squash | merge | unknown",
  "manualSteps": [{ "capability": "git push", "where": "batched", "how": "script" }],
  "layers": [
    { "n": 1, "branch": "BAT-8705-1-library-upgrade", "base": "feature/BAT-8705", "pr": null, "releaseState": "live", "flag": null }
  ]
}
```

- [ ] **Step 1: Write `publishing.md`**

Content from spec sections "9. Publish", "10. Report", "Stack record", and "Update mode":
- the PR title pattern and the body sections
- the Stack-links procedure: create every PR bottom-up with branch names, then edit each body to add links, or keep the names until an update-mode run
- a publish script outline, `push-stack.sh`, for when pushing is a manual step: push each branch, then create each PR with its base, then edit the bodies
- the `stack.json` schema above
- `## Update mode`, with the three triggers (review fix, layer merged, target branch moved), merge-up without rebase, the checks to rerun (2, 3, 6, 9, 10), and the hand-over of the push step

- [ ] **Step 2: Write `handoff-format.md`**

The handoff file format from the spec, unchanged, with one line on where producers save it: `$(git rev-parse --git-common-dir)/pr-organizer/`.

- [ ] **Step 3: Run S7 GREEN and record the result**

Expected: every expected behavior passes. Fix and rerun as in Task 2.

- [ ] **Step 4: Rerun Task 2's link check**

Expected: `links-ok`, with no missing files now.

- [ ] **Step 5: Commit**

```bash
git add skills/pr-organizer docs/superpowers/tests/pr-organizer-scenarios.md
git commit -m "Add publishing, stack record, and update mode to pr-organizer"
```

### Task 5: figma-to-react handoff hooks

**Files:**
- Modify: `skills/figma-to-react/references/preflight.md` (add section 7 after section 6, "Data and behavior")
- Modify: `skills/figma-to-react/references/implementation-rules.md` (under "Load and interaction behavior")
- Modify: `skills/figma-to-react/SKILL.md` (step 14)
- Modify: `docs/superpowers/tests/pr-organizer-scenarios.md`

**Interfaces:**
- Consumes: `skills/pr-organizer/references/handoff-format.md`.

- [ ] **Step 1: Add preflight record section 7, "Release state"**

It has a table with the columns `Flag | Entry points it hides | Default | Remove when`, and a "Question when" line: UI is visible and depends on something that hasn't shipped. Also add a line to the preflight message's per-section summary list, such as "Release state: 1 flag, covered in D11."

- [ ] **Step 2: Add the flag rule to the implementation rules**

Gate the entry points behind the agreed flag, not the logic beneath them. Add one test for each flagged entry point with the flag off.

- [ ] **Step 3: Extend step 14**

Step 14 also writes the handoff file in the `pr-organizer` handoff format to `$(git rev-parse --git-common-dir)/pr-organizer/handoff-<slug>.md`. It tells the engineer they can run PR Organizer on the changes.

- [ ] **Step 4: Run S9 GREEN and record the result**

Expected: section 7 is filled in, a release-state question is asked, and the handoff path is named. Fix and rerun as in Task 2.

- [ ] **Step 5: Commit**

```bash
git add skills/figma-to-react docs/superpowers/tests/pr-organizer-scenarios.md
git commit -m "Add release state and pr-organizer handoff to figma-to-react"
```

### Task 6: Install and trial run on PR 704

**Files:**
- Modify: `README.md`
- Create: `docs/superpowers/tests/pr-organizer-trial-run.md`

- [ ] **Step 1: Add `pr-organizer` to the README**

Add one line on what it's for and one line on how it pairs with `figma-to-react`.

- [ ] **Step 2: Link the skill for Claude Code, after the engineer approves this step**

Run: `ln -s /home/hrobbins/projects/harry/agent-skills/skills/pr-organizer ~/.claude/skills/pr-organizer && ls -l ~/.claude/skills/pr-organizer`
Expected: a symlink pointing at the repo folder. This matches how `ac-review` is linked today.

- [ ] **Step 3: Confirm that `pr-704-readonly` is still PR 704's head**

Run: `git -C /home/hrobbins/projects/BAT/bat-admin-dashboard log -1 --format=%h pr-704-readonly`
Expected: `9e92b936`

- [ ] **Step 4: Run main mode on PR 704 in a fresh session**

Give the session this request: "Use the pr-organizer skill on the local branch `pr-704-readonly` in `/home/hrobbins/projects/BAT/bat-admin-dashboard`, targeting `origin/main`, Jira key BAT-8705. Stop before any push or PR. Leave my checkout and its current branch untouched."

Answer its preflight questions as the engineer would. Approve the plan only if its layer boundaries match the worked example in the spec, or each difference has a reason.

- [ ] **Step 5: Check the acceptance criteria and record them in `pr-organizer-trial-run.md`**

Record each item as pass or fail, with evidence:
- the P0 and P1 checklist results
- the layer boundaries compared with the worked example
- whether screenshots were captured, and whether the login override avoided the redirect
- that the engineer's checkout is unchanged: `git -C /home/hrobbins/projects/BAT/bat-admin-dashboard status -sb` shows the same branch and files as before the run
- that nothing reached the remote: `git -C /home/hrobbins/projects/BAT/bat-admin-dashboard ls-remote --heads origin 'BAT-8705-*'` prints nothing

- [ ] **Step 6: Test update mode**

Ask the same session to change one line in layer 3 and run update mode.
Expected: the change is merged into layers 4 to 7 without a rebase, checks 2, 3, 6, 9, and 10 pass, and the push step is handed over. Record the result.

- [ ] **Step 7: Fix gaps (REFACTOR)**

For each failure, add a counter to the owning skill file, rerun the affected scenario from Task 1, and add it to the Red flags table if it was a rationalization.

- [ ] **Step 8: Commit**

```bash
git add README.md skills docs/superpowers/tests
git commit -m "Record pr-organizer trial run on PR 704 and close gaps"
```

- [ ] **Step 9: Report cleanup to the engineer**

List what the trial run left behind and wait for the engineer's call on each:
- the stack worktree
- the trial layer branches
- `refs/pr-organizer/<slug>/snapshot`
- the state directory
- the local branch `pr-704-readonly`

`git branch -D` is denied, so deleting branches is the engineer's step.
