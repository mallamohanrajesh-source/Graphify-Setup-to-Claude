# Graphify Setup to Claude

Project-scoped [graphify](https://github.com/safishamsi/graphify) install for Claude Code, following
[`docs/graphify-rollout-user-guide.md`](docs/graphify-rollout-user-guide.md).

## What's installed here

- `.claude/skills/graphify/` — the graphify Claude Code skill (`/graphify` command).
- `.claude/settings.json` — `PreToolUse` hooks so Claude Code consults the knowledge graph
  before Bash search / Read / Glob calls.
- `CLAUDE.md` — graphify usage rules (query the graph before grepping raw files).

This is a **project-scoped** install: it applies when Claude Code is run against this repo,
not account-wide. Claude Code has no "install to my account" mechanism — skills live per
project (`.claude/skills/`) or per user machine (`~/.claude/skills/`).

## Deviations from the guide

- **Version pin:** the guide pins `graphifyy==0.9.13`, which doesn't exist on PyPI (latest is
  `0.9.12`, installed here). Flag this with whoever owns the guide.
- **Repo URL:** the guide links `github.com/Graphify-Labs/graphify`; that currently resolves to
  `github.com/safishamsi/graphify` (a personal account, not an org). Worth confirming with the
  guide owner before treating it as authoritative.

## Building the graph

```bash
graphify . --code-only   # AST only, no LLM calls, always safe
graphify .                # also runs the semantic pass on docs/PDFs/images — needs an
                           # LLM API key and is subject to your org's data policy (see guide §6)
```

`graphify-out/graph.json` and `graphify-out/GRAPH_REPORT.md` are generated locally;
`graphify-out/cache/` is gitignored per the guide's recommendation.

## Replicating this on your own machine

To get the skill working in your day-to-day Claude Code sessions (not just this container):

```bash
uv tool install graphifyy        # graphifyy==0.9.13 is not published; install latest instead
graphify install --project       # from inside whichever repo you want graphed
graphify . --code-only
```
