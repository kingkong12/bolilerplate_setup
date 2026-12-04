---
name: test-writer
description: Write and run tests for this Next.js project, covering unit tests for lib functions, component tests with React Testing Library, and end-to-end tests with Playwright, and set up the test tooling if it is missing. Use when the user asks to add tests, improve coverage, test a component/route/function, or set up testing.
---

# Writing tests

## 1. Check the setup first

Look at `package.json` for `vitest`, `@testing-library/react`, `@playwright/test` and a `test` script. If tooling is missing, tell the user what you are about to install, then set it up:

**Unit and component tests (Vitest + React Testing Library):**

```bash
npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom @testing-library/user-event @testing-library/jest-dom vite-tsconfig-paths
```

`vitest.config.mts`:
```ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import tsconfigPaths from "vite-tsconfig-paths";

export default defineConfig({
  plugins: [tsconfigPaths(), react()],
  test: {
    environment: "jsdom",
    setupFiles: ["./vitest.setup.ts"],
    include: ["src/**/*.test.{ts,tsx}"],
  },
});
```

`vitest.setup.ts`:
```ts
import "@testing-library/jest-dom/vitest";
```

Add scripts: `"test": "vitest run"`, `"test:watch": "vitest"`.

**End-to-end (Playwright):** `npm init playwright@latest` (choose TypeScript, `e2e` folder), then in `playwright.config.ts` set `webServer: { command: "npm run dev", url: "http://localhost:3000", reuseExistingServer: true }` and `use.baseURL: "http://localhost:3000"`. Add `"test:e2e": "playwright test"`.

## 2. Choose the test level

| What | Level | Location |
|---|---|---|
| Pure functions in `src/lib` | Unit (Vitest) | next to the file: `format-date.test.ts` |
| Client components, hooks | Component (RTL) | `Counter.test.tsx` next to the component |
| Route Handlers | Unit: call the exported `GET`/`POST` with a `NextRequest` | `route.test.ts` |
| Async Server Components, full flows, navigation | E2E (Playwright) | `e2e/*.spec.ts` |

Vitest cannot render async Server Components; test those with Playwright, and test the logic they call as unit tests.

## 3. Templates

Unit:
```ts
import { describe, expect, it } from "vitest";
import { formatPrice } from "@/lib/format-price";

describe("formatPrice", () => {
  it("formats cents as dollars", () => {
    expect(formatPrice(1999)).toBe("$19.99");
  });
  it("handles zero", () => {
    expect(formatPrice(0)).toBe("$0.00");
  });
});
```

Component (query by role and visible text, the way a user finds things):
```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it } from "vitest";
import { Counter } from "@/components/Counter";

it("increments when clicked", async () => {
  render(<Counter />);
  await userEvent.click(screen.getByRole("button", { name: /count: 0/i }));
  expect(screen.getByRole("button", { name: /count: 1/i })).toBeInTheDocument();
});
```

Route Handler:
```ts
import { NextRequest } from "next/server";
import { expect, it } from "vitest";
import { POST } from "@/app/api/items/route";

it("rejects an empty name with 422", async () => {
  const req = new NextRequest("http://localhost/api/items", {
    method: "POST",
    body: JSON.stringify({ name: "" }),
  });
  const res = await POST(req);
  expect(res.status).toBe(422);
});
```

E2E:
```ts
import { expect, test } from "@playwright/test";

test("home page loads", async ({ page }) => {
  await page.goto("/");
  await expect(page.getByRole("main")).toBeVisible();
});
```

## 4. What makes a good test

- Test behavior through public inputs and outputs, not implementation details or internal state.
- Cover the happy path, edge cases (empty, zero, max length, missing optional fields) and the error path.
- One reason to fail per test; descriptive names (`"rejects an empty name with 422"`).
- Mock only at boundaries (network, database, time) with `vi.mock` / `vi.useFakeTimers`; never mock the unit under test.
- No snapshot tests for large trees; assert on what matters.

## 5. Run and report

Run `npm test` (and `npm run test:e2e` if relevant). Report the actual pass/fail counts. If a test fails, decide whether the test or the code is wrong before changing either. Never weaken an assertion just to make it pass.
