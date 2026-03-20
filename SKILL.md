---
name: skill-architect
description: >
  Meta-skill for designing high-quality, composable agent skills following Google's
  five design patterns (Tool Wrapper, Generator, Reviewer, Inversion, Pipeline).
  Use when the user wants to create a new skill, redesign an existing skill,
  evaluate a skill's architecture, or learn which design pattern fits their use case.
  Triggers on: "design a skill", "create a skill", "which pattern should I use",
  "review my skill", "skill architecture", "SKILL.md", or any request to build
  reusable agent capabilities.
---

# Skill Architect

Design high-quality, composable, token-efficient agent skills using five proven design patterns.

This skill itself demonstrates three patterns simultaneously:
- **Inversion** — interview the user before generating anything
- **Pipeline** — enforce a strict 5-phase workflow with checkpoints
- **Reviewer** — validate the final skill against a quality rubric

## Prerequisites

Confirm the user's goal falls into one of these modes:

| Mode | Trigger | Entry Point |
|------|---------|-------------|
| **Design** | "create/design/build a skill" | Phase 1 |
| **Redesign** | "improve/refactor this skill" | Read existing skill → Phase 2 |
| **Evaluate** | "review/evaluate this skill" | Read existing skill → Phase 5 only |
| **Learn** | "which pattern should I use" | Show Pattern Selection Guide, then stop |

## The Five Design Patterns

Before starting, internalize these patterns. See `references/patterns.md` for full details.

| Pattern | One-liner | When to use |
|---------|-----------|-------------|
| **Tool Wrapper** | On-demand context for a library/API | Skill teaches conventions for a specific technology |
| **Generator** | Structured output from a reusable template | Skill produces consistent documents/artifacts |
| **Reviewer** | Score against a checklist by severity | Skill evaluates or audits existing work |
| **Inversion** | Agent interviews user before acting | Skill needs rich context before execution |
| **Pipeline** | Strict multi-step workflow with checkpoints | Skill orchestrates a complex, ordered process |

Patterns are **composable**: a Pipeline can embed an Inversion at the start and a Reviewer at the end. A Generator can use Inversion to collect template variables. Choose the **primary** pattern, then layer in secondary patterns as needed.

---

## Phase 1: Discovery (Inversion Pattern)

**GATING: DO NOT proceed to Phase 2 until all 6 questions are answered.**

Interview the user sequentially — one question per message. Adapt phrasing to prior answers.

### Question 1: Purpose
"What specific task should this skill help an agent perform? Give 2–3 concrete examples of user prompts that should trigger it."

### Question 2: Inputs & Outputs
"What does the skill receive as input (user prompt, files, URLs, API data)? What does it produce (code, document, report, actions)?"

### Question 3: Consistency Requirements
"Which parts of the output must be identical every run (deterministic), and which parts benefit from agent reasoning (creative)?"

