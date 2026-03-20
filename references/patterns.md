# The Five Design Patterns — Full Reference

## Table of Contents

1. [Tool Wrapper](#1-tool-wrapper)
2. [Generator](#2-generator)
3. [Reviewer](#3-reviewer)
4. [Inversion](#4-inversion)
5. [Pipeline](#5-pipeline)
6. [Composition Rules](#6-composition-rules)
7. [Anti-Patterns](#7-anti-patterns)

---

## 1. Tool Wrapper

**Purpose**: Give an agent on-demand context for a specific library, API, or technology.

**Problem it solves**: Instead of hardcoding API conventions into the system prompt (wasting tokens when unused), package them into a skill that loads only when the agent works with that technology.

### Structure

```
tool-wrapper-skill/
├── SKILL.md              # Detection logic + key patterns
└── references/
    └── conventions.md    # Full API docs, patterns, anti-patterns
```

### SKILL.md Template

```markdown
---
name: [library]-guide
description: >
  Apply [library] best practices and conventions when writing or reviewing
  [library] code. Triggers when user prompt or project files reference [library].
---

# [Library] Guide

## Detection
Activate when any of these appear in user prompt or project context:
- Import statements: `import [library]`, `from [library]`
- Config files: `[library].config.*`
- User mentions: "[library]", "[library abbreviation]"

## Conventions
Read `references/conventions.md` and treat as authoritative.

## Key Patterns
[3-5 concise code examples of correct usage]

## Anti-Patterns
[3-5 concise examples of what NOT to do, with corrections]
```

### Key Principles

- **Lazy loading**: Conventions file loads only when the technology is detected
- **Authoritative**: Instructions say "treat as absolute truth" — overrides model pretraining
- **Concise SKILL.md**: Keep body short; put detailed docs in references/
- **Detection keywords**: List specific imports, config files, and user terms in the description

### Example: FastAPI Conventions

```markdown
---
name: fastapi-guide
description: >
  Apply FastAPI best practices when writing or reviewing FastAPI code.
  Triggers on: "fastapi", "from fastapi import", "FastAPI()", uvicorn, Pydantic models.
---

# FastAPI Guide

## Detection
Activate on: `from fastapi`, `FastAPI()`, `uvicorn`, `@app.get/post/put/delete`.

## Conventions
Read `references/fastapi-conventions.md` and apply as authoritative.

## Key Patterns
- Use Pydantic models for all request/response schemas
- Use `Depends()` for dependency injection
- Use `HTTPException` for error responses with correct status codes
```

---

## 2. Generator

**Purpose**: Produce structured, consistent artifacts from a reusable template.

**Problem it solves**: Without a template, agents generate different document structures on every run. The Generator enforces consistency via a fill-in-the-blank process.

### Structure

```
generator-skill/
├── SKILL.md              # Process: load template → collect vars → populate
├── assets/
│   └── template.[ext]   # Output template (never loaded into context)
└── references/
    └── style-guide.md   # Formatting rules (loaded when generating)
```

### SKILL.md Template

```markdown
---
name: [artifact]-generator
description: >
  Generate consistent [artifact type] from a reusable template.
  Triggers when user asks to create/generate/write a [artifact type].
---

# [Artifact] Generator

## Template
Load `assets/template.[ext]` as the output skeleton.

## Style Guide
Read `references/style-guide.md` for formatting and tone rules.

## Required Variables
Collect from the user before generating — DO NOT assume or invent:
| Variable | Description | Example |
|----------|-------------|---------|
| [var1]   | [what]      | [ex]    |
| [var2]   | [what]      | [ex]    |

## Generation Process
1. Load the template from assets/
2. Read the style guide from references/
3. Ask user for any missing variables
4. Populate the template with collected values
5. Apply style guide rules to the output
6. Present the completed artifact
```

### Key Principles

- **Template in assets/**: Never loaded into context — only used during output
- **Style guide in references/**: Loaded on demand to guide formatting
- **Variable collection**: Explicitly list what the agent must ask for
- **Separation of structure from content**: Template = structure, variables = content

---

## 3. Reviewer

**Purpose**: Score or audit existing work against a modular checklist, grouped by severity.

**Problem it solves**: Embedding review criteria in system prompts is inflexible and hard to maintain. The Reviewer externalizes the rubric into a swappable checklist file.

### Structure

```
reviewer-skill/
├── SKILL.md                      # Scoring process + report format
└── references/
    └── review-checklist.md      # Modular rubric (swappable)
```

### SKILL.md Template

```markdown
---
name: [domain]-reviewer
description: >
  Review and score [domain] work against a structured checklist.
  Triggers when user asks to review, audit, evaluate, or score [domain] work.
---

# [Domain] Reviewer

## Checklist
Load `references/review-checklist.md` as the scoring rubric.

## Process
1. Load the checklist
2. Read the work to be reviewed
3. Evaluate each checklist item: PASS / WARN / FAIL
4. Group findings by severity: CRITICAL > HIGH > MEDIUM > LOW
5. Generate structured report

## Report Format
ALWAYS use this exact structure:

### Review: [title]

| Severity | Item | Status | Finding |
|----------|------|--------|---------|
| CRITICAL | ...  | PASS/FAIL | ...  |
| HIGH     | ...  | PASS/WARN | ...  |

**Verdict**: [PASS / NEEDS FIXES / REJECT]

**Top 3 Actions**:
1. [most impactful fix]
2. [second]
3. [third]
```

### Key Principles

- **Modular rubric**: Checklist lives in references/, easy to swap for different audits
- **Severity hierarchy**: CRITICAL → HIGH → MEDIUM → LOW, always in this order
- **Structured output**: Report format is strict — enables downstream parsing
- **Separation of concerns**: What to check (checklist) vs. how to check (SKILL.md)

### Checklist Format

```markdown
# Review Checklist: [Domain]

## CRITICAL
- [ ] [Item]: [description of what to check]
- [ ] [Item]: [description]

## HIGH
- [ ] [Item]: [description]

## MEDIUM
- [ ] [Item]: [description]

## LOW
- [ ] [Item]: [description]
```

---

## 4. Inversion

**Purpose**: Flip the dynamic — the agent interviews the user before acting.

**Problem it solves**: Users often provide incomplete context. Instead of guessing or producing generic output, the agent systematically gathers requirements first.

### SKILL.md Template

```markdown
---
name: [task]-designer
description: >
  Design [task] by interviewing the user to gather complete requirements
  before generating output. Triggers on: "[task]", "help me plan [task]".
---

# [Task] Designer

## GATING: DO NOT generate any output until ALL questions below are answered.

## Interview
Ask these questions sequentially. One question per message. Wait for answer.

1. **[Topic]**: "[question]"
   → Purpose: [why this matters for the output]

2. **[Topic]**: "[question]"
   → Purpose: [why]

3. **[Topic]**: "[question]"
   → Purpose: [why]

## Completion Check
After all questions answered, present a summary table:

| Item | Answer |
|------|--------|
| ...  | ...    |

Ask: "Confirm or correct any item."

## Synthesis
ONLY after user confirms the summary, proceed to [action].
```

### Key Principles

- **Non-negotiable gating**: Use CAPS and explicit "DO NOT" instructions
- **Sequential questioning**: One question per message, wait for answer
- **Purpose annotation**: Each question explains why it matters — helps the agent adapt
- **Confirmation checkpoint**: Summary table before action — user must approve
- **Progressive refinement**: Later questions can adapt based on earlier answers

### Gating Language Examples

Strong (use these):
```
GATING: DO NOT start building until all questions are answered.
DO NOT generate code until Phase 1 is complete.
STOP HERE. Wait for user confirmation before proceeding.
```

Weak (avoid these):
```
It would be good to ask questions first.
Consider gathering context before starting.
You might want to check with the user.
```

---

## 5. Pipeline

**Purpose**: Enforce a strict multi-step workflow with mandatory checkpoints.

**Problem it solves**: Agents skip steps in complex tasks, producing incomplete or incorrect results. The Pipeline defines the workflow as the instructions themselves, with control points that prevent skipping.

### SKILL.md Template

```markdown
---
name: [process]-pipeline
description: >
  Execute the [process] workflow in [N] strict phases with checkpoints.
  Triggers when user asks to [action] or mentions [process keywords].
---

# [Process] Pipeline

## Overview
This process has [N] phases. Complete each phase and its checkpoint before proceeding.

## Phase 1: [Name]
[Clear, actionable instructions]

**CHECKPOINT: [specific verifiable condition] → proceed to Phase 2.**

## Phase 2: [Name]
[Instructions]

**CHECKPOINT: [condition] → proceed to Phase 3.**

## Phase [N]: [Name]
[Instructions]

**FINAL CHECKPOINT: [completion criteria].**
```

### Key Principles

- **Numbered phases**: Clear ordering, no ambiguity about sequence
- **Mandatory checkpoints**: Each phase ends with a verifiable condition
- **Composable**: Embed other patterns as phases (Inversion → Phase 1, Reviewer → Final Phase)
- **No skipping**: Gating language at each checkpoint
- **Overview first**: List all phases upfront so the agent sees the full scope

---

## 6. Composition Rules

Patterns are not mutually exclusive. Combine them for sophisticated skills:

### Common Compositions

| Shell Pattern | Phase 1 | Middle Phases | Final Phase |
|--------------|---------|---------------|-------------|
| Pipeline + Inversion + Reviewer | Inversion (gather context) | Domain-specific steps | Reviewer (self-check) |
| Pipeline + Generator | Inversion or direct input | Transform / process | Generator (output) |
| Generator + Inversion | Inversion (collect variables) | Generate from template | — |
| Reviewer + Tool Wrapper | Tool Wrapper (load conventions) | Review against checklist | — |

### Nesting Depth

- **Maximum 2 levels**: Pipeline → [Phase with embedded pattern]
- **Avoid**: Pipeline → Phase with Pipeline → Phase with Pipeline (too complex)
- Each embedded pattern should be self-contained within its phase

---

## 7. Anti-Patterns

### Across All Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| Monolithic SKILL.md | Wastes context tokens on every invocation | Split into references/ |
| Soft gating ("should", "consider") | Agent will skip steps | Use hard gating ("DO NOT", "MUST") |
| Duplicated content | SKILL.md repeats reference files | Keep information in one place |
| Missing description triggers | Skill never activates | Add specific keywords and scenarios |
| Over-documentation | README, CHANGELOG, guides | Only SKILL.md + resources |

### Pattern-Specific

| Pattern | Anti-Pattern | Fix |
|---------|-------------|-----|
| Tool Wrapper | Loading all docs eagerly | Load references/ only on detection |
| Generator | Generating without template | Always use assets/ template |
| Reviewer | Embedding checklist in SKILL.md | Extract to references/ |
| Inversion | Asking all questions at once | One question per message |
| Pipeline | No checkpoints between phases | Add CHECKPOINT after every phase |
