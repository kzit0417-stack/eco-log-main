# brand_guide.md — eco-log.kr Site Context

> Load this file before every design, copy, or layout task.

---

## Site Identity

| Item | Value |
|------|-------|
| Domain | `eco-log.kr` |
| Type | Personal lifestyle hub — blogs + mini apps |
| Tagline (draft) | `"기록하고, 만들고, 살아가는 공간"` |
| Brand meaning | eco = ecological/sustainable life / log = record |
| Owner | Individual (name to be filled in by user) |

---

## Brand Voice

**Keywords:** warm · personal · quiet · sincere · handcrafted

**Writing Rules:**
- Friendly 1st-person tone, never corporate
- Max 200 characters per section copy
- Lowercase English style: `eco-log`, `writing`, `projects`
- No excessive exclamation marks or emoji

**Voice Examples:**
```
❌ "최고의 콘텐츠를 경험하세요!"
✅ "천천히, 기록하며 살아가는 공간입니다."

❌ "다양한 프로젝트를 소개합니다."
✅ "틈틈이 만들어온 것들을 모아뒀어요."
```

---

## Design System

### Color Palette
```css
--color-bg:        #FAF8F4;
--color-bg-card:   #FFFFFF;
--color-primary:   #6B8F5E;
--color-secondary: #C4A882;
--color-text:      #2D2D2D;
--color-text-sub:  #8A8A8A;
--color-border:    #E8E3DB;
```

### Typography
- Heading: `Pretendard` or `Noto Sans KR`
- English sub: `DM Sans` or `Plus Jakarta Sans`
- Body: 16px / line-height 1.7
- Scale: h1=48px, h2=32px, h3=22px

### Card Style
```css
border-radius: 16px;
box-shadow: 0 2px 20px rgba(0,0,0,0.06);
transition: transform 0.3s ease, box-shadow 0.3s ease;
/* hover */
transform: translateY(-4px);
box-shadow: 0 8px 30px rgba(0,0,0,0.10);
```

### Spacing
- Section padding: `100px 0`
- Card padding: `28px`
- Max container width: `1100px`

---

## Page Structure

```
① Hero          — logo + tagline + 2 CTA buttons
② Blog Cards    — 3-column grid, external links ★ REQUIRED
③ App/Projects  — card grid with status badges ★ REQUIRED
④ About         — 1 paragraph intro
⑤ Footer        — copyright + SNS links
```

---

## Content Registry

### Blogs
| # | Topic | URL | Status |
|---|-------|-----|--------|
| 1 | Dev | `<!-- TODO -->` | not entered |
| 2 | Daily life | `<!-- TODO -->` | not entered |
| 3 | Hobby | `<!-- TODO -->` | not entered |

### Apps / Projects
| # | Name | URL | Status |
|---|------|-----|--------|
| 1 | 불면증 테스터 | https://cerulean-horse-257fcf.netlify.app/ | ✅ Live |
| 2 | TBD | `<!-- TODO -->` | 🔧 Planned |
| 3 | TBD | `<!-- TODO -->` | 🔧 Planned |

---

## Update Log

| Date | Change |
|------|--------|
| 2025-04-01 | Initial brand guide created |
