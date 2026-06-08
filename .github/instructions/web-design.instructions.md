---
description: "Use when creating or editing HTML/CSS/JS files in the Web/ folder. Defines the visual design system for the QCon AI Boston 2026 insight report website — modern dark UI, glassmorphism cards, Inter/Pretendard typography."
applyTo: "Web/**"
---

# QCon AI Boston 2026 웹 디자인 시스템

## 테마 시스템 — 라이트/다크 전환

페이지는 `<html data-theme="dark|light">` 속성으로 테마를 전환한다.  
기본값은 `dark`. 토글 버튼 클릭 시 `localStorage`에 저장되어 유지된다.

```js
// 테마 전환 패턴
html.setAttribute('data-theme', 'light' | 'dark');
localStorage.setItem('theme', value);
```

토글 버튼은 `position: fixed; top: 20px; right: 24px`에 배치된다.  
아이콘: 다크 모드 `🌙`, 라이트 모드 `☀️`

## 색상 팔레트 (CSS Variables)

다크/라이트 두 세트를 각각 정의하며, 컴포넌트는 항상 `var(--변수명)`만 참조한다.

```css
/* 다크 테마 (기본) */
:root {
  --bg:           #080a0f;
  --surface:      #0f1117;
  --surface2:     #161b27;
  --glass:        rgba(255,255,255,0.04);
  --border:       rgba(255,255,255,0.06);
  --border-hover: rgba(255,255,255,0.14);
  --text:         #f0f2f7;
  --text-muted:   #636880;
  --blue:         #4e87f5;
  --violet:       #8b5cf6;
  --teal:         #22d3c8;
  --green:        #34d399;
  --amber:        #f59e0b;
  --red:          #f87171;
}

/* 라이트 테마 */
[data-theme="light"] {
  --bg:           #f4f6fb;
  --surface:      #ffffff;
  --surface2:     #eef0f6;
  --glass:        rgba(255,255,255,0.72);
  --border:       rgba(0,0,0,0.07);
  --border-hover: rgba(0,0,0,0.18);
  --text:         #111318;
  --text-muted:   #6b7280;
  --blue:         #2563eb;
  --violet:       #7c3aed;
  --teal:         #0d9488;
  --green:        #059669;
  --amber:        #d97706;
  --red:          #dc2626;
}
```

## 타이포그래피

- **폰트**: `'Pretendard', 'Apple SD Gothic Neo', 'Noto Sans KR', system-ui, sans-serif`
- 제목: `font-weight: 700–800`, `letter-spacing: -0.025em`, `line-height: 1.15`
- 본문: `font-size: 0.9375rem (15px)`, `line-height: 1.75`
- 섹션 레이블: `font-size: 11px`, `font-weight: 700`, `letter-spacing: 0.12em`, `text-transform: uppercase`, `color: var(--text-muted)`
- 코드/모노: `'JetBrains Mono', 'Fira Code', monospace`

## 카드 컴포넌트

```css
.card {
  background: var(--glass);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 24px;
  backdrop-filter: blur(12px);
  transition: border-color 0.2s, transform 0.2s;
}
.card:hover {
  border-color: var(--border-hover);
  transform: translateY(-2px);
}
```

- 카드에 좌측 colored border accent 사용 시 `border-left: 3px solid var(--blue)` 패턴 사용
- 카드 내 아이콘: 48px 박스, `background: rgba(색상, 0.12)`, `border-radius: 12px`

## 레이아웃 원칙

- 좌측 고정 사이드바: `width: 220px`, `position: sticky; top: 0`
- 메인 콘텐츠: `max-width: 820px`, `margin: 0 auto`, `padding: 60px 40px`
- 섹션 간격: `margin-bottom: 80px`
- Hero 패딩: `100px 40px 80px`

## 디자인 규칙

1. **배경 노이즈 금지** — 텍스처, 패턴 없이 solid/gradient만 사용
2. **그림자 최소화** — `box-shadow` 대신 `border` + `backdrop-filter`로 깊이 표현
3. **반경 일관성** — 버튼·배지: `100px`, 카드: `14px`, 큰 패널: `18px`
4. **글로우 효과** — 핵심 강조 요소에만 `filter: drop-shadow(0 0 12px var(--glow-blue))` 제한적 사용
5. **호버 애니메이션** — `transition: 0.2s ease`, `transform: translateY(-2px)` 이상 과하지 않게
6. **색상 액센트** — 한 섹션에 최대 2가지 브랜드 색상만 사용

## 배지 패턴

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: rgba(78,135,245,0.1);
  border: 1px solid rgba(78,135,245,0.25);
  color: var(--blue);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  padding: 5px 12px;
  border-radius: 100px;
}
```

## 테이블

- `border-collapse: collapse`, 헤더 `background: var(--surface2)`
- 행 구분: `border-bottom: 1px solid var(--border)` (외곽선 없음)
- 첫 번째 열 강조: `font-weight: 600`
- 줄무늬 없음 (zebra striping 금지)

## 반응형

- 사이드바: `< 900px`에서 숨김 처리 (`display: none`)
- 카드 그리드: `grid-template-columns: repeat(auto-fill, minmax(260px, 1fr))`
- Hero h1: `clamp(1.8rem, 4vw, 3rem)`
