# SKILL: card_add

> Use this skill to add a new blog card or app/project card to eco-log.kr.

## Trigger
User says: "카드 추가", "새 블로그 등록", "앱 추가" etc.

## Required Input
- Card type: `blog` or `app`
- Name, one-line description, URL (or `<!-- TODO -->`), status
- Blog only: topic tag (e.g. `#개발`, `#일상`, `#취미`)
- App only: status badge — `live` / `wip` / `planned`

## Pre-flight Checklist
- [ ] Read `brand_context/brand_guide.md` → check current card registry
- [ ] Read `.agent/rules/learnings.md` → check card_add entries
- [ ] Never invent names, descriptions, or URLs

## Blog Card Template
```html
<article class="blog-card">
  <div class="card-tag">#태그</div>
  <h3 class="card-title">블로그 이름</h3>
  <p class="card-desc">한 줄 설명</p>
  <a href="<!-- TODO -->" target="_blank" class="card-link">읽으러 가기 →</a>
</article>
```

## App Card Template
```html
<article class="app-card">
  <div class="card-header">
    <h3 class="card-title">앱 이름</h3>
    <span class="badge badge--[live|wip|planned]">배포 완료</span>
  </div>
  <p class="card-desc">한 줄 설명</p>
  <a href="URL" target="_blank" rel="noopener" class="card-link">바로가기 →</a>
</article>
```

## Badge Classes
```
live    → green  (배포 완료)
wip     → orange (개발 중)
planned → gray   (기획 중)
```

## Output Format
```
## Added Card
- Type: blog / app
- Name: [name]
- Status: [status]

## HTML Snippet
[code block]

## brand_guide.md Registry Update
[updated table row]

## Next Task Suggestion
- [suggestion]
```

## Accumulated Rules
- (initial state)
