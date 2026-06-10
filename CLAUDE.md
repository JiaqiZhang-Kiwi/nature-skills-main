# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`nature-skills` is a collection of **agent skills** (reusable instruction bundles) for Nature-style / high-impact academic work — figures, manuscript polishing and drafting, reviewer assessment, citation retrieval, data-availability statements, paper reading, literature search, response letters, and paper-to-PPTX conversion.

It is **not** a Python or npm package. The primary artifacts are Markdown files (`SKILL.md` + `references/*.md` + `static/` fragments) that an agent reads at runtime. Most "work" here is authoring and structuring prompt content, not writing application code. The two exceptions that contain real, runnable code are:

- `skills/nature-academic-search/mcp-server/` — a Python MCP server (PubMed / CrossRef / arXiv / Scopus / ScienceDirect).
- `skills/nature-citation/scripts/nature_citation.py` and `skills/nature-academic-search/scripts/*.py` — standalone helper scripts.

## Repository layout and the dual-tree gotcha

There are **two parallel skill trees** that must be kept in sync:

- `skills/` — the **canonical source**. Every skill is here. Installers and the Codex sync script copy from this directory.
- `plugins/nature-skills/skills/` — a **packaged mirror** of `skills/` for the Codex plugin marketplace (plus `.codex-plugin/` and `.mcp.json`). It is a near-duplicate of the root tree.

When you change a skill, change it under `skills/` first. If the same skill also exists under `plugins/nature-skills/skills/`, update that copy too, or the published plugin bundle will drift from the source.

Distribution metadata:
- `.claude-plugin/{plugin.json,marketplace.json}` — Claude Code plugin manifest (installs the whole `skills/` tree as a bundle).
- `plugins/nature-skills/` + `.agents/plugins/marketplace.json` — Codex plugin packaging.
- `scripts/update-codex-skills.sh` — rsyncs `skills/*` into `~/.codex/skills/` for manual Codex installs.

## Skill architecture (router / static-dynamic split)

The newer "router-style" skills (figure, polishing, writing, reader, paper2ppt, citation, response, data, academic-search) all share the same structure. Understanding it requires reading `SKILL.md` together with `manifest.yaml`:

```
skills/nature-<topic>/
├── SKILL.md          # frontmatter (name, description = trigger conditions) + a short ROUTER, not the full logic
├── manifest.yaml     # declarative: always_load list, axes (with detect rules + value→fragment map), references.on_demand table
├── static/
│   ├── core/         # always_load fragments (stance, contract) — enter context on every invocation
│   └── fragments/    # axis-selected fragments, e.g. fragments/backend/{python,r}.md, fragments/section/abstract.md
├── references/       # deep reference docs, loaded ONLY on demand per manifest's references.on_demand
└── README.md         # human-facing English documentation
```

How a router skill executes (see `skills/nature-figure/SKILL.md` for the canonical example):

1. Read `manifest.yaml` and every file under `always_load`.
2. Resolve the **axis** value(s). Axes are routing dimensions — e.g. `backend` (python/r) for figures, `section`/`paper_type`/`language` for polishing, `workflow` for academic-search. Some axes are **blocking gates**: if the value is not explicit (e.g. "Python or R?"), the skill must ask one question and stop rather than guess.
3. Load only the fragment(s) mapped to the resolved axis value(s) — never all of them.
4. Pull files from `references/` only when a specific step needs them, per the `references.on_demand` conditions.

Design intent of this split: the router stays short, each invocation loads only the relevant fragment (cheap context), and the large reference depth is lazy-loaded. **When extending a skill, edit the fragments and references — not the router.** The router is deliberately minimal.

`skills/_shared/` holds cross-skill content (`core/ethics.md`, `core/paper-type-taxonomy.md`, `core/terminology-ledger.md`, `journal-formats/`). Skills reference it via `../_shared`, so it must travel with any skill that uses it — this is why installers always copy `_shared` alongside the selected skill.

## SKILL.md frontmatter

Every skill's behavior hinges on its frontmatter `description`: it is the **trigger specification**, listing exactly when the agent should activate the skill (including English and Chinese trigger phrases) and when not to. When editing, keep `name` matching the directory and treat `description` as routing logic, not marketing copy.

## Working with the MCP server (the only real test suite)

```bash
# from skills/nature-academic-search/mcp-server/
pip install -r requirements.txt          # mcp, requests, toml, lxml, pybliometrics
python -m pytest tests/                   # all unit tests (HTTP is mocked — no network needed)
python -m pytest tests/test_sources.py    # a single test file
python -m pytest tests/test_sources.py -k crossref   # a single test by name
```

- `tests/test_sources.py` and `tests/test_mcp_tools.py` mock all external calls — they run offline.
- `tests/test_elsevier_live.py` hits live Scopus/ScienceDirect APIs and needs real API keys; it is not part of the offline run.
- Config comes from `config.toml` and env vars (`PUBMED_EMAIL`, `NCBI_API_KEY`, Elsevier keys). End-user install is via `skills/nature-academic-search/install.sh <email>`, which installs deps, copies the server to `~/.claude/mcp_servers/`, and registers it in `~/.claude/.mcp.json`.

## Adding a new skill

Follow the existing router pattern and the contribution guide in `README.md`. Minimum: a `skills/nature-<topic>/` directory with `SKILL.md` (frontmatter + router) and `README.md`; add `manifest.yaml` + `static/` + `references/` if it has routing axes. Then add a row to the Skill index table in `README.md`, and mirror the new folder into `plugins/nature-skills/skills/` if maintaining the Codex bundle.
