# SDD: Specify

Create a feature specification from a natural language description. Focuses on **what** and **why** — no tech stack, no implementation details.

## User Input

$ARGUMENTS

## What This Does

Translates a feature description into a structured spec file. The spec captures user stories (each independently testable), functional requirements, success criteria, and assumptions.

**Output**: `.sdd/specs/{{FEATURE_SLUG}}/spec.md`

## Immutable Rule

**This command always creates a new feature. It never modifies, edits, or overwrites any existing file under `.sdd/specs/`.**

This rule has no exceptions — not for small changes, not for "just updating one thing", not for features that sound similar to existing ones. A completed spec is a sealed historical record. Any change to something already built is a new feature with its own spec, its own number, and its own git branch.

If the user's input describes modifying, updating, fixing, replacing, or changing something that already exists in a completed spec — do not edit that spec. Instead, treat the request as a new feature, create a new numbered directory, and write a fresh spec describing the change as its own deliverable.

Examples:
- "Replace the hero image" → new spec `NNN-replace-hero-image`, not an edit to the landing page spec
- "Fix the broken nav link" → new spec `NNN-fix-nav-link`
- "Add dark mode to the dashboard" → new spec `NNN-dashboard-dark-mode`

## Execution Steps

### 1. Read the Template

Before writing anything, read `.sdd/templates/spec-template.md`.
This is the exact structure `spec.md` must follow.
Tokens are in `{{DOUBLE_BRACE}}` format — replace every one of them.
Never add sections not in the template. Never remove sections from the template.

### 2. Generate Feature Slug

From `$ARGUMENTS`, derive a concise 2–4 word slug:
- Lowercase, hyphen-separated
- Remove stop words (a, the, to, for, of, in, etc.)
- Preserve meaningful technical terms (oauth, api, jwt, etc.)
- Examples: "Add user authentication" → `user-auth`, "Build analytics dashboard" → `analytics-dashboard`

### 3. Determine Feature Number

Scan `.sdd/specs/` for existing directories. Take the highest `NNN` prefix and increment by 1.
Start at `001` if no specs exist.
Final slug: `NNN-feature-slug` (e.g. `003-user-auth`)

The new directory must not already exist. If a directory with the same slug already exists, increment the number further until the path is unique. Never write into an existing directory.

### 4. Create Directory

Create `.sdd/specs/{{FEATURE_SLUG}}/`.

### 5. Load Constitution

Read `.sdd/memory/constitution.md` if it exists.
Use it to validate scope — flag anything in the description that conflicts with principles.

### 6. Resolve Every Token

| Token | What to put here |
|-------|-----------------|
| `{{FEATURE_NAME}}` | Human-readable feature name |
| `{{FEATURE_SLUG}}` | `NNN-feature-slug` |
| `{{DATE}}` | Today's date, ISO format |
| `{{OVERVIEW}}` | 2–3 sentences: what, who, what problem it solves |
| `{{USER_STORIES}}` | All user stories with priority, independent test, and acceptance scenarios |
| `{{EDGE_CASES}}` | Boundary conditions and error scenarios |
| `{{FUNCTIONAL_REQUIREMENTS}}` | FR-NNN: System MUST... list |
| `{{KEY_ENTITIES}}` | Named concepts with plain-language descriptions (only if feature involves data) — remove section header if not applicable |
| `{{SUCCESS_CRITERIA}}` | SC-NNN: measurable, technology-agnostic outcomes |
| `{{ASSUMPTIONS}}` | Explicit defaults chosen, out-of-scope declarations, environment dependencies |

### 7. User Stories Format

Each story in `{{USER_STORIES}}` must follow this structure:

```markdown
### Story N — [Brief Title] · PN

[Plain language description of the user journey]

**Why P[N]**: [Value delivered and urgency]

**Independent Test**: [How to verify this story works in complete isolation]

**Acceptance Scenarios**:
1. **Given** [state], **When** [action], **Then** [outcome]
2. **Given** [state], **When** [action], **Then** [outcome]

---
```

Every story must be independently testable — implementing Story 1 alone should yield a working MVP.

### 8. Quality Rules

**DO:**
- Write from the user's perspective
- Make success criteria measurable ("under 2 seconds", "10,000 concurrent users")
- Document all assumptions explicitly, including out-of-scope items

**DO NOT:**
- Mention frameworks, languages, databases, APIs, or cloud providers
- Reference implementation patterns (REST, hooks, ORM, etc.)
- Write acceptance criteria that require knowing how something is built
- Use vague language ("robust", "fast", "intuitive") without measurable definitions

**NEEDS CLARIFICATION limit**: Max 3. Use only when ambiguity materially affects scope or security and no reasonable default exists.

### 9. Constitution Check

If `.sdd/memory/constitution.md` exists, verify no principles are violated.
Flag violations before saving.

### 10. Self-Validate

Before reporting done, check:
- [ ] Every `{{TOKEN}}` replaced — no placeholders remain
- [ ] No implementation details anywhere in the file
- [ ] Every success criterion is measurable and technology-agnostic
- [ ] Every user story has ≥1 acceptance scenario and an independent test
- [ ] Max 3 `[NEEDS CLARIFICATION]` markers, each clearly explained

### 11. Update Status

Before reporting, update the `**Status**:` line in `spec.md`:

```
**Status**: Draft
```

This is the initial status and should already be set by the template. Confirm it reads `Draft` — correct it if it doesn't.

### 12. Report

- Feature slug and number assigned
- Path to spec file
- Status set to: `Draft`
- User stories created (with priorities)
- Any `[NEEDS CLARIFICATION]` items needing resolution
- Constitution check result
- Next step: `/sdd-clarify` if ambiguities remain, otherwise `/sdd-plan`
