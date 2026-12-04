---
name: readme-docs
description: Write or update the README.md and other project documentation (setup guides, architecture notes, environment variable docs, CONTRIBUTING, changelogs, code comments for public APIs). Use when the user asks to document the project, write or fix the README, explain setup, or update docs after a change.
---

# README and docs

Docs are for a reader who has never seen the project. Every command you write must actually work, so check it against `package.json` and the files in the repo before writing it down.

## Gather facts first

- `package.json`: name, scripts, Node engine, key dependencies
- `.env.example` / `.env*` files and `process.env.X` usages (`grep -rn "process.env" src`) for environment variables
- `src/app` tree for routes and `src/app/api` for endpoints
- Existing README / docs, to keep what is still accurate and only change what is wrong

Never copy real secret values from `.env` files into docs; document variable names and what they are for.

## README structure

Keep only the sections that apply:

```markdown
# Project name

One or two sentences: what it does and who it is for.

## Tech stack
Next.js 16 (App Router) · React · TypeScript · Tailwind CSS

## Getting started

Prerequisites: Node.js 20+ and npm.

    npm install
    cp .env.example .env.local   # then fill in the values
    npm run dev

Open http://localhost:3000.

## Scripts
| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server with hot reload |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Environment variables
| Name | Required | Description |
|---|---|---|
| `DATABASE_URL` | yes | Connection string for ... |

## Project structure
    src/app         routes, layouts and API route handlers
    src/components  shared UI components
    src/lib         helpers and data access

## Deployment
How and where it is deployed.
```

## Style

- Lead with what the reader needs to do; put background later.
- Commands go in code blocks, one per line, copy-pasteable, no `$` prompts.
- Short sentences, plain words, define acronyms once.
- Tables for scripts, env vars and endpoints; prose for explanations.
- Link to deeper docs (`docs/architecture.md`) instead of bloating the README.
- Use a Mermaid diagram (see the mermaid-diagrams skill) when a flow is easier to see than read.

## Other docs

- **API docs:** for each endpoint, give the method, path, request body, response shape, status codes and a `curl` example.
- **Code comments / JSDoc:** explain *why*, constraints and non-obvious behavior; don't restate the code.
- **CHANGELOG:** group entries under Added / Changed / Fixed / Removed, newest version first.

## After updating

Re-run any command you documented that you haven't already verified in this session, and check that relative links point to files that exist.
