---
name: graphify
description: "Build and query local AST knowledge graphs (graphify-out/) for codebase architecture and dependencies. Never auto-rescan every turn."
license: Apache-2.0
---

# Graphify — Local Codebase Knowledge Graph (Windows)

Use `graphify` CLI (`uv` tool, Python 3.12) to map module relationships without blindly re-reading dozens of files.

## Token-Saving Rules

1. **Fast path first:** If `graphify-out/graph.json` already exists and the user asks an architecture/relationship question, run `graphify query`, `graphify path`, or `graphify explain` directly — do **not** rebuild or rescan the repo.
2. **Do not build for simple lookups:** For a single targeted lookup (`where is X defined`), `grep_search` + ranged `view_file` (`StartLine`/`EndLine`) or `view_code_item` is faster and cheaper.
3. **AST-only updates are free:** `graphify update .` rebuilds code AST edges locally with zero LLM calls. Only run semantic doc/media extraction when explicitly needed.
4. **Never auto-rescan on every turn:** Build or update the graph only on explicit request or after major structural changes.

## Windows PowerShell Quick Commands

```powershell
# Fast zero-LLM code graph build / incremental update
graphify update .

# Query existing graph (cap token output with --budget)
graphify query "How does authentication flow?" --budget 1500
graphify query "Trace payment checkout" --dfs --budget 1500

# Trace shortest path or explain a node & its callers
graphify path "AuthModule" "Database"
graphify explain "verify_token"
```

## Progressive References (Read On Demand)

- Full Windows extraction & clustering pipeline: [windows-pipeline.md](references/windows-pipeline.md)
- Query, path, and explain options: [query.md](references/query.md)
- Incremental updates & cache behavior: [update.md](references/update.md)
- Extraction rules (code + docs): [extraction-spec.md](references/extraction-spec.md)
- Exports (HTML, SVG, GraphML, Neo4j, Obsidian): [exports.md](references/exports.md)
- GitHub URL & multi-repo merge: [github-and-merge.md](references/github-and-merge.md)
- Watch mode & adding URLs: [add-watch.md](references/add-watch.md)
- Audio/video transcription: [transcribe.md](references/transcribe.md)
