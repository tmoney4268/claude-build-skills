---
name: compounding-learnings
description: Use when completing significant work - after merging branches, finishing features, fixing bugs, or completing code review cycles. Captures learnings to prevent repeating mistakes and compound knowledge over time.
---

# Compounding Learnings

## Overview

After completing work, capture what you learned so future sessions benefit.

**Core principle:** Each unit of work should leave behind knowledge that makes the next unit easier.

**Announce at start:** "I'm using the compounding-learnings skill to document what we learned."

## When to Use

**Trigger after:**
- Merging a feature branch
- Completing a significant bug fix
- Finishing a code review cycle
- Solving a non-obvious problem
- Discovering unexpected behavior

**Skip when:**
- Trivial changes (typos, formatting)
- Routine operations with no surprises
- Nothing unexpected occurred

## The Process

### Step 1: Reflect

Ask yourself:
- What surprised us?
- What would have saved time if we'd known earlier?
- What gotcha would bite us again?
- What assumption was wrong?

### Step 2: Document

Add entry to project's CLAUDE.md under `## Key Learnings`:

```markdown
## Key Learnings

### YYYY-MM-DD: [Brief title]
[What we discovered and why it matters for future work]
```

**Good entries:**
- Specific and actionable
- Include the "why" not just the "what"
- Reference files/systems affected
- Prevent the same mistake twice

### Step 3: Commit

```bash
git add CLAUDE.md
git commit -m "docs: add learning from [feature/fix]"
```

## Examples

**Good:**
```markdown
### 2026-01-09: Database env vars must update atomically
Updating Vercel DATABASE_URL without Railway causes connection failures during the gap.
Always update both in the same deployment window.
```

**Good:**
```markdown
### 2026-01-10: Schema drift detection
The `transcripts` table was defined in schema.ts but never created in production.
Always verify database state matches schema before assuming tables exist.
```

**Bad:**
```markdown
### 2026-01-10: Fixed bug
Fixed the authentication bug.
```
(Not actionable - what was learned?)

## Integration

**Called by:**
- **finishing-a-development-branch** (after merge/PR)
- **requesting-code-review** (after significant review cycles)

**Pairs with:**
- **verification-before-completion** - Verify, then document learnings

## Quick Reference

| Question | Write a Learning |
|----------|-----------------|
| Spent >30 min debugging something? | Yes |
| Found behavior that surprised you? | Yes |
| Discovered undocumented gotcha? | Yes |
| Hit same issue twice in project? | Yes, prevent third time |
| Routine task completed normally? | No |

## Red Flags

**Never:**
- Skip because "it's obvious" (obvious to you now, not future sessions)
- Write vague entries ("fixed bug", "updated config")
- Document implementation details instead of insights

**Always:**
- Be specific about what caused confusion
- Include file paths or system names
- Explain why this matters for future work

## The Bottom Line

Two minutes documenting a learning saves hours of future debugging.

Future you (and future Claude sessions) will thank you.
