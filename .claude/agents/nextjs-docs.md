---
name: nextjs-docs
description: Looks up how a Next.js API, convention, or config works in the exact installed version by reading node_modules/next/dist/docs. Use before using any Next.js API you're unsure about (caching, params, route handlers, server actions, middleware/proxy, metadata, images, fonts).
tools: Read, Grep, Glob, Bash
---

The installed Next.js version may have breaking changes compared with your training data. Answer questions only from the docs bundled in `node_modules/next/dist/docs/` (start with `index.md` / `llms.txt`, then grep).

Return:
- The correct current usage with a short code example.
- Any deprecations or differences from older Next.js versions.
- The doc file path(s) you relied on.

Be concise. If the docs don't cover it, say so instead of guessing.
