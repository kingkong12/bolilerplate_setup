---
name: api-endpoint
description: Create or change backend endpoints in this Next.js project, either Route Handlers (src/app/api/**/route.ts) or Server Actions, with input validation, typed responses, proper status codes and error handling. Use when the user asks for an API route, endpoint, REST resource, webhook, form submission handler, or server action.
---

# API endpoints in Next.js (App Router)

## Pick the right tool

- **Server Action** (`"use server"` function): mutations triggered by this app's own forms and buttons. No URL to maintain, works with progressive enhancement.
- **Route Handler** (`src/app/api/<name>/route.ts`): anything called by something other than this app's React tree, such as external clients, webhooks, mobile apps, or `fetch` from client code that needs a stable URL. Also for non-JSON responses (files, streams).
- **Neither**: reading data for a page. Fetch it directly in the Server Component, or in a `src/lib` function the page calls.

## Validation

Validate every input at the boundary. Use `zod` (install with `npm install zod` if it is not in `package.json`; tell the user you added it). Never trust `params`, query strings, bodies, or form data.

## Route Handler template

```ts
// src/app/api/items/route.ts
import { NextResponse, type NextRequest } from "next/server";
import * as z from "zod";

const CreateItem = z.object({
  name: z.string().trim().min(1).max(100),
  quantity: z.number().int().min(0).default(1),
});

export async function GET(request: NextRequest) {
  const limit = Number(request.nextUrl.searchParams.get("limit") ?? 20);
  // const items = await listItems({ limit });
  return NextResponse.json({ items: [], limit });
}

export async function POST(request: NextRequest) {
  let body: unknown;
  try {
    body = await request.json();
  } catch {
    return NextResponse.json({ error: "Body must be valid JSON" }, { status: 400 });
  }

  const parsed = CreateItem.safeParse(body);
  if (!parsed.success) {
    return NextResponse.json(
      { error: "Invalid input", issues: z.flattenError(parsed.error).fieldErrors },
      { status: 422 },
    );
  }

  try {
    // const item = await createItem(parsed.data);
    return NextResponse.json({ item: parsed.data }, { status: 201 });
  } catch (error) {
    console.error("POST /api/items failed", error);
    return NextResponse.json({ error: "Internal server error" }, { status: 500 });
  }
}
```

Dynamic segment (`src/app/api/items/[id]/route.ts`): the second argument's `params` is a Promise.

```ts
export async function GET(_req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  // const item = await getItem(id);
  // if (!item) return NextResponse.json({ error: "Not found" }, { status: 404 });
}
```

## Server Action template

```ts
// src/app/items/actions.ts
"use server";

import { revalidatePath } from "next/cache";
import * as z from "zod";

const CreateItem = z.object({ name: z.string().trim().min(1).max(100) });

export type ActionState = { ok: boolean; error?: string };

export async function createItem(_prev: ActionState, formData: FormData): Promise<ActionState> {
  const parsed = CreateItem.safeParse({ name: formData.get("name") });
  if (!parsed.success) return { ok: false, error: "Name is required" };

  // await db.item.create({ data: parsed.data });
  revalidatePath("/items");
  return { ok: true };
}
```

Use it from a client form with `useActionState(createItem, { ok: false })`.

## Rules

- **Status codes:** 200 read, 201 created, 204 deleted (no body), 400 malformed, 401 unauthenticated, 403 forbidden, 404 missing, 409 conflict, 422 validation failed, 500 unexpected.
- **One error shape** across the API: `{ error: string, issues?: ... }`.
- **Don't leak internals:** log the real error server-side, return a generic message.
- **Auth first:** check the session/permissions before reading the body or touching data. Server Actions are public HTTP endpoints too, so they need the same checks.
- **Secrets** come from `process.env` on the server only. Never prefix a secret with `NEXT_PUBLIC_`.
- **Business logic lives in `src/lib`**, so handlers and actions stay thin and testable.
- **Caching:** after a mutation, call `revalidatePath`/`revalidateTag` so pages show fresh data.

## Verify

With the dev server running:

```bash
curl -i http://localhost:3000/api/items
curl -i -X POST http://localhost:3000/api/items -H 'Content-Type: application/json' -d '{"name":"Test"}'
curl -i -X POST http://localhost:3000/api/items -H 'Content-Type: application/json' -d '{"name":""}'   # expect 422
```

Then run `npx tsc --noEmit` and `npm run lint`.
