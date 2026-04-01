# SKILL: section_update

> Use this skill to modify or improve existing sections of eco-log.kr.

## Trigger
User says: "Hero 바꿔줘", "카드 레이아웃 수정", "섹션 업데이트" etc.

## Pre-flight Checklist
Before writing any code:
- [ ] Read `brand_context/brand_guide.md`
- [ ] Read `.agent/rules/learnings.md` → check section_update entries
- [ ] Identify which section is affected
- [ ] Confirm design system compliance (colors, fonts, spacing)

## Steps
1. Load brand context and learnings
2. Identify target section
3. Apply changes — stay within design system
4. Output modified code block + change summary
5. Suggest next task

## Validation Before Output
- [ ] Colors match `brand_guide.md` palette
- [ ] Card hover effect included
- [ ] Responsive (768px, 1200px) considered
- [ ] No `<!-- TODO -->` placeholders filled without user instruction
- [ ] Fonts (Pretendard / DM Sans) preserved

## Output Format
```
## Change Summary
- Section: [name]
- What changed: [description]
- Files affected: index.html / style.css

## Updated Code
[code block]

## Next Task Suggestion
- [suggestion 1]
- [suggestion 2]
```

## Accumulated Rules
> Added automatically through wrapup sessions.
- (initial state)
