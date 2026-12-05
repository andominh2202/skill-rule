---
name: nextjs-turbopack
description: "Next.js/Turbopack guidance covering caching, dev startup, and Next.js 15 middleware.ts vs 16 proxy.ts. Check package.json first."
---

# Next.js and Turbopack

Next.js 16+ uses Turbopack by default for local development: an incremental bundler written in Rust that significantly speeds up dev startup and hot updates.

## When to Use

- **Turbopack (default dev)**: Use for day-to-day development. Faster cold start and HMR, especially in large apps.
- **Webpack (legacy dev)**: Use only if you hit a Turbopack bug or rely on a webpack-only plugin in dev. Disable with `--webpack` (or `--no-turbopack` depending on your Next.js version; check the docs for your release).
- **Production**: Production build behavior (`next build`) may use Turbopack or webpack depending on Next.js version; check the official Next.js docs for your version.

Use when: developing or debugging Next.js 16+ apps, diagnosing slow dev startup or HMR, or optimizing production bundles.

## How It Works

- **Turbopack**: Incremental bundler for Next.js dev. Uses file-system caching so restarts are much faster (e.g. 5–14x on large projects).
- **Default in dev**: From Next.js 16, `next dev` runs with Turbopack unless disabled.
- **File-system caching**: Restarts reuse previous work; cache is typically under `.next`; no extra config needed for basic use.
- **Bundle Analyzer (Next.js 16.1+)**: Experimental Bundle Analyzer to inspect output and find heavy dependencies; enable via config or experimental flag (see Next.js docs for your version).

## Examples

### Commands

```bash
next dev
next build
next start
```

### Usage

Run `next dev` for local development with Turbopack. Use the Bundle Analyzer (see Next.js docs) to optimize code-splitting and trim large dependencies. Prefer App Router and server components where possible.

## Middleware File Naming (Check Next.js Version First)

> [!IMPORTANT]
> **Check `package.json` for the exact Next.js dependency version before reviewing or modifying middleware:**
> - **Pre-Next.js 16 (Next.js 14, 15)**: MUST use `middleware.ts` (or `middleware.js`) at the project root or `src/`. Renaming to `proxy.ts` will **break middleware execution** in Next.js 15.
> - **Next.js 16+**: uses `proxy.ts` at the project root as the successor to `middleware.ts`. Do not flag `proxy.ts` as misnamed in Next.js 16 projects.

The filename change is tied strictly to the **Next.js version**, not to which bundler (Turbopack or webpack) is in use. Always inspect `package.json` to verify the active major version.

Reference: [Next.js proxy docs](https://nextjs.org/docs/app/getting-started/proxy)

## Best Practices

- Stay on a recent Next.js 16.x for stable Turbopack and caching behavior.
- If dev is slow, ensure you're on Turbopack (default) and that the cache isn't being cleared unnecessarily.
- For production bundle size issues, use the official Next.js bundle analysis tooling for your version.
