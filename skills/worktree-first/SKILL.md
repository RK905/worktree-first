---
name: worktree-first
description: Use before starting feature work or executing a plan that should not touch the current checkout. Detects existing isolation, prefers the harness's own worktree tool, falls back to a git-ignored git worktree, then installs dependencies and confirms a green test baseline.
---

# Worktree First

Do feature work in an isolated workspace, set up the safe way. Order: **detect → native tool → git fallback → setup → baseline.** Never create isolation your harness can't see.

## 1. Detect existing isolation

```bash
git_dir=$(cd "$(git rev-parse --git-dir)" && pwd -P)
common=$(cd "$(git rev-parse --git-common-dir)" && pwd -P)
super=$(git rev-parse --show-superproject-working-tree 2>/dev/null)
branch=$(git branch --show-current)
```

- `git_dir != common` **and** `super` is empty → already in a linked worktree. Don't create another; go to step 4. Report the path and branch (or "detached HEAD, a branch is needed at finish time").
- Otherwise (normal checkout, or a submodule, which also makes the dirs differ) → continue.

Don't skip this because it "obviously" isn't a worktree. Harness-made worktrees and submodules both fool a glance.

## 2. Get consent

If your instructions already say whether to use worktrees, follow them. If not, ask: *"Should I set up an isolated worktree so your current branch stays untouched?"* If the answer is no, work in place and go to step 4.

## 3. Create the workspace

**a. Native tool first.** If you have a worktree tool, command, or flag (`EnterWorktree`, `WorktreeCreate`, `/worktree`, `--worktree`, ...), use it and go to step 4. It owns placement, branching, and cleanup. Running `git worktree add` beside it leaves state the harness can't track.

**b. Git fallback** (only when no native tool exists):

1. Pick the parent directory, first match wins: a directory named in your instructions → existing `.worktrees/` → existing `worktrees/` → create `.worktrees/`.
2. If it is inside the repo, make sure it is ignored. Otherwise the whole worktree gets committed:
   ```bash
   mkdir -p "$dir"   # check-ignore can miss a "dir/" rule if the dir doesn't exist yet
   git check-ignore -q "$dir/" || { echo "$dir/" >> .gitignore && git add .gitignore && git commit -m "Ignore $dir/"; }
   ```
3. Create and enter it:
   ```bash
   git worktree add "$dir/$name" -b "$name"   # branch already exists? drop -b: git worktree add "$dir/$name" "$name"
   cd "$dir/$name"
   ```
4. If this fails with a permission or sandbox error, tell the user, then continue in the current directory.

## 4. Set up the project

Use the project's documented setup (README, `Makefile`, `justfile`, scripts) if there is one. Otherwise, use what the lockfile tells you: `npm ci` / `pnpm install` / `yarn install`, `cargo build`, `uv sync` / `poetry install` / `pip install -r requirements.txt`, `go mod download`, `bundle install`. Skip anything that doesn't apply.

## 5. Confirm a clean baseline

Run the project's test command (`npm test`, `cargo test`, `pytest`, `go test ./...`, ...) before changing anything.

- **Fails:** report the failures and ask whether to investigate or proceed. Don't decide on your own. A red baseline makes every later failure ambiguous.
- **Passes:** report:
  ```
  Worktree ready: <full path> (branch <name>)
  Baseline: <N> tests passing
  Next: <feature>
  ```
