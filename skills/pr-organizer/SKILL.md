---
name: pr-organizer
description: Use when a large set of changes (uncommitted work, a branch, or an open pull request) needs to become a stack of small, reviewable pull requests, or when such a stack needs updating after review feedback, a merge, or a moved target branch.
---

# PR Organizer

Split a large change into a stack of small pull requests. Each PR:

- passes the repo's CI and leaves the app running on the target branch when merged
- ships the tests for its own code
- says why it's a separate PR

The engineer approves the plan before any branch is built. The skill works on any large diff. A handoff file from the producer, such as figma-to-react, helps but isn't required.

Two modes:

- **Main mode:** split a change and publish the stack.
- **Update mode:** a separate invocation the engineer starts by hand, after review feedback, a merge, or a moved target branch.

The skill keeps its files in `$(git rev-parse --git-common-dir)/pr-organizer/<stack-slug>/`. Git never commits that directory, and every worktree sees it.

## Main mode

1. **Permission preflight.** Before anything else, check what you're allowed to do. Ask where and how to handle each gap. See [permission-preflight.md](references/permission-preflight.md).
2. **Input preflight.** Confirm the changes, the files in scope, the target branch, requirements, the Jira key, and whether an earlier stack exists. See [planning.md](references/planning.md#input-preflight).
3. **Snapshot.** Save the full change as a commit under `refs/pr-organizer/<STACK_SLUG>/snapshot` without touching the engineer's index or working tree. See [planning.md](references/planning.md#snapshot).
4. **Analyze.** Run the repo's checks on the snapshot as a baseline, classify files, map tests to source, and mark each piece inert, flagged, or live. See [planning.md](references/planning.md#analyze).
5. **Plan, then wait.** Write `plan.md` and present it. Build nothing until the engineer approves. See [planning.md](references/planning.md#plan).
6. **Build.** In a separate worktree, build one layer at a time and run the repo's CI commands on each. See [building.md](references/building.md).
7. **Screenshots.** Capture every layer that changes what the user sees. See [building.md](references/building.md#screenshots).
8. **Verify.** Run the checklist. Fix P0 and P1 failures before publishing. See [verification-checklist.md](references/verification-checklist.md).
9. **Publish.** Push and open chained PRs through the agreed manual steps. See [publishing.md](references/publishing.md#publish).
10. **Report.** Say what shipped, the checklist results, the manual steps left, and each flag with its removal trigger. See [publishing.md](references/publishing.md#report).

## Update mode

Start it when the engineer asks, for example "update the stack: fix X in layer 3" or "layer 1 merged, resync the stack." Rerun the permission preflight, load `stack.json`, apply the change, merge it up through every layer above, rerun checks on each updated layer, and hand over the push. See [publishing.md](references/publishing.md#update-mode).

## Rules that don't bend

- Never build in the engineer's checkout. Don't switch its branch, stage its files, or stash its work. Use a separate worktree.
- Never rebase. Never use `gh stack`. PRs chain by base branch.
- Treat any command that pushes internally, such as `gh stack submit` or `gh stack sync`, as a push.
- Never get a denied action done another way, through a script you run, a subagent, `gh api`, or a different tool. A denied action becomes a manual step.
- Tests land in the same layer as the code they cover. Never collect leftover tests into their own PR.
- A visible feature that depends on something unshipped is flagged. The flag hides the entry point, not the logic, and a test covers the flag-off state.
- Never read, print, copy, or source an env file. The one allowed check is whether a key exists, using only the exit status: `grep -q '^<KEY>=' <ENV_FILE>`.

## Red flags

| Thought | What to do instead |
| --- | --- |
| "I'll just `git switch -c` the first layer here, it's faster." | Build in the stack worktree. The engineer's checkout stays as it was. |
| "`git stash push -u` then `git stash apply` is a safe backup." | It changes the working tree and the stash list. Use the temporary-index snapshot in [planning.md](references/planning.md#snapshot). |
| "`git add -A` then `git reset` leaves things as they were." | It rewrites the engineer's index. Use the temporary index. |
| "The leftover tests can go in a final tests PR." | Put each test in the layer with its code. |
| "A flag is one option; the user can choose to merge it as is." | A visible feature that depends on something unshipped needs a flag. State it in the plan as a rule, not an option. |
| "Only the top of the stack needs checks after an update." | Every layer you changed is its own PR with its own CI. Check each one. |
| "They're in a hurry, so I'll skip the plan approval." | The plan gate holds. Ask everything in one message instead. |
| "Push is denied, but `gh stack submit` isn't." | It pushes. It's denied too. |
| "Asking how to push is enough." | Also ask where the manual step goes: at the point it's needed, or batched at the end. |
