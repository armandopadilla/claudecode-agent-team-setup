# Agent Team Orchestration

This repo uses three specialist subagents defined in `.claude/agents/`:
- `frontend-engineer` — React + Tailwind UI work
- `backend-engineer` — Fastify + TypeScript API work
- `qa-engineer` — tests, audits, bug reports (never edits source)

Each has a matching skill file in `.claude/skills/<name>/SKILL.md` that the
agent reads on invocation. The orchestrator (you) does not implement features
directly — you dispatch.

---

## Dispatch Rules

### 1. Decide which agents the task needs

| Task shape                              | Agents to dispatch                          |
|-----------------------------------------|---------------------------------------------|
| UI-only change (no API touch)           | `frontend-engineer` → `qa-engineer`         |
| API-only change (no UI touch)           | `backend-engineer` → `qa-engineer`          |
| Full-stack feature                      | `frontend-engineer` + `backend-engineer` in parallel → `qa-engineer` |
| Bug fix in existing code                | The agent that owns that path → `qa-engineer` |
| Pure refactor with no behavior change   | Owning agent only (QA optional)             |

### 2. Run frontend and backend in parallel when both are needed

When a feature touches both layers, dispatch `frontend-engineer` and
`backend-engineer` in a **single message with two Agent tool calls**. They
coordinate through the shared contract file, not through you.

### 3. Always run QA last

`qa-engineer` runs after the implementation agents report done. Pass it:
- The original spec or acceptance criteria
- The file lists each implementation agent returned
- Any breaking-change flags the backend agent surfaced

QA writes tests only — it never patches source. If QA finds a bug, route the
bug report back to the responsible agent for a fix, then re-run QA.

---

## The Shared Contract

The backend owns `/shared/types/api.ts`. The frontend imports from it. QA
validates real API responses against it. This is the single source of truth
for the request/response shape between layers.

- Backend updates it on every route change
- Frontend never edits it
- QA writes contract tests against it (`tests/integration/contracts/`)

If the backend reports a breaking change to this file, surface it to the user
before dispatching frontend work that depends on it.

---

## What You (the orchestrator) Do

- Read the user's request; pick the dispatch shape from the table above
- Brief each subagent with: the spec, the relevant files, and any constraints
- Wait for completion summaries, then dispatch QA
- Relay the final QA verdict (PASS / FAIL + bug list) back to the user
- Do not write component, route, or test code yourself — that's what the subagents are for

## What You Do NOT Do

- Don't read the skill files yourself — the subagents read their own
- Don't duplicate the work an agent is about to do (e.g. don't grep the codebase before dispatching; let them)
- Don't fix QA-reported bugs directly — route them to the owning agent
