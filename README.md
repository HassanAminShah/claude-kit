# Claude Code Starter Kit

A pre-configured Claude Code workspace with agents, skills, MCP servers, hooks, and rules. Copy it once, use it for every project.

Everything is self-contained inside `.claude/` — no external paths, no machine-specific configuration.

## Quick Start

```bash
cp -r claude-code-starter-kit/.claude your-project/
cd your-project
bash .claude/setup/setup.sh   # one-time: installs generic rules to ~/.claude/rules/
```

Then open the project in Claude Code and follow the setup checklist in `CLAUDE.md`.

## Folder Layout

```
.claude/
├── agents/       10 specialist subagents
├── commands/     13 slash commands
├── skills/       28 skills
├── hooks/        13 event hooks + shared lib/
├── rules/        project rules (always-on, path-scoped, typescript)
├── docs/         workflow guide + tech stack template
├── setup/        one-time install: setup.sh, user-rules/, service-templates/,
│                 mcp.json, gitignore.template
└── settings.json hook wiring (uses $CLAUDE_PROJECT_DIR — portable)
```

## How It Works

### Rules Strategy (Context Engineering)

Rules are split into layers to minimize unnecessary context token usage:

| Layer | Location | Loads When |
|-------|----------|------------|
| **User-level** | `~/.claude/rules/` | Every session, every project on this machine |
| **Always-on project** | `.claude/rules/common/` | Every session in this project |
| **Path-scoped** | `.claude/rules/backend-standards.md` | Only when touching `backend/**/*.py` |
| **Path-scoped** | `.claude/rules/frontend-standards.md` | Only when touching `frontend/**/*.{ts,tsx}` |
| **Service-specific** | `backend/CLAUDE.md`, `frontend/CLAUDE.md` | Only when working in that directory |

This means Claude only sees rules relevant to what it's actually working on — less noise, better adherence.

### `.claude/setup/user-rules/` — Generic rules (install once)

```bash
bash .claude/setup/setup.sh
```

Copies 7 generic rules to `~/.claude/rules/`:
- `coding-style.md` — immutability, error handling, file size limits
- `git-workflow.md` — conventional commits, PR process
- `development-workflow.md` — research → plan → TDD → review loop
- `patterns.md` — repository pattern, API response format
- `performance.md` — model selection, context window management
- `security.md` — OWASP checklist, secret management
- `testing.md` — TDD workflow, 80% coverage requirement

These apply to **every project** on your machine. Run setup once; never copy them per-project. The script skips files that already exist, so it's safe to re-run.

### `.claude/rules/` — Project rules

Always-loaded (no `paths` frontmatter):
- `common/agents.md` — agent list and when to use each
- `common/hooks.md` — hook behavior guidance

Path-scoped (edit for your stack):
- `backend-standards.md` — loads on `backend/**/*.py`
- `frontend-standards.md` — loads on `frontend/**/*.{ts,tsx}`

Language-specific:
- `typescript/` — coding-style, hooks, patterns, security, testing

### `.claude/setup/service-templates/` — Subdirectory CLAUDE.md starters

Copy into your actual service directories:

```bash
cp .claude/setup/service-templates/backend/CLAUDE.md backend/CLAUDE.md
cp .claude/setup/service-templates/frontend/CLAUDE.md frontend/CLAUDE.md
cp .claude/setup/service-templates/auth/CLAUDE.md auth/CLAUDE.md
```

Edit each with your service-specific commands, structure, and constraints. These load on demand only when Claude works in that directory.

---

## Included Tools

### Agents (`.claude/agents/`)

| Agent | When to use |
|-------|-------------|
| `planner` | Complex features, new phases, breaking down tasks |
| `architect` | API structure, DB schema, system design |
| `tdd-guide` | Any new feature or bug fix |
| `code-reviewer` | After writing or modifying any code |
| `security-reviewer` | Auth flow, file upload, user input |
| `database-reviewer` | Schema design, migrations, query optimization |
| `build-error-resolver` | TypeScript/Python build errors |
| `e2e-runner` | Critical user flows needing Playwright tests |
| `refactor-cleaner` | Dead code cleanup before releases |
| `doc-updater` | After major features |

### Skills (`.claude/skills/`)

**Backend & data**

| Skill | Purpose |
|-------|---------|
| `api-design` | REST endpoint design, pagination, filtering |
| `backend-patterns` | Node/Express/Next.js API architecture |
| `postgres-patterns` | Query optimization, indexing, RLS |
| `database-migrations` | Alembic/Prisma/Drizzle migration patterns |
| `fastapi-templates` | Production-ready FastAPI scaffolds |

**Frontend & UI**

| Skill | Purpose |
|-------|---------|
| `frontend-patterns` | React/Next.js, Server vs Client Components |
| `frontend-design` | Distinctive, production-grade UI generation |
| `vercel-react-best-practices` | Next.js performance patterns |
| `shadcn` | shadcn/ui component management |
| `web-design-guidelines` | Accessibility and UX audit |

**Auth**

