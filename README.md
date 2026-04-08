# SDD Claude Commands

Spec-Driven Development workflow for Claude Code. Drop this into any project and get a full SDD pipeline as slash commands — with enforced templates, git automation, and prerequisite validation.

## Installation

Copy everything into your project root:

```bash
# From the unzipped folder, copy into your project
cp -r .claude/ your-project/
cp -r .sdd/ your-project/
```

Make the hook scripts executable:

```bash
chmod +x .claude/hooks/*.sh
```

Your project will look like:

```
your-project/
├── .claude/
│   ├── commands/          ← slash commands (8 files)
│   ├── hooks/             ← lifecycle automation (3 scripts)
│   └── settings.json      ← wires hooks to Claude Code events
├── .sdd/
│   ├── templates/         ← enforced structure for all SDD files
│   └── memory/            ← created on first /sdd-constitution run
│       └── constitution.md
└── .sdd/specs/            ← created on first /sdd-specify run
    └── 001-feature-slug/
        ├── spec.md
        ├── plan.md
        ├── research.md
        ├── data-model.md
        ├── contracts/
        ├── tasks.md
        └── checklists/
```

## Workflow

```
/sdd-constitution  →  /sdd-specify  →  /sdd-clarify  →  /sdd-plan
                                                              ↓
                   /sdd-implement  ←  /sdd-analyze  ←  /sdd-tasks
```

`/sdd-checklist` is optional and can run after `/sdd-specify` or `/sdd-plan`.

## Commands

| Command | When to Use | Output |
|---------|-------------|--------|
| `/sdd-constitution` | Once per project; update when principles change | `.sdd/memory/constitution.md` |
| `/sdd-specify <description>` | Start of every feature | `.sdd/specs/NNN-slug/spec.md` |
| `/sdd-clarify` | After specify, before plan — when spec has gaps | Updates `spec.md` in place |
| `/sdd-plan <stack>` | After spec is solid | `plan.md`, `research.md`, `data-model.md`, `contracts/` |
| `/sdd-tasks` | After plan | `tasks.md` |
| `/sdd-analyze` | After tasks, before implement | Read-only report |
| `/sdd-checklist <domain>` | Optional — validates requirements quality | `checklists/<domain>.md` |
| `/sdd-implement` | When ready to build | Your feature code |

## Hooks (Automatic)

Three bash scripts run automatically via Claude Code's hook system:

### `on-spec-created.sh` — PostToolUse (Write)
Fires when Claude writes a `spec.md` file. Automatically creates a git branch named after the feature slug (e.g. `001-user-auth`). No branch is created if you're not in a git repo or the branch already exists.

### `validate-prerequisites.sh` — PreToolUse (Write)
Fires before Claude writes any SDD artifact. Enforces the dependency chain:
- Writing `plan.md` → `spec.md` must exist
- Writing `tasks.md` → `plan.md` must exist
- Writing `research.md`, `data-model.md`, `contracts/*` → `spec.md` must exist

If a prerequisite is missing, the write is **blocked** with a clear error message.

### `on-plan-complete.sh` — Stop
Fires when a Claude session ends. If a `plan.md` exists, it extracts the tech stack and rewrites `CLAUDE.md` at the project root — keeping Claude's context accurate across sessions automatically.

## Templates

All SDD files follow strict templates stored in `.sdd/templates/`. Every command reads its template before writing and must replace all `{{TOKEN}}` placeholders — no tokens may remain in the output.

| Template | Used By | Tokens |
|----------|---------|--------|
| `spec-template.md` | `/sdd-specify` | FEATURE_NAME, FEATURE_SLUG, DATE, OVERVIEW, USER_STORIES, EDGE_CASES, FUNCTIONAL_REQUIREMENTS, KEY_ENTITIES, SUCCESS_CRITERIA, ASSUMPTIONS |
| `plan-template.md` | `/sdd-plan` | FEATURE_NAME, FEATURE_SLUG, DATE, SUMMARY, LANGUAGE_VERSION, PRIMARY_DEPENDENCIES, STORAGE, TESTING, TARGET_PLATFORM, PROJECT_TYPE, PERFORMANCE_GOALS, CONSTRAINTS, CONSTITUTION_CHECK, SOURCE_STRUCTURE, COMPLEXITY_TRACKING |
| `tasks-template.md` | `/sdd-tasks` | FEATURE_NAME, FEATURE_SLUG, PHASE_SETUP, PHASE_FOUNDATION, STORY_PHASES, PHASE_POLISH, DEPENDENCIES, PARALLEL_OPPORTUNITIES, IMPLEMENTATION_STRATEGY |
| `constitution-template.md` | `/sdd-constitution` | PROJECT_NAME, PRINCIPLES, QUALITY_GATES, GOVERNANCE, CONSTITUTION_VERSION, RATIFICATION_DATE, LAST_AMENDED_DATE |
| `checklist-template.md` | `/sdd-checklist` | CHECKLIST_TYPE, FEATURE_NAME, DATE, CHECKLIST_SECTIONS, CHECKLIST_NOTES |

## Usage Examples

```
/sdd-constitution Create principles for a multi-tenant SaaS: TDD mandatory, PostgreSQL only, no client-side secrets

/sdd-specify Build a case management system where lawyers can create, track, and close legal cases with deadlines

/sdd-clarify

/sdd-plan Next.js 15 App Router, Supabase (PostgreSQL + Auth), Tailwind v4, Vercel AI SDK

/sdd-tasks

/sdd-analyze

/sdd-implement
```

## Philosophy

| Layer | Focus | Rule |
|-------|-------|------|
| **Spec** | What & why | No tech stack, no implementation details |
| **Plan** | How | Tech stack, architecture, contracts |
| **Tasks** | Execute | File-level, dependency-ordered, independently testable |
| **Constitution** | Laws | Non-negotiable — everything else must respect it |

Each user story is independently testable. Story 1 alone = a working MVP. This enables incremental delivery and reduces risk.

## No External Dependencies

Pure markdown instructions + bash scripts. No `uv`, no Python packages, no npm. The bash scripts use only standard Unix tools (`git`, `grep`, `sed`, `python3` for JSON parsing).
