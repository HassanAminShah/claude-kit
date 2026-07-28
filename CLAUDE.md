# CLAUDE.md — Claude Code Starter Kit

A pre-configured Claude Code workspace. Drop in `.claude/` → run setup → build.

Everything the kit needs lives inside `.claude/`. Nothing here points outside this folder.

## First-Time Setup (run once per machine)

```bash
bash .claude/setup/setup.sh   # copies .claude/setup/user-rules/ → ~/.claude/rules/ (applies to ALL projects)
```

Then for each new project:
1. **Audit** — archive anything irrelevant to your stack (`mv .claude/skills/X .claude/archive/`)
2. **Update stack** — edit `.claude/docs/development-stack.md` with your tech choices
3. **Configure MCP** — `cp .claude/setup/mcp.json .mcp.json`, then replace placeholder values
4. **Replace CLAUDE.md** — swap this file with your project identity and non-negotiables
5. **Add service CLAUDE.md files** — copy from `.claude/setup/service-templates/` into `backend/`, `frontend/`, `auth/`
6. **Add path-scoped rules** — edit `.claude/rules/backend-standards.md` and `frontend-standards.md` for your stack
7. **Add .gitignore** — `cp .claude/setup/gitignore.template .gitignore`, then extend
8. **Initialize tasks** — create `tasks/todo.md` and `tasks/lessons.md`

## What's Included

| Category | Contents |
|----------|----------|
| Agents | planner, architect, tdd-guide, code-reviewer, security-reviewer, database-reviewer, build-error-resolver, e2e-runner, refactor-cleaner, doc-updater |
| Skills | 28 skills — api-design, postgres-patterns, database-migrations, security-review, frontend-patterns, e2e-testing, tdd-workflow, docker-patterns, deployment-patterns, coding-standards, and more (browse `.claude/skills/`) |
| Commands | /plan, /tdd, /code-review, /build-fix, /e2e, /quality-gate, /refactor-clean, /verify, /test-coverage, /update-docs, /update-codemaps, /learn, /skill-create |
| Hooks | 13 hooks — formatting, type-checking, quality gates, session continuity, cost tracking (see `.claude/hooks/README.md`) |
| MCP Servers | supabase, sequential-thinking, context7, magic, vercel, railway, shadcn (template at `.claude/setup/mcp.json`) |
| Rules (project) | common/agents.md, common/hooks.md (always-loaded), backend-standards.md, frontend-standards.md (path-scoped), typescript/ |
| Rules (user) | coding-style, git-workflow, development-workflow, patterns, performance, security, testing — installed via `.claude/setup/setup.sh` |

## Rules Strategy

- **`~/.claude/rules/`** — generic rules that load for every project on your machine (set up once via `.claude/setup/setup.sh`)
- **`.claude/rules/common/`** — always-loaded project rules (agents, hooks)
- **`.claude/rules/backend-standards.md`** — loads only when touching `backend/**/*.py`
- **`.claude/rules/frontend-standards.md`** — loads only when touching `frontend/**/*.{ts,tsx}`

## Workflow Orchestration

**Plan mode:** Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions). Write plan to `tasks/todo.md`. Check in with user before implementation starts.

**Subagents:** Use subagents liberally. Keep the main context clean. Delegate research, review, and parallel work to agents.

**Self-improvement loop:** After any user correction, immediately update `tasks/lessons.md`. Read it before starting new work.

**Verification before done:** Never mark a task complete without proving it works. Run tests, confirm the feature behaves as specified.

**Demand elegance:** For non-trivial changes, ask "is there a more elegant way?" before writing.

**Autonomous bug fixing:** When given a bug — fix it. Don't ask unless reproduction steps are genuinely unclear.

## Task Management

1. Plan First — write plan to `tasks/todo.md` with checkable items
2. Verify Plan — check in with user before implementation
3. Track Progress — mark `[x]` complete as you go
4. Capture Lessons — update `tasks/lessons.md` after any correction

## Docs

- `README.md` — full kit contents and how to adapt
- `.claude/docs/development-stack.md` — your tech choices (update first)
- `.claude/docs/workflow.md` — feature loop, phase map, quick reference
- `.claude/hooks/README.md` — what each hook does and how to add your own
- `.claude/setup/service-templates/` — CLAUDE.md templates for backend/, frontend/, auth/
- `.claude/setup/user-rules/` — generic rules to install at `~/.claude/rules/`
