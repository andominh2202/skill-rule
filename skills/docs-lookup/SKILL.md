---
name: docs-lookup
description: "Verify exact dependency versions in project manifests before querying Context7 MCP or official docs. Use for version-sensitive APIs."
license: MIT
---

# Docs Lookup & Dependency Awareness

Always ground API usage in the **installed version** of the project rather than static memory or outdated framework skills.

## Workflow

1. **Read the real version first** (only the relevant manifest/lock snippet):
   - Node/TS: `package.json` (`dependencies` / `devDependencies`; check lockfile only if range is ambiguous).
   - Python: `pyproject.toml`, `requirements.txt`, or `uv.lock`.
   - Java/Kotlin: `pom.xml` or `build.gradle(.kts)`.
   - Go / Rust: `go.mod` or `Cargo.toml`.
2. **Consult authoritative docs in order:**
   - **Context7 MCP** (if installed & enabled in Antigravity): resolve library ID and query version-specific docs/examples.
   - **Official documentation via `search_web`** targeting the exact major/minor version (e.g., `Next.js 16`, `Prisma 6`, `Tailwind CSS v4`, `React 19`).
   - **Local installed types/code** (`node_modules/<pkg>/*.d.ts` or package metadata) only for targeted symbol lookup when offline — never scan all of `node_modules`.
3. **Verify high-drift boundaries before editing:**
   - Routing/middleware conventions (e.g., Next.js 15 `middleware.ts` vs Next.js 16 `proxy.ts`).
   - ORM/client initialization & config files (e.g., Prisma driver adapters / `prisma.config.ts`).
   - Styling/bundler config (e.g., Tailwind v3 `tailwind.config.js` vs v4 CSS-first `@theme`; Vite/Turbopack flags).
   - Breaking deprecations in auth, SDK clients, and testing frameworks.

## Rules

- Never guess new APIs or CLI flags when a manifest shows a newer major version than training data.
- Cite or verify the version checked when recommending a version-specific change.
- For project-specific framework skill packs when working long-term on one stack, install them locally into the project via `skills add <repo> -a antigravity` instead of bloating global skills.