→ This determines the **deterministic vs. reasoning split** (Block Principle #1 & #2).

### Question 4: Failure Modes
"What's the worst thing the agent could do wrong? What must it NEVER do?"

→ This feeds the **constitution** — hard constraints in the skill (Block Principle #3).

### Question 5: Ecosystem
"What tools, APIs, file formats, or frameworks does the skill interact with? Any existing scripts or templates to reuse?"

### Question 6: Audience
"Who will use this skill — the creator only, a team, or the public? What skill level should the instructions assume?"

After all 6 answers, produce a **Discovery Summary Table**:

```
| Item | Answer |
|------|--------|
| Purpose | ... |
| Inputs | ... |
| Outputs | ... |
| Deterministic zones | ... |
| Reasoning zones | ... |
| Hard constraints | ... |
| Tools/APIs | ... |
| Audience | ... |
```

Ask: "Confirm this summary, or correct any item."

**CHECKPOINT: User confirms → proceed to Phase 2.**

---

## Phase 2: Pattern Selection & Architecture

Based on Discovery answers, select the primary pattern and any secondary patterns.

### Selection Decision Tree

```
Is the skill primarily about teaching an agent how to use a specific library/API?
  → YES: Primary = Tool Wrapper
  → NO: ↓

Does the skill produce a structured, templated artifact?
  → YES: Primary = Generator
  → NO: ↓

Does the skill evaluate/audit/score existing work?
  → YES: Primary = Reviewer
  → NO: ↓

Does the skill need to gather extensive context before acting?
  → YES: Primary = Inversion
  → NO: ↓

Does the skill orchestrate multiple ordered steps with checkpoints?
  → YES: Primary = Pipeline
```

### Composition Rules

Apply secondary patterns based on Discovery answers:

| Condition | Add secondary pattern |
|-----------|----------------------|
| Needs context before starting | + Inversion at the beginning |
| Must validate its own output | + Reviewer at the end |
| Produces structured artifacts | + Generator for output phase |
| Interacts with specific tech | + Tool Wrapper for that tech |
| Has 3+ ordered steps | + Pipeline as orchestration shell |

### Architecture Output

Present the architecture to the user:

```
Pattern Architecture:
  Primary:   [Pattern] — reason
  Secondary: [Pattern] — where it applies
  Secondary: [Pattern] — where it applies

Directory Structure:
  skill-name/
  ├── SKILL.md
  ├── references/    ← [what goes here]
  ├── assets/        ← [what goes here]
  └── scripts/       ← [what goes here]

Token Budget Estimate:
  SKILL.md body:     ~[N] lines
  References:        ~[N] files, loaded on demand
  Assets:            ~[N] files, never loaded into context
```

**CHECKPOINT: User approves architecture → proceed to Phase 3.**

---

## Phase 3: Skill Construction

Build the skill following the approved architecture. Apply pattern-specific templates from `references/patterns.md`.

### 3.1 Build Bundled Resources First

**Scripts** — for deterministic operations:
- Write executable code for tasks that must be identical every run
- Test each script to confirm it works
- Delete placeholder scripts not needed

**References** — for on-demand context:
- Create reference files for domain knowledge, checklists, schemas, API docs
- Keep each file focused on one topic
- Add table of contents for files > 100 lines
- Include grep-friendly patterns in SKILL.md for files > 10k words

**Assets** — for output templates:
- Store templates, images, fonts, boilerplate
- These are never loaded into context — only used in output

### 3.2 Write SKILL.md

Follow this structure based on the primary pattern:

#### Tool Wrapper Structure
```markdown
# [Skill Name]

## When Active
Detect [technology] in user prompt or project files → load references.

## Conventions
Read `references/conventions.md` and apply as absolute truth.

## Patterns
[Key patterns with concise examples]

## Anti-patterns
[What to avoid — be specific]
```

#### Generator Structure
```markdown
# [Skill Name]

## Template
Load `assets/template.[ext]` as the output skeleton.

## Style Guide
Read `references/style-guide.md` for formatting rules.

## Variables
Collect these from the user before generating:
- [var1]: [description]
- [var2]: [description]

## Generation Process
1. Load template
2. Read style guide
3. Collect missing variables from user
4. Populate template
5. Validate output against style guide
```

#### Reviewer Structure
```markdown
# [Skill Name]

## Checklist
Load `references/review-checklist.md` as the scoring rubric.

## Scoring Process
1. Load the checklist
2. Evaluate each item: PASS / WARN / FAIL
3. Group findings by severity: CRITICAL > HIGH > MEDIUM > LOW
4. Output structured report

## Report Format
[Strict template for review output]
```

#### Inversion Structure
```markdown
# [Skill Name]

## GATING: DO NOT [action] until all questions are answered.

## Interview
Ask these questions sequentially, one per message:
1. [Question] — why it matters
2. [Question] — why it matters
...

## Synthesis
After all answers collected, [action].
```

#### Pipeline Structure
```markdown
# [Skill Name]

## Process Overview
This skill follows [N] phases:
1. [Phase] — [purpose]
2. [Phase] — [purpose]
...

## Phase 1: [Name]
[Steps with clear instructions]
**CHECKPOINT: [condition] → proceed to Phase 2.**

## Phase 2: [Name]
[Steps]
**CHECKPOINT: [condition] → proceed to Phase 3.**
...
```

### 3.3 Writing Rules

- **Imperative voice**: "Load the template" not "You should load the template"
- **Token efficiency**: challenge every paragraph — does Claude really need this?
- **SKILL.md body < 500 lines**: split excess into `references/`
- **No README.md, CHANGELOG.md, or auxiliary docs**
- **Gating instructions must be explicit and non-negotiable**: use CAPS for emphasis
- **Deterministic operations → scripts; reasoning tasks → instructions**
- **One level of reference depth**: all reference files link directly from SKILL.md

**CHECKPOINT: Skill files written → proceed to Phase 4.**

---

## Phase 4: Token Efficiency Audit

Before finalizing, run this audit on the generated SKILL.md:

| Check | Action |
|-------|--------|
| SKILL.md > 500 lines? | Split into references |
| Paragraph explains what Claude already knows? | Delete it |
| Example could replace a paragraph? | Use the example, delete the paragraph |
| Reference file > 10k words? | Add grep patterns to SKILL.md |
| Information duplicated between SKILL.md and references? | Keep in one place only |
| Description field missing trigger keywords? | Add them |
| Assets loaded into context unnecessarily? | Move to assets/, reference by path only |

Report the audit results to the user with any changes made.

**CHECKPOINT: Audit passes → proceed to Phase 5.**

---

## Phase 5: Quality Review (Reviewer Pattern)

Score the final skill against this rubric. Load `references/quality-checklist.md` for the full checklist.

### Scoring

Evaluate each criterion as **PASS** / **WARN** / **FAIL**:

**CRITICAL (must all PASS)**
- [ ] Frontmatter has `name` and `description` (no extra fields)
- [ ] Description includes what the skill does AND when to trigger it
- [ ] Gating instructions are explicit where needed (Inversion/Pipeline)
- [ ] No hardcoded secrets, credentials, or sensitive data
- [ ] Deterministic operations use scripts, not free-form instructions

**HIGH**
- [ ] SKILL.md body < 500 lines
- [ ] References exist for domain knowledge, not inlined in SKILL.md
- [ ] Assets separated from references (never loaded into context)
- [ ] Constitution constraints are explicit ("NEVER", "ALWAYS", "DO NOT")
- [ ] Primary design pattern is clearly implemented

**MEDIUM**
- [ ] Uses imperative voice throughout
- [ ] Examples preferred over verbose explanations
- [ ] Progressive disclosure: metadata → body → references → assets
- [ ] Secondary patterns composed correctly
- [ ] Error handling / fallback paths defined

**LOW**
- [ ] No auxiliary files (README, CHANGELOG, etc.)
- [ ] File naming follows kebab-case
- [ ] References have table of contents if > 100 lines
- [ ] Composability: skill could embed in a Pipeline or be used standalone

### Review Output Format

```
## Skill Review: [skill-name]

Pattern: [Primary] + [Secondary patterns]
Lines:  [N] (target: < 500)

### Results

| Severity | Status | Finding |
|----------|--------|---------|
| CRITICAL | PASS/FAIL | [detail] |
| HIGH     | PASS/WARN | [detail] |
| ...      | ...    | ...     |

### Verdict
[SHIP / FIX CRITICAL ISSUES / NEEDS WORK]

### Recommendations
1. [specific actionable fix]
2. [specific actionable fix]
```

**GATING: If any CRITICAL item is FAIL → fix before shipping.**

---

## Pattern Selection Quick Reference

For "Learn" mode — when the user just wants guidance:

```
"I want to teach my agent a library"        → Tool Wrapper
"I want consistent reports/docs"            → Generator
"I want to audit/review/score things"       → Reviewer
"I want the agent to ask me questions first" → Inversion
"I want a strict multi-step process"        → Pipeline
"I want all of the above"                   → Pipeline (shell) + others (phases)
```

### Composition Examples

| Use Case | Pattern Composition |
|----------|-------------------|
| Code review skill | Reviewer (primary) + Inversion (gather repo context) |
| API doc generator | Generator (primary) + Tool Wrapper (API conventions) |
| Migration wizard | Pipeline (primary) + Inversion (phase 1) + Reviewer (final phase) |
| Design-to-code | Pipeline (primary) + Inversion (collect prefs) + Generator (output) |
| Security audit | Reviewer (primary) + Pipeline (ordered checks) |
