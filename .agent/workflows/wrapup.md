# WORKFLOW: wrapup

> Triggered when user says "랩업해줘" or "wrap up".

## Steps

### Step 1 — Read learnings
Load `.agent/rules/learnings.md` completely.

### Step 2 — Identify patterns
Find feedback entries with `Repeat count: 2+` or recurring themes across sessions.

### Step 3 — Update skill files
For each pattern found:
- Open the relevant `.agent/skills/[skill].md`
- Add the rule to the `## Accumulated Rules` section
- Mark it with the date

### Step 4 — Output
Produce two files:
1. Updated `[skill].md` — full file with new rule appended
2. `wrapup_summary_[YYYY-MM-DD].md` — what changed and why

## Wrapup Summary Format
```md
# Wrapup Summary — YYYY-MM-DD

## Patterns Found
| Skill | Feedback | Count | Action |
|-------|----------|-------|--------|
| copy_write | "너무 길어" | 3 | Added 200-char hard limit rule |

## Updated Skill Files
- .agent/skills/copy_write.md → added length rule

## No Action Needed
- [skills with no repeat patterns]
```
