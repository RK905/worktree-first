# worktree-first

An agent skill that sets up an isolated workspace before feature work: it detects existing isolation, uses your harness's own worktree tool when there is one, falls back to a safely ignored `git worktree`, installs dependencies, and confirms the tests pass before any change.

Works with Claude Code and any agent harness that loads `SKILL.md` skills.

## Why

Agents that jump straight into a feature on your main checkout cause predictable problems:

- **Nested or phantom worktrees.** The harness already isolated the session, or offers its own worktree tool, and the agent runs `git worktree add` anyway. The result is state nobody can see or clean up.
- **Submodule confusion.** Inside a submodule, git's dirs look like a worktree, so naive checks skip isolation entirely.
- **Committed worktrees.** A `.worktrees/` folder that isn't git-ignored ends up in the next commit, with a whole copy of the repo inside it.
- **Ambiguous failures.** Without a baseline test run, nobody knows whether a red test was there before the change.

This skill handles each of these in a fixed order and takes about a minute.

## How it works

```
  start feature work
        │
        ▼
  1. Detect ───── already in a linked worktree (not a submodule)? → skip to setup
        │
        ▼
  2. Consent ──── instructions say? follow them : ask once
        │
        ▼
  3. Create ───── native worktree tool → else git worktree in an ignored dir
        │          (.worktrees/ by default; sandbox blocks it → work in place)
        ▼
  4. Setup ────── documented setup, else lockfile-based install
        │
        ▼
  5. Baseline ─── run tests → red: report + ask · green: "Worktree ready"
```

## Install

**Claude Code (personal, all projects):**

```bash
git clone https://github.com/RK905/worktree-first /tmp/worktree-first
cp -r /tmp/worktree-first/skills/worktree-first ~/.claude/skills/
```

**One project only:** copy `skills/worktree-first` into `<project>/.claude/skills/`.

**Other harnesses:** point your agent at `skills/worktree-first/SKILL.md`. Codex, Cursor, Gemini CLI, and others can load it as an instruction file or rule. If your harness has its own worktree feature, the skill will use it.

## Usage

The skill triggers on its own before feature work or plan execution. You can also call it directly:

```
/worktree-first
```

| Input | What it is | Example |
|---|---|---|
| `feature / branch name` | Name for the new branch and worktree folder | `add-csv-export` |
| `worktree dir` | Where worktrees live (optional; default `.worktrees/`) | `../wt` |
| `test command` | Baseline check (optional; inferred from the project) | `pnpm test` |

**Example session:**

```
You:   Implement CSV export from the plan. Use a worktree.

Agent: Normal checkout on main (not a worktree, not a submodule).
       No native worktree tool. Using .worktrees/ (not ignored yet,
       so I added it to .gitignore and committed).
       git worktree add .worktrees/add-csv-export -b add-csv-export
       pnpm install ... done

       Worktree ready: /home/me/app/.worktrees/add-csv-export (branch add-csv-export)
       Baseline: 214 tests passing
       Next: CSV export
```

## Tips

- Put your preference in `CLAUDE.md` / `AGENTS.md` (e.g. "always use worktrees in `../wt`") and the skill stops asking.
- If the baseline is red, decide first whether to fix it or note it. Then later failures are clearly yours or clearly not.
- It pairs well with [handoff-plan](https://github.com/RK905/handoff-plan) (writing the plan), [fan-out-agents](https://github.com/RK905/fan-out-agents) (one worktree per parallel agent), and [land-the-branch](https://github.com/RK905/land-the-branch) (merging and cleaning up).

## Credits

Based on the `using-git-worktrees` skill from [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent, licensed under MIT. See [NOTICE](NOTICE) for what changed.

## License

MIT. See [LICENSE](LICENSE).
