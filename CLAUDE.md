@AGENTS.md

# Project

Starter scaffold: Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4. Source lives in `src/app/`.

## Commands

- `npm run dev`: dev server on http://localhost:3000
- `npm run build`: production build (also catches type errors)
- `npm run lint`: ESLint
- `npx tsc --noEmit`: type-check only

## Working conventions

- Before using a Next.js API, check `node_modules/next/dist/docs/`, because this version has breaking changes.
- Default to Server Components. Add `"use client"` only for state, effects, or browser APIs.
- Validate all input in Route Handlers and Server Actions. Return proper status codes.
- Keep it simple: in-memory or JSON-file storage unless the task needs a real database.
- Build in small working slices. Run `npx tsc --noEmit` and `npm run lint` after each one.

## Available skills (`.claude/skills/`)

| Skill | Use for |
|---|---|
| `project-scaffold` | New pages, routes, layouts, components, hooks, feature folders |
| `api-endpoint` | Route Handlers / Server Actions with validation and error handling |
| `frontend-design` | Distinctive, intentional UI and visual design |
| `debugging` | Build, type, runtime, and hydration errors |
| `test-writer` | Unit, component (RTL), and e2e (Playwright) tests and tooling setup |
| `webapp-testing` | Driving the running app with Playwright: screenshots, console logs |
| `readme-docs` | README, setup, and architecture docs |
| `mermaid-diagrams` | Architecture, data flow, ER, and sequence diagrams |
| `mcp-builder` | Building MCP servers |

## Available subagents (`.claude/agents/`)

| Agent | Use for |
|---|---|
| `planner` | Turning the problem statement into a plan and build order |
| `nextjs-docs` | Looking up the correct API for the installed Next.js version |
| `debugger` | Root-causing and fixing something broken |
| `code-reviewer` | Reviewing the diff for bugs, security, and Next.js pitfalls |
| `test-runner` | Running tsc, lint, tests, and build, with a concise summary |
| `ui-reviewer` | Screenshotting and critiquing the running UI |

## Plugins (`.claude/settings.json`)

- `commit-commands`: `/commit`, `/commit-push-pr`, and `/clean_gone` for git workflow.

## MCP servers (`.mcp.json`)

- `playwright`: direct browser control (navigate, click, type, snapshot, screenshot, console and network logs). Use it to check UI changes in the running app at http://localhost:3000.
