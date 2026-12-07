# CLAUDE.md

Claude Code guidance for this repository. The canonical agent instructions live in AGENTS.md.

@AGENTS.md

## Plugin Setup

The repo does not set plugins. The maintainer enables the Elixir set per machine, in the untracked
`.claude/settings.local.json`:

```bash
claude plugin marketplace add georgeguimaraes/claude-code-elixir
for p in elixir-dev mix-format mix-credo mix-compile; do
  claude plugin install "$p@claude-code-elixir" --scope local
done
```

`daisyui` is enabled the same way from the maintainer's personal `configs` marketplace.

The workflow plugins the notes here refer to (`superpowers`, `code-review`) are per-user, not set by the repo:

```bash
claude plugin install superpowers@claude-plugins-official
claude plugin install code-review@claude-plugins-official
```

## Claude-specific notes

- Postgres runs via `docker compose up -d`. If 5432 is taken, prefix commands with `SHARDEX_DEMO_PGPORT=<port>`.
- Run `mix precommit` before every commit.
- Use the `superpowers` skills for non-trivial work (brainstorming before new features, test-driven-development,
  verification-before-completion).
- Use `/code-review` for review; it should not modify code.
- This repo demonstrates the `shardex` library (`~/Projects/shardex`); keep the demo's custom wiring (strategy,
  assignment, plug, on_mount) readable — it is the teaching surface.
- Keep AGENTS.md as the single source of truth; do not copy its content here.
