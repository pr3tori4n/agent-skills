# Publishing and update mode

Covers main-mode steps 9 and 10, the stack record, and update mode.

## Publish

Publish only after every P0 and P1 check passes. Push and open PRs through the manual steps agreed in the permission preflight. If a step is manual, write it for the engineer. Never run it another way.

- The bottom PR's base is the target branch. Each later PR's base is the branch below it.
- PR titles start with the Jira key and the layer's position, such as `BAT-8705 [2/7] Status chip for QA checks`.

### PR body

Fill in the repo's PR template first, including every section its PR checks require. Then add these sections:

```markdown
## Stack

1. BAT-8705-1-library-upgrade
2. **BAT-8705-2-status-chip (this PR)**
3. BAT-8705-3-visibility-selectors

## Why this is its own PR

<One or two sentences from the plan.>

## Release state

Flagged: `NEXT_PUBLIC_FEATURE_DOCUMENT_TEXT`. Off when unset. To try it locally, set it to `true` in `.env.local`.

## Size

142 source, 38 test, 0 low-effort lines. <Budget justification if over 400.>

## Screenshots

<Images attached with `gh pr create --attach`, or "Screenshots pending: <reason>".>
```

The bottom PR also carries a short summary of the whole plan.

### Stack links

The PRs above a given PR don't exist yet when it's opened, so the Stack section starts with branch names.

1. Create every PR bottom-up, with branch names in the Stack section.
2. Edit each body to replace the branch names with PR links.
3. If `gh pr edit` is denied or `gh` is missing, keep the branch names. A later update-mode run can add the links.

### Publish script

When pushing or opening PRs is a manual step handled by a script, write `push-stack.sh` to the state directory. The engineer runs it. It:

1. pushes each layer branch, bottom-up, with `git push -u origin <LAYER_BRANCH>`
2. creates each PR with `gh pr create --base <BRANCH_BELOW> --head <LAYER_BRANCH> --title <TITLE> --body-file <BODY_FILE>`, adding `--attach <IMAGE>` for each screenshot
3. records each new PR number, then edits each body to add the stack links with `gh pr edit <NUMBER> --body-file <UPDATED_BODY_FILE>`

Write each PR body to `pr-<N>.md` in the state directory first, so the script and the engineer use the same text.

## Report

End main mode with:

- the PRs opened, or the script and commands waiting for the engineer
- the verification checklist results, with evidence
- the manual steps left
- each flag, with its removal trigger
- the update-mode request to use after review, such as "update the stack: fix X in layer 3"

## Stack record

Save `stack.json` in the state directory after the plan is approved, and update it after each publish or update:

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

## Update mode

The engineer starts update mode by hand, after review feedback, a merge, or a moved target branch.

1. Run the [permission preflight](permission-preflight.md) again.
2. Load `stack.json`. If it's missing, rebuild the layer list from the PR base branches, and confirm it with the engineer.
3. Read each PR's current state, read-only: `gh pr view <NUMBER> --json state,baseRefName,headRefOid`. Deleting a base branch can close the PR above it or move its base. A closed PR needs the engineer to reopen it or open a new one. That's a manual step if the commands are denied.
4. Fetch, then merge any commits that others pushed to a layer branch into your local copy of it before changing anything: `git -C <WORKTREE_PATH> merge origin/<LAYER_BRANCH>`.
5. In the stack worktree, do one of these:
   - **Review fix:** apply the change to the named layer and run that layer's checks.
   - **Layer merged:** fetch the target branch. If the merge was a squash, merge the target branch into the next layer up. That layer's PR base must change to the target branch: a manual step if `gh pr edit` is denied.
   - **Target branch moved:** merge the target branch into the bottom layer.
6. Merge the changed layer up through every layer above it, in order. Never rebase. If a merge conflicts, stop and show the engineer the files.
7. Run the repo's CI commands on every layer you changed, one at a time. Every changed layer is its own PR with its own CI, so checking only the top layer isn't enough.
8. Rerun verification checks 2, 3, 6, 9, and 10 from the [checklist](verification-checklist.md).
9. Update the Stack section of each remaining PR body: mark merged layers as merged, renumber if needed, and add links that were missing. Write the bodies to `pr-<N>.md`. Editing them on GitHub goes through the agreed manual step.
10. Hand over the push through the agreed manual step, and update `stack.json`.
