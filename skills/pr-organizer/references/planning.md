# Planning

Covers main-mode steps 2 to 5: input preflight, snapshot, analysis, and the plan.

## Input preflight

Confirm each input before you take the snapshot. Ask about everything that's missing in one message.

| Input | Required | Default or source |
| --- | --- | --- |
| Changes: uncommitted work, a branch or commit range, or a PR number | Yes | Uncommitted work in the current checkout |
| Files in scope | Yes | List every changed and untracked file. Ask which belong to this stack. Never assume all of them do. |
| Target branch | Yes | Ask. Usually a feature branch. Check it exists on the remote with `git ls-remote --heads origin <BRANCH>`. If it doesn't, creating it is a push and goes through the permission preflight. |
| Earlier stack | Yes | Check `git show-ref refs/pr-organizer/<STACK_SLUG>/snapshot` and the state directory. If either exists, ask whether to resume, replace, or use a new slug. Overwrite nothing before the answer. |
| Requirements or acceptance criteria | No | A Jira ticket, spec files, or a pasted list. If none exist, ask. Don't infer intent from the code alone. |
| Handoff file | No | A path the engineer gives, or `pr-organizer/` under the git common dir. See [handoff-format.md](handoff-format.md). |
| Jira key | If the repo's PR checks require one | The handoff file, the branch name, or ask |
| Preview env for the target branch | No | Ask. It decides whether flags matter before the merge to `main`. |
| Merge method for the target branch | No | Ask, or read the repo settings. Update mode needs it. |

## Snapshot

Save the full change as a commit, without touching the engineer's index, working tree, or stash. For uncommitted work, including untracked files that aren't ignored and that are in scope:

```bash
TMP_INDEX=$(mktemp)
cp "$(git rev-parse --git-path index)" "$TMP_INDEX"
GIT_INDEX_FILE="$TMP_INDEX" git add -A -- <IN_SCOPE_PATHS>
TREE=$(GIT_INDEX_FILE="$TMP_INDEX" git write-tree)
SNAP=$(git commit-tree "$TREE" -p HEAD -m "pr-organizer snapshot: <STACK_SLUG>")
git update-ref refs/pr-organizer/<STACK_SLUG>/snapshot "$SNAP"
rm "$TMP_INDEX"
```

`<IN_SCOPE_PATHS>` are the files the engineer confirmed. Paths left out keep their committed version in the snapshot. For a branch or PR, the snapshot is its head commit.

Never use `git stash push`, `git stash apply`, or `git add` followed by `git reset` for this. They change the engineer's working tree, stash list, or index.

Record the base: the target branch's head commit, or the merge base when the changes started from an older commit. Save it to `stack.json`.

## Analyze

1. **Baseline check.** Run the repo's CI commands on the snapshot, in a worktree. If the original change fails, or code reading shows it wouldn't run on the target branch, list the fix under "Fixes to the original" in the plan. Don't fix it silently during the build.
2. **Classify each changed file:**
   - **source**
   - **test**
   - **generated:** lockfiles, snapshots, generated types, build output
   - **low-effort:** fixture data, and pure renames found with `git diff -M`
   - **binary:** shown as `-` in `git diff --numstat`
3. **Map tests to source.** Each test file belongs to the layer with the code it covers. Trace imports to find which files depend on which.
4. **Read requirement IDs** from the handoff file, the requirements, and code comments, such as `DTE-REQ-007`.
5. **Mark each piece's release state:**
   - **inert:** nothing renders or calls it yet
   - **flagged:** reachable only when a flag is on
   - **live:** user-visible as soon as it merges
6. **Decide the flags.** A piece needs a flag when it's visible and depends on something unshipped, such as a backend endpoint. This is a rule, not an option to offer. Name one flag per feature and follow the repo's env-var convention, such as `NEXT_PUBLIC_FEATURE_<NAME>`. The flag:
   - hides the entry points (the search box, the tab, the button), not the logic beneath them
   - is off when unset
   - is registered the way the repo registers env vars
   - gets one test per entry point showing it's absent with the flag off

## Plan

### Layering rules

1. Dependency upgrades and shared-component changes come first.
2. A pure refactor that doesn't change behavior gets its own layer, and existing tests prove it.
3. Inert layers come before the layers that use them.
4. Each visible feature is its own layer, flagged when needed.
5. Tests land in the same layer as the code they cover. Never collect tests into their own PR. A test file that covers several layers splits like any shared file: each layer adds the cases for its own code, and the plan lists the file under in-between versions.
6. A file may change across layers. A lower layer may hold a minimal version, such as a component that renders one element or a handler that only logs, that a higher layer replaces. Use the repo's logger if its lint rules forbid `console.log`.
7. Never split only to meet the size budget.

### Sizing budget

Count additions plus deletions from `git diff --numstat`. Leave out generated files, list binary files separately, and report low-effort lines separately. Include tests in the count, so the budget never pushes tests out of a PR.

| Layer size | Required |
| --- | --- |
| Up to 400 lines | Nothing |
| 401 to 800 lines | The plan and the PR body say why it isn't split |
| Over 800 lines | Propose a split, or name why a split is worse, such as an atomic migration or a mechanical rename |

### Why these numbers

Google's engineering practices call about 100 lines reasonable and about 1,000 usually too large. The SmartBear/Cisco study found that review quality drops past 200 to 400 lines.

Quote this when you explain a budget exception, so the engineer can weigh the trade-off.

Sources: [Google engineering practices: small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html), [SmartBear: best practices for peer code review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/).

### Naming

- **Branches** follow the repo's convention. For `<JIRA_KEY>-<slug>` repos, use `<JIRA_KEY>-<N>-<slug>`.
- **PR titles** start with the Jira key and the layer's position, such as `BAT-8705 [2/7] Status chip for QA checks`.

### Plan template

Save this to `plan.md` in the state directory, and present it in chat. Build nothing until the engineer approves it.

```markdown
# Plan: <STACK_SLUG>

Target: <TARGET_BRANCH> at <BASE_SHA>. Snapshot: refs/pr-organizer/<STACK_SLUG>/snapshot.

## Layers

| # | Branch | Contents | Requirements | Tests | Release state | Lines (src / test / low-effort) | Screenshots | Why separate |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | BAT-8705-1-library-upgrade | package.json, toaster.tsx | D7 | existing toaster tests | live | 12 / 0 / 0 (+123 lockfile) | none | Unrelated to the feature; could merge alone |

Files that get an in-between version: <FILE: layer N holds X, layer M replaces it>.

## Order

<Why the layers come in this order.>

## Budget exceptions

<Each layer over 400 lines and why it isn't split.>

## Flags

| Flag | Entry points it hides | Default | Remove when |
| --- | --- | --- | --- |

## Approved additions

- New code not in the snapshot: <such as the flag helper>
- Fixes to the original: <each baseline failure and its fix>

## Manual steps

| Capability | Where | How |
| --- | --- | --- |
```
