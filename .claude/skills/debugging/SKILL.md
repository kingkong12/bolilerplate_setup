---
name: debugging
description: Systematically find and fix bugs in this Next.js/React/TypeScript project, covering runtime errors, failing builds, type errors, hydration mismatches, blank pages, wrong data, stale cache, and broken API routes. Use when the user reports an error, a stack trace, something not working, unexpected behavior, or a failing test or build.
---

# Debugging

Find the cause before changing code. A fix you can't explain is a guess.

## Method

1. **Reproduce.** Get the exact error text, stack trace, URL, and steps. Run the failing command yourself (`npm run build`, `npx tsc --noEmit`, `npm run lint`, `npm test`, or `curl` the route). Check the dev server's terminal output too, since server errors show there, not in the browser.
2. **Read the error properly.** Find the first frame in *this project's* code (`src/...`) in the stack trace; that's usually where to look. Read the whole message: Next.js errors often name the fix.
3. **Isolate.** Narrow down where it breaks: which file, which component, which input. Use `git diff` / `git log -p` to see what changed recently. Comment out or bisect until the smallest failing case remains.
4. **Form one hypothesis** that explains *all* the symptoms, and test it with a log, a breakpoint or a tiny experiment before editing.
5. **Fix the root cause**, not the symptom. Make the smallest change that fixes it, and don't bundle in unrelated refactors.
6. **Verify.** Re-run the reproduction, plus `npx tsc --noEmit` and `npm run lint`, and the tests if present. Remove temporary `console.log`s.
7. **Explain** to the user: the cause, the fix, and how you verified it. Add a regression test when practical (see the test-writer skill).

## Common Next.js problems

| Symptom | Likely cause | Fix |
|---|---|---|
| "Hydration failed" / text content mismatch | Server and client render different output: `Date.now()`, `Math.random()`, `window`/`localStorage` reads during render, locale formatting, invalid HTML nesting (`<div>` in `<p>`, `<a>` in `<a>`) | Move browser-only values into `useEffect`, render them client-only, or make output deterministic; fix the nesting |
| "useState/useEffect only works in Client Components" | Hook used in a Server Component | Add `"use client"` to that file, or move the interactive part into a small client child |
| "Functions cannot be passed directly to Client Components" | Passing a non-serializable prop (function, class instance) from server to client | Pass plain data; define handlers inside the client component or use a Server Action |
| `window is not defined` / `document is not defined` | Browser API runs on the server | Access it in `useEffect`, or `dynamic(() => import(...), { ssr: false })` from a client component |
| `params`/`searchParams` property is undefined, or a sync-access warning | They are Promises in Next.js 15+ | `const { id } = await params` |
| Page shows stale data after a mutation | Cached render or fetch | `revalidatePath`/`revalidateTag` after mutations; check the segment's caching config |
| Env var is `undefined` in the browser | Only `NEXT_PUBLIC_*` vars reach client code; vars are read at build/start | Prefix it if it is truly public (never for secrets), and restart the dev server after editing `.env.local` |
| API route returns 404/405 | Wrong file path/name (`route.ts`), or method not exported | Check `src/app/api/<path>/route.ts` exports the right uppercase method |
| Module not found for `@/...` | Path alias or wrong casing | Check `tsconfig.json` `paths` and that file names match case exactly |
| Styles missing | Class not used literally (dynamic string building), or `globals.css` not imported | Use complete class names in source; check `src/app/layout.tsx` imports `./globals.css` |
| Build passes but dev fails, or the reverse | Stale cache | Stop the server, `rm -rf .next`, restart |

## Tools

- Server-side logs: the terminal running `npm run dev`
- Client-side: browser DevTools console and network tab, or the webapp-testing skill to capture console logs with Playwright
- Types: `npx tsc --noEmit` lists every type error in the project
- `curl -i` to see the raw status, headers and body of a route

## Don'ts

- Don't silence errors with `// @ts-ignore`, `any`, empty `catch` blocks, or `suppressHydrationWarning` unless you've confirmed the mismatch is intentional (for example, a timestamp).
- Don't change several things at once; you won't know which one worked.
- Don't declare it fixed without re-running the reproduction.
