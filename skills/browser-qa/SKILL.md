---
name: browser-qa
description: "Live browser verification and Playwright E2E QA via @playwright/cli (DOM, console/network errors, responsive). Frontend/UI tasks only."
license: Apache-2.0
---

# Browser QA & Visual Verification (`playwright-cli`)

Uses Microsoft's `@playwright/cli` over shell commands instead of heavy MCP tool schemas to keep context lean.

## When to Activate

- Verifying frontend UI changes in a real browser (layout, interactions, forms, routing).
- Checking browser console errors, failed network requests, and responsive viewports.
- Writing or stabilizing Playwright E2E tests.
- Skip for pure backend, CLI, or database-only tasks.

## Windows PowerShell Quick Workflow

Prefer installed Edge (`--browser=msedge`) or Chrome (`--browser=chrome`) so no extra browser download is needed:

```powershell
# 1. Open target URL (use headless by default; add --headed only if requested)
playwright-cli open --browser=msedge "http://localhost:3000"

# 2. Inspect DOM snapshot (accessibility tree with element refs e1, e2...)
playwright-cli snapshot

# 3. Check console and network errors
playwright-cli console
playwright-cli network

# 4. Test responsive viewports (mobile / tablet / desktop)
playwright-cli resize 375 812
playwright-cli screenshot --filename=qa-mobile.png
playwright-cli resize 1440 900
playwright-cli screenshot --filename=qa-desktop.png

# 5. Interact via refs from snapshot, then ALWAYS close session
playwright-cli click e5
playwright-cli close
```

## Notes for Antigravity on Windows

- Local dev servers started inside the sandbox are only reachable from the same command; for multi-command `playwright-cli` checks against localhost or persistent daemon access under `AppData\Local\ms-playwright`, run with appropriate host access and always run `playwright-cli close` afterward.
- Delete temporary `.playwright-cli/` artifacts or screenshots before finishing unless the user asked to keep them.

## Progressive References (Read On Demand)

- Full CLI command cheatsheet: [playwright-cli-commands.md](references/playwright-cli-commands.md)
- Page Object Model & flaky-test fixes: [e2e-patterns.md](references/e2e-patterns.md)
- Playwright test writing & generation: [playwright-tests.md](references/playwright-tests.md), [test-generation.md](references/test-generation.md)
- Mocking, auth state, tracing, sessions: [request-mocking.md](references/request-mocking.md), [storage-state.md](references/storage-state.md), [tracing.md](references/tracing.md), [session-management.md](references/session-management.md)
