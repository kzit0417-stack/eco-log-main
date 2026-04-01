# SKILL: debugging

> Use this skill to diagnose and fix bugs or layout issues on eco-log.kr.

## Trigger
User says: "깨져요", "안 보여요", "버그", "모바일에서 이상해" etc.

## Pre-flight Checklist
- [ ] Read `.agent/rules/learnings.md` → check debugging entries for repeated patterns
- [ ] Identify affected file(s)
- [ ] Note whether issue is layout, logic, or styling

## Steps
1. Load learnings — check if this bug pattern has appeared before
2. Diagnose: propose 2 hypotheses (most likely first)
3. Apply fix to most likely hypothesis
4. Output fixed code + explanation
5. Write recurrence-prevention note → learnings.md format
6. Suggest next task

## Validation Before Output
- [ ] Fix does not break other sections
- [ ] Responsive (768px / 1200px) still intact
- [ ] Design system (colors, fonts, spacing) not violated

## Output Format
```
## Diagnosis

**Symptom:** [description]

**Hypothesis A** (more likely)
- Cause: [explanation]
- Check: [how to verify]

**Hypothesis B**
- Cause: [explanation]

## Fix
[code block]

## Prevention Note (→ add to learnings.md)
- Skill: debugging
- Date: YYYY-MM-DD
- Pattern: [description]

## Next Task Suggestion
- [suggestion]
```

## Accumulated Rules
- (initial state)
