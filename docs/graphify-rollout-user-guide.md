# Graphify Rollout — User Guide

**Audience:** All engineers and knowledge workers on the Organization Claude account
**Tool:** [graphify](https://github.com/Graphify-Labs/graphify) (PyPI package: `graphifyy`)
**Owner:** _[Platform/DevEx team — fill in]_
**Status:** Pilot → Org-wide rollout

---

## 1. What is graphify?

Graphify turns any folder of code, docs, PDFs, images, or video into a **queryable knowledge graph**. Instead of grepping through files or asking Claude to read dozens of source files per question, you build the graph once and query it.

Every run produces three artifacts in `graphify-out/`:

| File | What it's for |
|---|---|
| `graph.html` | Interactive visualization — click nodes, filter, search in any browser |
| `graph.json` | The full graph — what Claude and the CLI query |
| `GRAPH_REPORT.md` | Human-readable highlights: key concepts, communities, suggested questions |

### Why we're adopting it

- **Local-first and private for code.** Code is parsed with tree-sitter ASTs on your machine — no LLM calls, nothing leaves your laptop. Only the optional docs/media pass uses a model.
- **Cheaper, faster Claude sessions.** Querying the graph instead of raw files reduces tokens per architecture question dramatically (vendor benchmark: up to ~70x on mid-size corpora). That means faster answers and less pressure on org rate limits.
- **Honest provenance.** Every relationship is tagged `EXTRACTED` (explicit in source), `INFERRED` (deduced, with a confidence score), or `AMBIGUOUS` (flagged for review), so you can trust what you're reading.
- **Fits our Claude stack.** First-class Claude Code skill, plus an MCP server usable from Claude Desktop and Cowork.

---

## 2. Prerequisites

| Requirement | Minimum | Check |
|---|---|---|
| Python | 3.10+ | `python --version` |
| uv (recommended) or pipx | any | `uv --version` / `pipx --version` |
| Claude Code (engineers) | current | `claude --version` |

**macOS:** `brew install python@3.12 uv`
**Windows:** `winget install astral-sh.uv`
**Ubuntu/Debian:** `curl -LsSf https://astral.sh/uv/install.sh | sh`

---

## 3. Installation

> **Note the package name:** it is `graphifyy` (double *y*) on PyPI. Install only the pinned version below — do not install look-alike packages.

```bash
# Install the CLI (pin the org-approved version)
uv tool install graphifyy==0.9.13        # or: pipx install graphifyy==0.9.13

# Register the skill with Claude Code
graphify install
```

`graphify install` places the skill in `.claude/skills/graphify/` and registers it in `CLAUDE.md`, so Claude Code can invoke it automatically.

**Verify:**

```bash
graphify --version
```

---

## 4. Quick start (5 minutes)

From your project root, in Claude Code:

```
/graphify .
```

Or directly from the terminal:

```bash
graphify . 
```

When it finishes, open `graphify-out/graph.html` in a browser and skim `GRAPH_REPORT.md`.

### Everyday commands

```bash
graphify query "how does authentication flow work?"   # scoped subgraph answer
graphify path "AuthModule" "Database"                 # shortest path between two concepts
graphify explain "APIRouter"                          # everything connected to one node
graphify . --update                                   # incremental rebuild (only changed files)
```

**Tip on queries:** matching is lexical, not semantic. Query with names that actually appear in the code (`detect()`, `PaymentService`) rather than loose paraphrases. If a query misses, check node names in `graph.html` first.

Once `graphify-out/graph.json` exists, Claude Code will answer natural-language questions about the codebase from the graph first — no manual command needed.

---

## 5. Standard team workflows

### 5.1 Engineers — Claude Code (primary workflow)

1. `graphify install` once per machine.
2. Build the graph on your main repo: `/graphify .`
3. Ask architecture questions as usual — Claude answers from the graph.
4. After large merges or branch switches: `graphify . --update` (fast, cached, no LLM).
5. Before refactors, check blast radius: `graphify affected <file-or-symbol>`.

**Recommended:** add `graphify-out/cache/` to `.gitignore`; whether to commit `graph.json` is a per-repo choice (see §5.3 for the CI alternative).

### 5.2 Non-engineers — Claude Desktop / Cowork via MCP

The graph can be exposed to Claude Desktop and Cowork as an MCP connector so PMs, support, and docs writers can ask codebase questions without opening code.

A team lead or platform engineer runs, on the machine hosting the graph:

```bash
graphify-mcp /path/to/repo/graphify-out/graph.json
```

Then registers it as a local MCP server in Claude Desktop settings. **Security rule:** keep the server on stdio or `127.0.0.1` — never bind `--host 0.0.0.0`.

Example questions once connected: *"What touches the billing module?"*, *"Which services depend on the notifications queue?"*, *"Explain what OrderProcessor does."*

### 5.3 Shared graphs via CI (recommended for active repos)

To keep everyone querying a current graph without local rebuild costs:

1. Add a CI job on merge-to-main that runs `graphify . --update --no-viz`.
2. Publish `graphify-out/` as a build artifact (or commit `graph.json` on a bot branch).
3. Developers pull the artifact instead of rebuilding.

The code pass is deterministic and LLM-free, so this job costs no model tokens.

### 5.4 Cross-repo / microservice maps

Build one merged graph across services:

```bash
/graphify https://github.com/ORG/service-a https://github.com/ORG/service-b
```

Useful for org-level questions like *"which services call the payments API?"* and pre-refactor impact analysis.

---

## 6. LLM usage policy (important)

Graphify has two modes with different data implications:

| Pass | What it reads | Where it runs | Org policy |
|---|---|---|---|
| Code (tree-sitter AST) | Source code | **Fully local, no LLM** | ✅ Approved for all repos |
| Semantic pass | Docs, PDFs, images, transcripts | Claude (your session or API key) | ⚠️ _[Approved corpora only — fill in per your data-classification policy]_ |

Rules of thumb:

- Running graphify on a **code-only repo never sends anything to a model.**
- Before including design docs, RFCs, PDFs, or media in a graph, confirm the content is approved for processing by Claude under our data policy.
- Do not point `graphify add <url>` or the ingest command at internal URLs containing restricted data.

---

## 7. Security & compliance notes

- **Pin the version.** Install `graphifyy==0.9.13` (or the current org-approved pin). The platform team will announce upgrades after reviewing the changelog.
- **Provenance check done:** the tool is MIT-style licensed, executes no code from scanned repos (AST parsing only), uses no `shell=True`, and ships a documented threat model (`SECURITY.md`) covering SSRF, path traversal, XSS, and prompt-injection hardening.
- **MCP server:** stdio by default; HTTP transport binds localhost only. Never expose it on a network interface.
- **Known caveats:** the project is young (v0.x) — expect changes between versions; the PyPI name differs from the repo name (verify you installed `graphifyy`); graph queries are lexical, so treat misses as naming issues, not missing code.

---

## 8. Troubleshooting

| Symptom | Fix |
|---|---|
| `graphify: command not found` | Ensure uv/pipx bin dir is on PATH; restart shell; `uv tool install graphifyy==0.9.13` |
| Skill not triggering in Claude Code | Re-run `graphify install` from the repo root; check `.claude/skills/graphify/SKILL.md` exists |
| Query returns nothing / wrong nodes | Use exact symbol names from `graph.html`; try `graphify explain "<node>"` |
| Graph is stale | `graphify . --update` (incremental) or delete `graphify-out/` and rebuild |
| Corrupted `graph.json` | Delete `graphify-out/` and rebuild — the cache makes this fast |
| Big install / slow first install | Expected — ~28 tree-sitter grammars ship in the base package |
| Semantic pass errors on docs | Check the LLM backend is configured (Claude Code session or API key) and the corpus is policy-approved |

---

## 9. Rollout plan & support

**Phase 1 — Pilot (weeks 1–2):** 1–2 active repos, engineers only, pinned version, collect feedback on query quality and token savings.
**Phase 2 — Engineering-wide (weeks 3–4):** template the CI job, publish this guide, `graphify install` for all Claude Code users.
**Phase 3 — Org-wide (week 5+):** MCP connectors for Claude Desktop/Cowork users on approved graphs; enable the semantic pass on approved doc corpora.

**Getting help:**

- Internal: _[#graphify-rollout Slack channel / DevEx team — fill in]_
- Upstream: [GitHub issues](https://github.com/Graphify-Labs/graphify/issues) · project Discord (linked in the repo README)
- Docs: repo `README.md`, `docs/how-it-works.md`, `ARCHITECTURE.md`

---

*Last updated: July 10, 2026 · Guide version 1.0 · Based on graphify v0.9.13*
