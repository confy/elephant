# elephant

Memory for Claude Code that never forgets. It copies every transcript in `~/.claude/projects` into one SQLite DB, append-only, and gives the agent a CLI to search it.

- **L0**: a SessionStart hook prints sessions on the current branch, where each left off, and the events recalled most often in this repo. A repo is matched by its origin, so worktrees, clones and submodule checkouts count as one.
- **L1**: `search` (FTS5 snippets), `sessions` (AI titles), and the `outcomes` view (git commits, pushes and tags with their output).
- **L2**: `read` and read-only `sql` over the full event log.

Based on [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory): search over raw logs beats curated memory, and the gap grows with model strength.

## Install

```sh
uv tool install --editable .
elephant sessions        # first run backfills every transcript
ln -s "$PWD/skill" ~/.claude/skills/elephant
```

In `~/.claude/settings.json`:

```json
{
  "env": { "CLAUDE_CODE_DISABLE_AUTO_MEMORY": "1" },
  "hooks": {
    "SessionStart": [{ "hooks": [{ "type": "command", "command": "elephant digest" }] }]
  }
}
```

The DB lives at `~/.local/share/elephant/elephant.db` (override with `ELEPHANT_DB`). Claude Code deletes transcripts after 30 days, but the DB keeps them, including any secret a tool printed.

## Commands

`elephant --help`, or [skill/SKILL.md](skill/SKILL.md) for the commands and schema.

## Develop

```sh
uv run pytest
uv run ruff check . && uv run ruff format .
```
