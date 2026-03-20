# Skill Quality Checklist

Use this checklist to review any skill before shipping.

## CRITICAL — Must all PASS

- [ ] **Frontmatter fields**: Only `name` and `description` in YAML frontmatter, no extra fields
- [ ] **Description completeness**: Description includes BOTH what the skill does AND when to trigger it (specific keywords, user phrases, file types)
- [ ] **Gating enforcement**: Inversion and Pipeline patterns use explicit non-negotiable gating ("DO NOT", "MUST", "STOP")
- [ ] **No secrets**: No hardcoded API keys, tokens, passwords, or credentials anywhere
- [ ] **Deterministic safety**: Operations that must be identical every run use scripts, not free-form LLM instructions
- [ ] **Single source of truth**: No information duplicated between SKILL.md body and reference files

## HIGH — Should all PASS

- [ ] **Body length**: SKILL.md body is under 500 lines (split excess into references/)
- [ ] **References exist**: Domain knowledge, checklists, and schemas live in references/, not inlined
- [ ] **Assets separated**: Templates and output files in assets/, never loaded into context window
- [ ] **Constitution present**: Hard constraints use explicit language ("NEVER", "ALWAYS", "DO NOT")
- [ ] **Primary pattern clear**: One of the 5 patterns is clearly implemented as the primary structure
- [ ] **Progressive disclosure**: Three-level loading — metadata (always) → body (on trigger) → references (on demand)
- [ ] **Detection keywords**: Description field lists specific imports, file types, or user phrases that trigger the skill

## MEDIUM — Aim to PASS

- [ ] **Imperative voice**: Instructions use "Load the template" not "You should load the template"
- [ ] **Examples over explanations**: Concise code/output examples preferred over verbose prose
- [ ] **Secondary patterns**: If composed, secondary patterns are correctly embedded (e.g., Inversion as Phase 1)
- [ ] **Error handling**: Fallback paths defined for when tools are unavailable or operations fail
- [ ] **Checkpoint conditions**: Pipeline checkpoints have specific, verifiable conditions (not vague)
- [ ] **Reference TOC**: Reference files > 100 lines include a table of contents
- [ ] **Grep patterns**: Reference files > 10k words have grep search patterns noted in SKILL.md

## LOW — Nice to have

- [ ] **No auxiliary files**: No README.md, CHANGELOG.md, INSTALLATION_GUIDE.md, etc.
- [ ] **Kebab-case naming**: All files and directories use kebab-case
- [ ] **Flat references**: All reference files link one level deep from SKILL.md (no nested references)
- [ ] **Composability**: Skill works standalone AND could embed inside a Pipeline phase
- [ ] **Token budget noted**: Estimated token cost documented for context-aware orchestration
- [ ] **Audience-appropriate**: Instruction complexity matches the intended user's skill level

## Scoring

| Result | Condition |
|--------|-----------|
| **SHIP** | All CRITICAL pass, all HIGH pass, no more than 2 MEDIUM warnings |
| **FIX CRITICAL** | Any CRITICAL fails — must fix before shipping |
| **NEEDS WORK** | 3+ HIGH warnings or 4+ MEDIUM warnings |

## Review Report Template

```
## Skill Review: [skill-name]

Pattern:    [Primary] + [Secondary patterns]
Lines:      [N] (target: < 500)
Files:      [list of all files in skill]

### Results

| Severity | Item | Status | Finding |
|----------|------|--------|---------|
| CRITICAL | [item name] | PASS/FAIL | [detail] |
| HIGH     | [item name] | PASS/WARN | [detail] |
| MEDIUM   | [item name] | PASS/WARN | [detail] |
| LOW      | [item name] | PASS/WARN | [detail] |

### Verdict
[SHIP / FIX CRITICAL ISSUES / NEEDS WORK]

### Top Recommendations
1. [most impactful fix]
2. [second most impactful]
3. [third]
```
