# Permission preflight

Run this before any other step, in main mode and in update mode. It finds what you can't do yet, so every manual step is agreed before a branch is built.

## Check each capability

Check without side effects. Never probe by attempting a write, such as a test push or a throwaway PR.

| Capability | Needed for | Check |
| --- | --- | --- |
| Create branches, commit, add worktrees, merge | Building layers | Settings rules |
| `git push` | Publishing branches, and creating the target branch on the remote if it's missing | Settings rules |
| `gh` installed and authenticated | Opening PRs, attaching screenshots | `command -v gh`, `gh auth status` |
| `gh pr create` with `--attach` | Opening PRs with screenshots | Settings rules, `gh pr create --help \| grep -- --attach` |
| `gh pr edit` | Adding stack links to PR bodies, changing a PR's base in update mode | Settings rules |
| Write access to the repo | Pushing and opening PRs | `gh api repos/<OWNER>/<REPO> --jq .permissions` (read-only) |
| Install dependencies in a worktree | Running checks on each layer | Settings rules |
| Symlink the engineer's ignored env files into the worktree | Running the app and checks in the worktree | Settings rules, then ask the engineer before linking |
| Browser automation connected | Screenshots | The agent's browser tool status |
| App reachable without a login prompt | Screenshots | The repo's documented local login override is set: `grep -q '^<KEY>=' <ENV_FILE>`, using only the exit status. Or ask. |

Any command that pushes internally counts as a push, whatever its name. For example, `gh stack submit` and `gh stack sync` push branches. Don't use `gh stack` at all: it can't put a feature branch at the bottom of a stack.

## Read the rules

For Claude Code, read the `permissions` block (`allow`, `ask`, `deny`) in:

- `~/.claude/settings.json`
- `.claude/settings.json` in the repo
- `.claude/settings.local.json` in the repo

Read only the `permissions` block. A settings file can hold other values you don't need. For an agent whose rules you can't read, ask the engineer which of these capabilities it has.

## Report a status for each

- **Available:** no rule blocks it and the tool exists.
- **Blocked by a rule:** a deny rule matches it.
- **Tool missing:** the tool isn't installed or isn't authenticated.
- **Unknown:** you can't tell.

Auto mode and organization policy can block more than the files show. A passing check means "probably allowed."

## Ask where and how for each gap

For each capability that isn't available, ask two questions in the same message:

- **Where** does the manual step go?
  - At the point it's needed, such as after every layer is built and verified.
  - Batched with the other manual steps into one handoff at the end. This is the default.
- **How** should it happen?
  - A script you write and the engineer runs, such as `push-stack.sh`.
  - One `bash` block per command, so the engineer runs each one.
  - A narrow allow rule the engineer adds for this run, such as pushes to this stack's branches only. Never edit the settings yourself.
  - Skip it and record the gap, such as "Screenshots pending" in the PR body.

Record each answer in `plan.md` and in `stack.json` under `manualSteps`. A denied action never gets done another way: not through a script you run, a subagent, `gh api`, or a different tool.

Example message for one gap:

> `git push` is denied in `~/.claude/settings.json`. Where should the push go: batched at the end (my default) or right after each layer is verified? And how: a `push-stack.sh` script you run, one command at a time, or a narrow allow rule you add?
