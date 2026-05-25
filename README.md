# Agent Team

A Claude Code multi-agent setup for building full-stack web applications with a
React + Tailwind frontend, a Fastify + TypeScript backend, and a dedicated QA
specialist. The orchestrator (Claude Code itself) dispatches work to the right
specialist instead of doing everything in a single context.

---

## What's in this Repo

```
.
├── CLAUDE.md                          # Orchestration rules for the main agent
├── .claude/
│   ├── settings.json                  # Hooks + permissions
│   ├── agents/
│   │   ├── frontend-engineer.md       # UI specialist agent definition
│   │   ├── backend-engineer.md        # API specialist agent definition
│   │   └── qa-engineer.md             # Test/audit specialist agent definition
│   └── skills/
│       ├── frontend-engineer/SKILL.md # Detailed rulebook for the frontend agent
│       ├── backend-engineer/SKILL.md  # Detailed rulebook for the backend agent
│       └── qa-engineer/SKILL.md       # Detailed rulebook for the QA agent
└── README.md
```

There is no application code yet — this repo is the **team configuration**.
Drop these `.claude/` and `CLAUDE.md` files into any project to get the same
three-agent workflow.

---

## The Agents

### `frontend-engineer`
Handles all UI work: React components, pages, layouts, styling, and
client-side state. Enforces:
- React 19 + TypeScript strict mode, functional components only
- Tailwind 4.x utility-first styling (no custom CSS unless unavoidable)
- WCAG 2.1 AA accessibility on every component
- Mobile-first responsive design tested at 375px / 768px / 1440px
- Unit + functional tests with Vitest, RTL, and axe

Never touches API routes, server code, or shared types.

### `backend-engineer`
Handles all server-side work: Fastify routes, services, plugins, database
models, and authentication. Enforces:
- Fastify 5.x with Zod for input validation on every route
- TypeScript strict mode, no `any`, no raw SQL
- Drizzle ORM for database access and migrations
- `@fastify/helmet`, `@fastify/cors`, `@fastify/rate-limit` on every app
- Unit tests for services + integration tests with `light-my-request`

Owns the shared contract file (`/shared/types/api.ts`) that the frontend
imports and QA validates against.

### `qa-engineer`
Runs **after** the implementation agents complete. Audits what was built
against the spec and writes tests — never patches source code. Produces:
- Integration tests at the frontend ↔ backend boundary (MSW)
- Contract tests verifying API responses match TypeScript types (Zod)
- Adversarial unit tests (XSS, boundary values, null inputs, offline, etc.)
- Playwright E2E flows for primary user journeys
- Responsive regression tests at the three required breakpoints
- Bug reports identifying responsible agent + file + line

If QA finds a bug, the orchestrator routes the report back to the owning
agent for a fix, then re-runs QA.

---

## How a Feature Flows Through the Team

```
User request
   │
   ▼
Orchestrator (Claude Code)
   │
   ├── UI + API change? ──► frontend-engineer ║ backend-engineer  (parallel)
   ├── UI only?         ──► frontend-engineer
   └── API only?        ──► backend-engineer
                              │
                              ▼
                          qa-engineer
                              │
                              ▼
                          PASS / FAIL + bug list
```

Frontend and backend coordinate through `/shared/types/api.ts`, not through
the orchestrator. See `CLAUDE.md` for the full dispatch rules.

---

## Setup — IMPORTANT

**Project paths in the skill and agent files assume a specific repo layout
(`/src/`, `/shared/`, `/tests/`, `/e2e/`, etc.). You must update these to
match your project before using the team.** Specifically check:

- `.claude/agents/backend-engineer.md` — the path allowlist (`/src/routes/`, `/src/services/`, etc.)
- `.claude/agents/frontend-engineer.md` — currently has no explicit path list, but the skill assumes `/src/components/`, `/src/app/`, `/src/hooks/`
- `.claude/agents/qa-engineer.md` — the read/write boundaries and the contract path
- `.claude/skills/*/SKILL.md` — the folder structure diagrams in each skill
- `.claude/settings.json` — the `PostToolUse` hook currently points at a
  placeholder (`/path/to/link-check.sh`); replace or remove it

Also confirm your `package.json` provides the scripts the agents call:
`npm run test:run`, `npm run test:coverage`, `npm run test:e2e`. The agents
will fail loudly if these don't exist.

---

## Next Phase — MCP Integrations

The next iteration of this team will add MCP servers so the agents can reach
beyond the local filesystem:

- **Playwright MCP** — let `qa-engineer` drive a real browser for E2E and
  visual regression instead of writing test files blindly
- **GitHub MCP** — let any agent open PRs, read issues, comment on reviews,
  and check CI status as part of its workflow
- **Jira MCP** — let the orchestrator pull tickets directly as feature specs
  and post status updates back when work completes

Until those land, agents work from spec text passed in by the user and
report results back to the orchestrator only.
