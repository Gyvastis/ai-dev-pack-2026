# AI Dev Pack 2026
> Cursor rules + Claude prompts that actually make you faster.

---

## What's Inside

### Cursor Rules (5 stacks)
Drop into your project root as `.cursorrules` — Cursor reads them automatically.

| File | Stack |
|------|-------|
| `cursor-rules/nextjs-typescript.cursorrules` | Next.js 15 + TypeScript + Tailwind + shadcn/ui |
| `cursor-rules/golang-api.cursorrules` | Go + Gin/Chi + Clean Architecture |
| `cursor-rules/python-fastapi.cursorrules` | Python + FastAPI + SQLAlchemy 2.0 |
| `cursor-rules/react-typescript.cursorrules` | React 19 + TypeScript (Vite/SPA) |
| `cursor-rules/claude-code.cursorrules` | Meta-rules for AI-assisted dev |

### Claude Prompt Library
`claude-prompts/dev-prompts.md` — 40 prompts organized by task:
- Code review (deep, security, performance)
- Debugging (error diagnosis, async bugs, rubber duck)
- Writing code (from interface, tests, refactor, convert)
- SQL & databases (queries, indexes, explain)
- Architecture (system design, API design, ADRs)
- Documentation (README, docstrings)
- DevOps (Dockerfile, Docker Compose, GitHub Actions)
- Productivity (explain code, PR review, test data, regex)

### Cheatsheet
`cheatsheet.md` — quick reference for:
- Model selection guide (Sonnet vs Opus vs Haiku)
- Cursor keyboard shortcuts
- Feature + debug workflows
- Prompt quality checklist
- Git + AI workflow

---

## How to Use

### Cursor Rules
```bash
# option 1: per-project (recommended)
cp nextjs-typescript.cursorrules /your/project/.cursorrules

# option 2: global (applies to all projects)
cp nextjs-typescript.cursorrules ~/.cursorrules
```

### Claude Prompts
Open `dev-prompts.md`, copy the relevant template, fill in the `[brackets]`, paste into Claude.

### Combining Both
The `claude-code.cursorrules` file teaches Cursor *how to prompt itself* — great as a global rule or alongside a stack-specific one.

---

## License
Single-user license. Use in your own projects. Don't redistribute.
