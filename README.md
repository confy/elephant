# elephant

A layered memory system for LLMs. Elephant copies every transcript in `~/.claude/projects` into one SQLite database and gives Claude a CLI to search and read it.

Based on findings in [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) - search over raw logs beats curated memory.

## How it works

- **L0**: at session start, a hook prints recent sessions in this repo and on this branch, where each left off, and the events recalled most often. Worktrees, clones and submodule checkouts of one repo count as one.
- **L1**: `search` (FTS5 snippets), `sessions` (AI titles), and the `outcomes` view (git commits, pushes and tags with their output).
- **L2**: `read` and read-only `sql` over the full event log.

Every command syncs new transcript lines first, so results include the current session.

## Install

Needs Python 3.11+ as `python3`. No other dependencies.

```sh
claude plugin marketplace add confy/elephant
claude plugin install elephant@elephant
```

The plugin adds the `elephant` skill and command, and a SessionStart hook. The first session after install backfills every existing transcript.

To use Elephant in place of Claude Code's auto memory, add this to `~/.claude/settings.json`:

```json
{ "env": { "CLAUDE_CODE_DISABLE_AUTO_MEMORY": "1" } }
```

## Usage

Claude runs these through the skill. You can run them too.

```sh
elephant search "flaky test" -p myrepo   # best hit per session
elephant read 14831                      # events around a hit
elephant sessions -p myrepo              # session titles, newest first
elephant sql "SELECT * FROM outcomes"    # read-only SQL
```

[skills/elephant/SKILL.md](skills/elephant/SKILL.md) lists every flag and the schema.

## Data

The database is at `~/.local/share/elephant/elephant.db`. Set `ELEPHANT_DB` to move it. Elephant never deletes sessions from it.

Known token formats (private keys, AWS, GitHub, GitLab, Slack, Atlassian, Vault, OpenAI, Google, Stripe, JWTs), URL passwords and high-entropy `token=`/`password=` values are redacted on ingest. Anything else a tool printed is stored as is, so treat the database like your shell history.

## Develop

```sh
claude --plugin-dir .   # load this checkout as the plugin
uv run pytest
uv run ruff check . && uv run ruff format .
```
