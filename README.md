# elephant

Memory for Claude Code that never forgets. It copies every transcript in `~/.claude/projects` into one SQLite DB, append-only, and gives the agent a CLI to search it.

- **L0**: a SessionStart hook prints sessions on the current branch, where each left off, and the events recalled most often in this repo. A repo is matched by its origin, so worktrees, clones and submodule checkouts count as one.
- **L1**: `search` (FTS5 snippets), `sessions` (AI titles), and the `outcomes` view (git commits, pushes and tags with their output).
- **L2**: `read` and read-only `sql` over the full event log.

Based on [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory): search over raw logs beats curated memory, and the gap grows with model strength.

## Install

Needs Python 3.11+ as `python3`, nothing else.

```sh
claude plugin marketplace add OWNER/elephant
claude plugin install elephant@elephant
```

The plugin adds the skill, the `elephant` command, and a SessionStart hook that runs `elephant digest`. The first session start backfills every transcript.

To use elephant instead of Claude Code's auto memory, add to `~/.claude/settings.json`:

```json
{ "env": { "CLAUDE_CODE_DISABLE_AUTO_MEMORY": "1" } }
```

The DB lives at `~/.local/share/elephant/elephant.db` (override with `ELEPHANT_DB`). Claude Code deletes transcripts after 30 days, but the DB keeps them. 

Known token formats (private keys, AWS, GitHub, Slack, Atlassian, Vault, JWTs), URL passwords and high-entropy `token=`/`password=` values are redacted on ingest. Anything else a tool printed stays.

## Commands

Claude runs these through the skill. See [skills/elephant/SKILL.md](skills/elephant/SKILL.md) for the commands and schema.

## Develop

```sh
claude --plugin-dir .   # load this checkout as the plugin
uv run pytest
uv run ruff check . && uv run ruff format .
```
