# Design System — Lumina HR

## 🎨 Design Philosophy

**Warm Editorial** — Lumina HR's design brings humanity to HR through warm neutrals, deliberate typography, and a single accent color. The goal: make employees *feel* cared for.

---

## 🎭 Visual Identity

### Color Palette

| Token | OKLCH (Light) | OKLCH (Dark) | Purpose |
|-------|---------------|-------------|----------|
| `background` | `0.985 0.008 75` | `0.16 0.012 55` | Page backgrounds |
| `foreground` | `0.18 0.015 55` | `0.93 0.012 65` | Body text |
| `card` | `1.0 0.004 75` | `0.195 0.014 55` | Card surfaces |
| `primary` | `0.58 0.16 35` | `0.72 0.16 38` | **Terracotta-coral** accent |
| `success` | `0.6 0.15 150` | `0.65 0.16 150` | Approved / positive |
| `warning` | `0.72 0.15 85` | `0.75 0.15 85` | Pending status |
| `destructive` | `0.55 0.2 25` | `0.62 0.19 25` | Rejected / destructive |

### Typography

- **Fraunces** (serif) — Display, headings, page titles
- **General Sans** (sans-serif) — Body, labels, navigation
- **Geist Mono** (monospace) — Code snippets, API responses

### Motion

- `fade-in` — 0.4s entrance animation
- `fade-in-scale` — 0.35s for modals/cards
- `slide-in-right` — 0.35s for sidebars
- `sparkle-pulse` — 2.4s for AI affordances
- `shimmer` — 2s infinite for loading skeletons

---

## 🔍 For Developers

See `src/frontend/tailwind.config.js` for full theme configuration.

All components use semantic tokens — no raw hex colors.

Design tokens in `src/frontend/src/index.css`:

```css
--background: 0.985 0.008 75;
--foreground: 0.18 0.015 55;
--primary: 0.58 0.16 35;
--font-display: Fraunces, serif;
--font-body: "General Sans", sans-serif;
--radius: 8px;
```

---

**Full design documentation in code.**