# Hanoi Super League — Web UI Design Reference

Static HTML prototype for the **Hanoi Super League** tournament management website. This file is the single source of truth for the visual design system before migration to React TypeScript.

---

## Table of Contents

1. [Design System](#1-design-system)
2. [Page Structure](#2-page-structure)
3. [Component Catalogue](#3-component-catalogue)
4. [CSS Architecture](#4-css-architecture)
5. [JavaScript Behaviour](#5-javascript-behaviour)
6. [Accessibility](#6-accessibility)
7. [Migrating to React TypeScript](#7-migrating-to-react-typescript)

---

## 1. Design System

### Fonts

Loaded from Google Fonts. Add the `<link>` tag to your `index.html` `<head>` (or use `next/font` / `@fontsource` in React).

| Role | Family | Weights |
|---|---|---|
| **Headings** (`h1`–`h5`) | Russo One | 400 (only weight available) |
| **Body / UI** | Chakra Petch | 300, 400, 500, 600, 700 |

```css
@import url('https://fonts.googleapis.com/css2?family=Chakra+Petch:wght@300;400;500;600;700&family=Russo+One&display=swap');
```

### Color Tokens

All colors are declared as CSS custom properties on `:root`. **Never use raw hex values directly in components** — always reference a token.

```css
/* Brand */
--navy:         #001F5B   /* Primary brand navy */
--navy-dark:    #001040   /* Deepest navy, hero overlays */
--navy-mid:     #002880   /* Mid-tone navy, gradients */
--red:          #D32F2F   /* Brand red (existing app color) */
--red-light:    #EF5350   /* Lighter red, loss indicators */
--orange:       #F97316   /* Energy CTA, accents, active states */
--orange-glow:  #FF9500   /* Orange hover state */

/* Surfaces */
--bg:           #050D1F   /* Page background */
--bg-card:      #0A1628   /* Card surface */
--bg-card-2:    #0D1F3C   /* Elevated card surface (hover) */

/* Borders */
--border:       rgba(255,255,255,0.08)   /* Default border */
--border-glow:  rgba(249,115,22,0.4)    /* Orange glow border */

/* Text */
--text-primary: #F0F4FF   /* Primary text — meets WCAG AA on --bg */
--text-muted:   #7A8BB5   /* Secondary text */
--text-dim:     #3D5080   /* Tertiary text, labels, timestamps */

/* Semantic */
--gold:         #F5C518   /* Rank 1 */
--silver:       #A8B2C3   /* Rank 2 */
--bronze:       #CD7F32   /* Rank 3 */
--green:        #22C55E   /* Win / success / promotion */

/* Spacing & Shape */
--gap-section:  80px      /* Vertical section padding */
--gap-block:    48px      /* Block-level gap */
--radius-card:  12px      /* Card border-radius */
--radius-btn:   8px       /* Button border-radius */
--transition:   200ms cubic-bezier(0.4,0,0.2,1)   /* Standard easing */
```

### Icons

All icons use **Lucide** (consistent stroke width = 2, rounded caps). Loaded via CDN in the prototype:

```html
<script src="https://unpkg.com/lucide@latest/dist/umd/lucide.js"></script>
```

Icons are initialised once after DOM load with `lucide.createIcons()`. In React, use the `lucide-react` package instead:

```bash
npm install lucide-react
```

```tsx
import { Trophy, Calendar, TrendingUp } from 'lucide-react';
```

---

## 2. Page Structure

The page is divided into **12 sections** in this order:

```
<header>  ← Sticky navigation bar
<main>
  ├── #hero          ← Full-height hero + live match card
  ├── .marquee-strip ← Red scrolling news ticker
  ├── .stats-section ← 4 global KPI blocks
  ├── #standings     ← Team league table + upcoming fixtures sidebar
  ├── #players       ← Player ranking cards (top 4)
  ├── #schedule      ← Match schedule with filter buttons
  ├── .section       ← Top scorers (wins + rating leaderboards)
  ├── #stats         ← Data visualisation (line, bar, donut charts + KPI strip)
  ├── #news          ← Featured article + sidebar + article grid
  └── .section       ← CTA registration banner
<footer>             ← 4-column footer + social links
```

### Anchor IDs (for navigation and deep-linking)

| ID | Section |
|---|---|
| `#standings` | Team league table |
| `#players` | Player rankings |
| `#schedule` | Match schedule |
| `#stats` | Statistics & charts |
| `#news` | News & announcements |

---

## 3. Component Catalogue

### Buttons

Four variants, all use the `.btn` base class:

```html
<!-- Primary (orange, glowing) -->
<a class="btn btn--primary">Tham Gia</a>

<!-- Ghost (transparent, bordered) -->
<a class="btn btn--ghost">Đăng Nhập</a>

<!-- Outline (orange border) -->
<a class="btn btn--outline">Chi Tiết</a>

<!-- Red (destructive / live action) -->
<a class="btn btn--red">Xem Ngay</a>
```

### Badges

Small pill-shaped status indicators:

```html
<span class="badge badge--live">ĐANG DIỄN RA</span>  <!-- red -->
<span class="badge badge--new">Sắp Diễn Ra</span>    <!-- orange -->
<span class="badge badge--season">Mùa 2026</span>    <!-- blue -->
<span class="badge badge--win">Kết Thúc</span>        <!-- green -->
<span class="badge badge--loss">Thua</span>           <!-- red muted -->
```

### Category Badges (News)

Rectangular badges used in news cards:

```html
<span class="cat-badge cat--result">Kết Quả</span>    <!-- green -->
<span class="cat-badge cat--rule">Điều Lệ</span>      <!-- orange -->
<span class="cat-badge cat--player">Cầu Thủ</span>    <!-- blue -->
<span class="cat-badge cat--schedule">Lịch Đấu</span> <!-- silver -->
<span class="cat-badge cat--announce">Thông Báo</span><!-- red -->
```

### Card

Base card shell used throughout:

```html
<div class="card">
  <div class="card__header">
    <div class="card__header-left">
      <!-- icon + title -->
    </div>
    <!-- optional right action -->
  </div>
  <!-- card body content -->
</div>
```

### Section Header

Consistent eyebrow + title pattern used at the top of each section:

```html
<div class="section-header">
  <div class="section-header__eyebrow">
    <div class="section-header__line"></div>        <!-- orange 28px bar -->
    <span class="section-header__label">Label</span>
  </div>
  <h2 class="section-header__title">Section Title</h2>
  <p class="section-header__desc">Optional description.</p>
</div>
```

### Team Rank Badge

Used in the standings table for positions 1–3:

```html
<div class="team-rank team-rank--1">1</div>  <!-- gold -->
<div class="team-rank team-rank--2">2</div>  <!-- silver -->
<div class="team-rank team-rank--3">3</div>  <!-- bronze -->
<div class="team-rank">4</div>               <!-- default dim -->
```

### Form Dot (Win/Loss Indicator)

Five-dot row showing recent match form:

```html
<div class="form-dots" aria-label="WWLWW">
  <div class="form-dot form-dot--w" title="Thắng"></div>  <!-- green -->
  <div class="form-dot form-dot--l" title="Thua"></div>   <!-- red -->
  <div class="form-dot form-dot--d" title="Hoà"></div>    <!-- grey -->
</div>
```

### Player Card

```html
<article class="player-card">
  <div class="player-card__header"> ... </div>
  <div class="player-card__stats">
    <div class="player-stat">
      <span class="player-stat__val player-stat__val--orange">1,842</span>
      <span class="player-stat__label">Điểm</span>
    </div>
    ...
  </div>
  <div class="player-card__rank-info"> ... </div>
</article>
```

`player-stat__val` colour modifiers: `--orange`, `--green`, `--blue`.

### Schedule Item

Three layout states driven by a modifier class on the left border:

```html
<div class="schedule-item schedule-item--live">      <!-- red left border -->
<div class="schedule-item schedule-item--upcoming">  <!-- orange left border -->
<div class="schedule-item schedule-item--completed"> <!-- green left border -->
```

### Charts (Pure SVG / CSS, no library)

#### Line Chart
SVG-based. Data points are hardcoded as `<polyline points="…">` coordinates. Viewbox is `720×200`. The x-axis spans x=108 (round 1) to x=700 (round 11) in 66px steps. The y-axis maps wins 0–9 linearly to y=186–20.

#### Bar Chart
Pure CSS. Each bar is a `<div class="bar-row__fill">` with `width` set as a percentage inline style. Animate on `.visible` class if needed.

#### Donut Chart
SVG ring chart using `stroke-dasharray` / `stroke-dashoffset` on `<circle>` elements with `r=50`. Circumference = 2π×50 ≈ 314px. Each segment's dash length = `(percentage / 100) × 314`.

---

## 4. CSS Architecture

### Methodology

**BEM-lite** — Block (`nav`), Element (`nav__link`), Modifier (`nav__link--active`). Double underscores for elements, double dashes for modifiers.

### Responsive Breakpoints

| Breakpoint | Target |
|---|---|
| `max-width: 1024px` | Tablet landscape — collapse 2-column grids to 1-column |
| `max-width: 768px` | Tablet portrait — hide desktop nav, stack schedule items |
| `max-width: 480px` | Mobile — stack hero actions, collapse stats grid |

### Z-Index Scale

| Layer | Value | Usage |
|---|---|---|
| Default content | `0` | Normal flow |
| Hero background | `0` | `.hero__bg`, `.hero__grid` |
| Hero content | `1` | `.hero__content` |
| CTA overlay | `1` | `.cta-banner__content` |
| Navigation | `1000` | `.nav` (fixed) |

### Scroll Animation

Elements with `.fade-up` start hidden (`opacity:0; transform:translateY(24px)`) and become visible when an `IntersectionObserver` adds `.visible`. Threshold: 8% in viewport, 40px bottom margin. Staggered with `transition-delay` inline styles.

`prefers-reduced-motion` is respected — all `.fade-up` elements are immediately marked `.visible` when the OS setting is active.

---

## 5. JavaScript Behaviour

All JS is vanilla, inlined at the bottom of `<body>`. There are four behaviours:

| Behaviour | Trigger | Effect |
|---|---|---|
| **Icon init** | Page load | `lucide.createIcons()` renders all `data-lucide` attributes |
| **Filter buttons** | Click on `.filter-btn` | Toggles `active` class and `aria-pressed` attribute |
| **Fade-up animations** | `IntersectionObserver` on `.fade-up` | Adds `.visible` class; unobserves after first trigger |
| **Nav scroll style** | `scroll` event (passive) | Increases nav opacity from `0.85` → `0.97` after 20px scroll |
| **Active nav link** | `IntersectionObserver` on `section[id]` | Adds `nav__link--active` to the matching nav link at 40% threshold |

---

## 6. Accessibility

| Feature | Implementation |
|---|---|
| Keyboard navigation | All interactive elements are focusable; `:focus-visible` shows a 2px orange outline |
| Screen readers | `aria-label`, `role="list"`, `role="article"`, `aria-live` on live match badge |
| Chart accessibility | Each chart has a visually hidden `<p class="sr-only">` text summary |
| Form dots | `aria-label="WWLWW — Thắng thắng thua thắng thắng"` on the container |
| Semantic HTML | `<header>`, `<main>`, `<footer>`, `<nav>`, `<article>`, `<aside>`, `<section>` |
| Skip link | `#main-content` target on `<main>` |
| Color independence | Win/loss never conveyed by color alone — always paired with icon or text |
| Reduced motion | `prefers-reduced-motion: reduce` disables fade-up and marquee animations |
| Contrast | All text–background pairs target WCAG AA (4.5:1 minimum) |

---

## 7. Migrating to React TypeScript

### Recommended Stack

```
Next.js 14+ (App Router)   ← Page routing, SSR/SSG for SEO
Tailwind CSS v4            ← Replace inline CSS with utility classes
lucide-react               ← Drop-in icon replacement
shadcn/ui                  ← Pre-built accessible components
```

### Step-by-Step Migration Plan

#### Step 1 — Bootstrap the project

```bash
npx create-next-app@latest hsl-web --typescript --tailwind --app --src-dir
cd hsl-web
npm install lucide-react
npx shadcn-ui@latest init
```

#### Step 2 — Translate design tokens to Tailwind

Add to `tailwind.config.ts`:

```ts
theme: {
  extend: {
    colors: {
      navy:    { DEFAULT: '#001F5B', dark: '#001040', mid: '#002880' },
      brand:   { red: '#D32F2F', 'red-light': '#EF5350' },
      orange:  { DEFAULT: '#F97316', glow: '#FF9500' },
      bg:      { DEFAULT: '#050D1F', card: '#0A1628', 'card-2': '#0D1F3C' },
      text:    { primary: '#F0F4FF', muted: '#7A8BB5', dim: '#3D5080' },
    },
    fontFamily: {
      heading: ['Russo One', 'sans-serif'],
      body:    ['Chakra Petch', 'sans-serif'],
    },
    borderRadius: {
      card: '12px',
      btn:  '8px',
    },
    transitionTimingFunction: {
      standard: 'cubic-bezier(0.4,0,0.2,1)',
    },
  },
}
```

Load fonts in `src/app/layout.tsx`:

```tsx
import { Russo_One, Chakra_Petch } from 'next/font/google';

const russoOne = Russo_One({ weight: '400', subsets: ['latin'], variable: '--font-heading' });
const chakraPetch = Chakra_Petch({ weight: ['300','400','500','600','700'], subsets: ['latin'], variable: '--font-body' });
```

#### Step 3 — Component breakdown

Split the single HTML into these components:

```
src/
├── app/
│   ├── layout.tsx          ← Fonts, global metadata
│   └── page.tsx            ← Assembles all sections
├── components/
│   ├── layout/
│   │   ├── Navbar.tsx           ← .nav (sticky, scroll effect, active link)
│   │   └── Footer.tsx           ← .footer
│   ├── ui/                      ← Reusable primitives
│   │   ├── Badge.tsx            ← .badge variants
│   │   ├── Button.tsx           ← .btn variants
│   │   ├── Card.tsx             ← .card shell
│   │   ├── SectionHeader.tsx    ← .section-header pattern
│   │   └── FormDots.tsx         ← .form-dots win/loss row
│   ├── sections/
│   │   ├── Hero.tsx             ← Hero + LiveMatchCard
│   │   ├── MarqueeStrip.tsx     ← Scrolling news ticker
│   │   ├── StatsBanner.tsx      ← 4 global KPI blocks
│   │   ├── Standings.tsx        ← League table + fixtures sidebar
│   │   ├── PlayerRankings.tsx   ← Player card grid
│   │   ├── Schedule.tsx         ← Schedule list + filter buttons
│   │   ├── TopScorers.tsx       ← Scorer leaderboards
│   │   ├── Statistics.tsx       ← Charts (line, bar, donut) + KPI strip
│   │   └── News.tsx             ← Featured article + sidebar + grid
│   └── charts/
│       ├── LineChart.tsx        ← SVG line/area chart
│       ├── BarChart.tsx         ← CSS horizontal bar chart
│       └── DonutChart.tsx       ← SVG ring chart
└── types/
    ├── team.ts             ← Team, Standing
    ├── player.ts           ← Player, RankTier
    ├── match.ts            ← Match, SubMatch, MatchStatus
    └── news.ts             ← Article, NewsCategory
```

#### Step 4 — Type definitions

Start with the core domain types that mirror the backend API:

```ts
// types/match.ts
export type MatchStatus = 'live' | 'upcoming' | 'completed';

export interface SubMatch {
  label: string;           // e.g. "Đơn A"
  score?: string;          // e.g. "11-7, 11-9"
  result?: 'win' | 'loss' | 'pending';
}

export interface Match {
  id: string;
  homeTeam: string;
  awayTeam: string;
  homeScore: number;
  awayScore: number;
  subMatches: SubMatch[];
  status: MatchStatus;
  venue: string;
  round: number;
  date: string;            // ISO string
}

// types/player.ts
export type RankTier = 'C1'|'C2'|'C3'|'C4'|'H1'|'H2'|'B1'|'B2'|'B3'|'B4'|'A1'|'A2';

export interface Player {
  id: string;
  name: string;
  club: string;
  rating: number;
  rankTier: RankTier;
  wins: number;
  losses: number;
  ratingChange: number;    // positive = up, negative = down
  kOverride?: number;      // BĐH override of k-factor
}

// types/team.ts
export type FormResult = 'W' | 'L' | 'D';

export interface Standing {
  rank: number;
  teamId: string;
  teamName: string;
  played: number;
  won: number;
  lost: number;
  pointsFor: number;
  pointsAgainst: number;
  form: FormResult[];      // last 5
  points: number;
}
```

#### Step 5 — Replace SVG charts (optional upgrade)

The prototype uses hand-crafted SVG charts. For real data, replace with a lightweight library:

```bash
npm install recharts          # recommended — tree-shakable, React-native
# OR
npm install @visx/visx        # lower-level D3-based, maximum control
```

Map prototype chart → Recharts component:

| Prototype | Recharts |
|---|---|
| SVG line chart | `<LineChart>` + `<Area>` |
| CSS bar chart | `<BarChart layout="vertical">` |
| SVG donut | `<PieChart>` + `<Pie innerRadius>` |

Keep the same color tokens — pass them as `stroke` / `fill` props from your Tailwind config.

#### Step 6 — Data fetching

Connect to the existing Go backend at `https://api.thuyetmt.io.vn/api/v1`:

```ts
// lib/api.ts
const BASE = process.env.NEXT_PUBLIC_API_URL ?? 'http://localhost:8080/api/v1';

export async function getStandings(seasonId: string): Promise<Standing[]> {
  const res = await fetch(`${BASE}/seasons/${seasonId}/standings`, {
    next: { revalidate: 60 },   // ISR — refresh every 60s
  });
  if (!res.ok) throw new Error('Failed to fetch standings');
  return res.json();
}
```

Use **React Server Components** for standings, schedule, and news (static-ish data), and **Client Components** with `useSWR` or `React Query` for the live match card (polls every 15–30s).

```ts
// Live match — client component
'use client';
import useSWR from 'swr';

const { data: liveMatch } = useSWR('/api/v1/matches/live', fetcher, {
  refreshInterval: 15_000,   // 15 seconds
});
```

---

### Quick Reference — HTML class → Tailwind mapping

| HTML class | Tailwind equivalent |
|---|---|
| `.container` | `max-w-[1280px] mx-auto px-6` |
| `.section` | `py-20` |
| `.card` | `bg-[#0A1628] border border-white/[0.08] rounded-[12px] overflow-hidden` |
| `.btn--primary` | `bg-orange-500 text-white rounded-[8px] px-4 py-2 font-semibold shadow-[0_0_24px_rgba(249,115,22,0.35)] hover:shadow-[0_0_40px_rgba(249,115,22,0.5)] hover:-translate-y-px transition-all` |
| `.badge--live` | `inline-flex items-center gap-1.5 px-3 py-0.5 rounded-full text-[11px] font-semibold uppercase tracking-wide bg-red-500/15 text-red-400 border border-red-500/30` |
| `.fade-up` | Use `framer-motion` `<motion.div initial={{opacity:0,y:24}} whileInView={{opacity:1,y:0}}` |
| `.form-dot--w` | `w-2 h-2 rounded-full bg-green-500` |
| `.form-dot--l` | `w-2 h-2 rounded-full bg-red-500` |
| `--transition` | `transition-all duration-200 ease-[cubic-bezier(0.4,0,0.2,1)]` |
