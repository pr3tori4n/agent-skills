# Building

Covers main-mode steps 6 and 7. Start only after the engineer approves `plan.md`.

## Set up the stack worktree

Never build in the engineer's checkout. Don't switch its branch, stage its files, or stash its work.

1. Create one worktree for the stack, outside the engineer's checkout, at the base commit:

   ```bash
   git worktree add --detach <WORKTREE_PATH> <BASE_SHA>
   ```

2. Link the engineer's ignored env files into it, after asking:

   ```bash
   git -C <CHECKOUT> ls-files --others --ignored --exclude-standard | grep -E '(^|/)\.env'
   ln -s <CHECKOUT>/<ENV_FILE> <WORKTREE_PATH>/<ENV_FILE>
   ```

   Never read, print, copy, or source an env file. Check the link is ignored with `git -C <WORKTREE_PATH> check-ignore <ENV_FILE>`. Remove the links when the stack work is done.

3. Install dependencies with the repo's install command, such as `npm ci`.

## Build each layer

For each layer, in order:

1. Create the layer's branch from the branch below it. The bottom layer branches from the base commit.

   ```bash
   git -C <WORKTREE_PATH> switch -c <LAYER_BRANCH>
   ```

2. Bring in whole files from the snapshot:

   ```bash
   git -C <WORKTREE_PATH> checkout refs/pr-organizer/<STACK_SLUG>/snapshot -- <PATHS>
   ```

3. Remove the files this layer deletes. `git checkout <SNAPSHOT> -- <PATHS>` restores files but never deletes them.

   ```bash
   git -C <WORKTREE_PATH> rm <DELETED_PATH>
   ```

   Then search for leftover references, such as `git grep <DELETED_NAME>`.

4. Write the in-between versions, stubs, and flag wiring the plan names.
5. If this layer changes `package.json` or the lockfile, run the install command before its checks. Each layer above it also needs a fresh install before its checks.
6. Run the commands the repo's CI runs, such as lint, typecheck, tests, and build. Follow the engineer's and the repo's instructions for running tests, such as worker limits. Run one layer's checks at a time, never two test suites at once.
7. Stage everything the layer changes, including new stub files, with `git -C <WORKTREE_PATH> add -A`. Confirm `git -C <WORKTREE_PATH> status --short` is empty after you commit. Ignored files, such as the env links, stay out.
8. Commit with a message that names the layer, such as `BAT-8705 [3/7] Shared visibility selectors`.

## When a check fails

| Cause | What to do |
| --- | --- |
| Your in-between version, stub, or flag wiring | Fix it in this layer, then rerun this layer's checks. |
| Something that belongs in a lower layer | Fix it in the lower layer, merge that layer up through this one, and rerun the checks on every layer you changed. |
| Code from the snapshot that the baseline check missed | Pause the build. Show the failure and a proposed fix, and wait for the engineer's approval. Add the fix to "Approved additions" in `plan.md`. |

## Screenshots

Capture every layer that changes what the user sees.

1. Check out the layer's branch in the stack worktree.
2. Turn its flag on in a separate ignored env file that you create in the worktree. It must be a real file, not a link, and one the framework loads, such as `.env.development.local` for Next.js. Never write to a symlinked env file: the write lands in the engineer's real file. Check the new file is ignored with `git check-ignore`, and delete it when the stack work is done.
3. Start the dev server and open the affected view with representative data.
4. Capture the view. For the last visual layer, capture a numbered series that walks through the flow, with a one-line caption for each image.
5. Save the images to `screenshots/` in the state directory, named `<N>-<layer-slug>-<step>.png`. Never commit them.

If the app asks for a sign-in, use the repo's documented local login override when the engineer has set it. Otherwise ask the engineer to sign in once in the browser tab. Never enter credentials.

If screenshots can't be captured, record the blocker. The PR body then says "Screenshots pending" with the reason.
