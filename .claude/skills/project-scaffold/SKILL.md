---
name: project-scaffold
description: Add new pages, routes, layouts, components, hooks, lib modules or feature folders to this Next.js App Router project following its conventions. Use when the user asks to create or scaffold a page, route, screen, component, section, or feature.
---

# Scaffolding in this project

Stack: Next.js 16 (App Router, Turbopack), React, TypeScript (strict), Tailwind CSS v4, ESLint, npm. Source lives in `src/`; import with the `@/` alias (`@/components/Button`), never long relative paths.

Before creating anything, look at what exists (`ls src/app src/components src/lib` and `package.json`) and match it. Existing conventions in the repo win over this file.

## Where things go

```
src/
  app/                      # routes only
    layout.tsx              # root layout (html/body, fonts, globals.css)
    page.tsx                # "/"
    globals.css             # Tailwind import + theme tokens
    (marketing)/            # route group: shares a layout, no URL segment
    dashboard/
      layout.tsx            # nested layout
      page.tsx              # "/dashboard"
      loading.tsx           # Suspense fallback for the segment
      error.tsx             # error boundary ("use client" required)
      [id]/page.tsx         # dynamic segment
    api/                    # Route Handlers (see api-endpoint skill)
  components/               # shared UI; feature-specific UI can sit in components/<feature>/
  lib/                      # pure helpers, data access, clients (no JSX)
  hooks/                    # client-side React hooks (useX.ts)
  types/                    # shared TypeScript types
```

## Rules

- **Server Components by default.** Add `"use client"` only when the file needs state, effects, event handlers or browser APIs, and push it as far down the tree as possible (a small client leaf inside a server page).
- **Route files are thin.** `page.tsx` fetches data and composes components; logic goes in `src/lib`, UI in `src/components`.
- **Dynamic params are async.** In Next.js 15+, `params` and `searchParams` are Promises:
  ```tsx
  export default async function Page({ params }: { params: Promise<{ id: string }> }) {
    const { id } = await params;
  }
  ```
- **Metadata:** export `metadata` (static) or `generateMetadata` (dynamic) from pages and layouts instead of editing `<head>`.
- **Naming:** components in PascalCase files (`UserCard.tsx`), one exported component per file, named exports for components outside `app/`; hooks `useThing.ts`; lib modules lowercase (`format-date.ts`, matching existing style).
- **Styling:** Tailwind utility classes; reuse theme tokens from `globals.css` rather than hard-coded colors. No new CSS files unless needed.
- **Images and links:** `next/image` for images, `next/link` for internal navigation.
- **Types:** explicit prop types (`type Props = {...}`); no `any`.

## Templates

Server page:
```tsx
import type { Metadata } from "next";

export const metadata: Metadata = { title: "Dashboard" };

export default async function DashboardPage() {
  return (
    <main className="mx-auto max-w-5xl p-6">
      <h1 className="text-2xl font-semibold">Dashboard</h1>
    </main>
  );
}
```

Client component:
```tsx
"use client";

import { useState } from "react";

type Props = { initialCount?: number };

export function Counter({ initialCount = 0 }: Props) {
  const [count, setCount] = useState(initialCount);
  return (
    <button className="rounded-md border px-3 py-1" onClick={() => setCount((c) => c + 1)}>
      Count: {count}
    </button>
  );
}
```

Segment error boundary:
```tsx
"use client";

export default function Error({ error, reset }: { error: Error & { digest?: string }; reset: () => void }) {
  return (
    <div className="p-6">
      <p>Something went wrong.</p>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

## After scaffolding

Run `npm run lint` and `npx tsc --noEmit`, then open the new route on the dev server (http://localhost:3000/...) to confirm it renders.