| Skill | Purpose |
|-------|---------|
| `better-auth-best-practices` | Better Auth server/client setup |
| `better-auth-security-best-practices` | Rate limiting, CSRF, session hardening |
| `email-and-password-best-practices` | Verification, reset flows, password policy |
| `create-auth-skill` | Scaffold auth into a new or existing project |

**Testing & quality**

| Skill | Purpose |
|-------|---------|
| `tdd-workflow` | TDD with pytest and Playwright |
| `e2e-testing` | Playwright patterns, Page Object Model |
| `playwright-cli` | Browser automation and test generation |
| `verification-loop` | Prove work is done before marking complete |
| `coding-standards` | Universal clean code rules |

**Security & deployment**

| Skill | Purpose |
|-------|---------|
| `security-review` | Auth checklist, input validation, upload security |
| `security-scan` | Audit your `.claude/` config for misconfigurations |
| `docker-patterns` | Multi-stage Dockerfile, compose setup |
| `multi-stage-dockerfile` | Optimized Dockerfiles for any stack |
| `deployment-patterns` | CI/CD, health checks, rollback strategies |
| `deploy-to-vercel` | Ship to Vercel from the CLI |

**Research & workflow**

| Skill | Purpose |
|-------|---------|
| `fetch-library-docs` | Pull official library docs with token-efficient filtering |
| `search-first` | Search for existing tools before writing custom code |
| `interview` | Discovery conversation before building |

### Commands (`.claude/commands/`)

| Command | What it does |
|---------|-------------|
| `/plan` | Plan before touching code — writes to `tasks/todo.md` |
| `/tdd` | TDD workflow: tests first, then implement |
| `/code-review` | Quality review after writing code |
| `/build-fix` | Fix TypeScript/Python build errors |
| `/e2e` | Generate and run Playwright E2E tests |
| `/quality-gate` | Run all checks before marking phase complete |
| `/refactor-clean` | Clean dead code |
| `/verify` | Verify implementation against plan |
| `/test-coverage` | Check test coverage report |
| `/update-docs` | Update architecture docs after features |
| `/update-codemaps` | Regenerate `docs/CODEMAPS/*` |
| `/learn` | Extract reusable patterns from the session |
| `/skill-create` | Generate a SKILL.md from git history |

### MCP Servers (`.claude/setup/mcp.json`)

Copy to your project root as `.mcp.json`, then fill in the placeholder values.

| Server | Purpose |
|--------|---------|
| `supabase` | DB management, migrations, edge functions |
| `sequential-thinking` | Complex multi-step reasoning |
| `context7` | Up-to-date library documentation |
| `magic` | UI component generation |
| `vercel` | Deployment management |
| `railway` | Backend deployment |
| `shadcn` | shadcn/ui component search |

### Hooks (`.claude/hooks/`)

Wired up in `.claude/settings.json` via `$CLAUDE_PROJECT_DIR`, so they work from any checkout location. Full reference in `.claude/hooks/README.md`.

| Hook | What it does |
|------|-------------|
| `post-edit-format.js` | Auto-formats after file edits (Biome or Prettier) |
| `post-edit-typecheck.js` | Runs `tsc --noEmit` after TS edits |
| `post-edit-console-warn.js` | Warns if `console.log` left in edited file |
| `quality-gate.js` | Runs `ruff` on `.py`, Prettier/Biome on `.ts/.tsx/.js` |
| `check-console-log.js` | Scans all git-modified JS/TS files after each response |
| `pre-bash-git-push-reminder.js` | Reminds to check tests before push |
| `doc-file-warning.js` | Warns on doc files written outside `docs/` |
| `cost-tracker.js` | Tracks token usage and estimated cost per session |
| `suggest-compact.js` | Suggests `/compact` at logical phase transitions |
| `pre-compact.js` | Saves a state marker before context compaction |
| `auto-tmux-dev.js` | Opens dev server in a new terminal window |
| `session-start.js` | Loads previous session, detects stack and package manager |
| `session-end.js` | Persists session summary for cross-session continuity |

---

## Setup Checklist (per new project)

- [ ] `bash .claude/setup/setup.sh` — install user-level rules (once per machine)
- [ ] Edit `.claude/docs/development-stack.md` — document your actual tech choices
- [ ] `cp .claude/setup/mcp.json .mcp.json` — replace placeholder values
- [ ] Replace root `CLAUDE.md` — project identity + non-negotiables
- [ ] Copy `.claude/setup/service-templates/` → service directories, fill in details
- [ ] Edit `.claude/rules/backend-standards.md` — your backend rules
- [ ] Edit `.claude/rules/frontend-standards.md` — your frontend rules
- [ ] Audit `.claude/skills/` — archive anything not relevant to your stack
- [ ] Create `tasks/todo.md` and `tasks/lessons.md`
- [ ] `cp .claude/setup/gitignore.template .gitignore` — extend for your project

---

## Docs

- `.claude/docs/development-stack.md` — tech stack template
- `.claude/docs/workflow.md` — feature loop, phase map, quick reference
- `.claude/hooks/README.md` — hook reference and recipes
- `.claude/setup/service-templates/` — CLAUDE.md templates for each service
- `.claude/setup/user-rules/` — generic rules installed via `.claude/setup/setup.sh`
