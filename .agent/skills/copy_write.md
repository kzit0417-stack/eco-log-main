# SKILL: copy_write

> Use this skill to write headlines, taglines, card descriptions, or any text for eco-log.kr.

## Trigger
User says: "슬로건 써줘", "About 텍스트", "카드 설명 작성" etc.

## Pre-flight Checklist
- [ ] Read `brand_context/brand_guide.md` → tone & voice section
- [ ] Read `.agent/rules/learnings.md` → check copy_write entries
- [ ] Confirm target location and character limit

## Length Limits by Location
| Location | Limit |
|----------|-------|
| Hero tagline | 15–25 chars |
| Hero subtitle | 30–50 chars |
| Section heading | 5–10 chars |
| Card description | 30–60 chars |
| About body | 100–200 chars |
| Footer note | under 20 chars |

## Steps
1. Load brand voice from `brand_guide.md`
2. Load feedback from `learnings.md`
3. Identify location + length requirement
4. Generate 3 copy variants (different tone angles)
5. Add one-line rationale per variant
6. Flag recommended option

## Output Format
```
## Copy Variants

**A — 따뜻하고 서정적**
> "copy text"
→ Why: [rationale]

**B — 간결하고 담담**
> "copy text"
→ Why: [rationale]

**C — 약간 위트 있게**
> "copy text"
→ Why: [rationale]

## Recommended
[A/B/C] — [one-line reason]

## Next Task Suggestion
- [suggestion]
```

## Accumulated Rules
- (initial state)
