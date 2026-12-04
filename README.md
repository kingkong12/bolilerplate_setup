This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Building with Claude Code

This repo comes with Claude Code skills (`.claude/skills/`) and subagents (`.claude/agents/`). Run `/agents` to list the agents. Ask for one by name ("use the planner agent to…") or @-mention it (`@agent-planner`).

Suggested workflow:

```mermaid
flowchart TD
    problem["Problem statement"] --> planner["planner agent<br/>plan + build order"]
    planner --> slice["Pick next slice"]
    slice --> docs["nextjs-docs agent<br/>check API for this Next.js version"]
    docs --> build["Build the slice<br/>skills: project-scaffold, api-endpoint, frontend-design"]
    build --> verify["test-runner agent<br/>tsc + lint + tests + build"]
    verify -->|fails| debugger["debugger agent / debugging skill"]
    debugger --> verify
    verify -->|passes| ui["ui-reviewer agent<br/>screenshots + console errors"]
    ui --> review["code-reviewer agent"]
    review --> more{"More slices?"}
    more -->|yes| slice
    more -->|no| finish["Docs + tests<br/>skills: readme-docs, test-writer, mermaid-diagrams"]
```

| Stage | Use |
|---|---|
| Plan | `planner` agent |
| Look up Next.js APIs | `nextjs-docs` agent |
| Build | `project-scaffold`, `api-endpoint`, `frontend-design` skills |
| Verify | `test-runner` agent, `test-writer` skill |
| Fix | `debugger` agent, `debugging` skill |
| Check the UI | `ui-reviewer` agent, `webapp-testing` skill |
| Review | `code-reviewer` agent |
| Document | `readme-docs`, `mermaid-diagrams` skills |

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
