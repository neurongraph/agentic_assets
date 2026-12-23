# Style 1 — Carbon workbench

## Intent

Use this system for a focused operational readout: architecture, business process, data profiling, controls, delivery status, comparisons, or interactive evidence. It is inspired by IBM Carbon G10 in light mode and G100 in dark mode, distilled from the supplied data-profiling presentations.

It should feel precise and calm: an application shell, flat layers, dense but breathable information, and colour that signals status rather than decoration.

## Typography

- Primary: `IBM Plex Sans`, with `Helvetica Neue`, Arial, sans-serif fallback.
- Code/data: `IBM Plex Mono`, Menlo, Consolas, monospace.
- Headline: 300 weight, `clamp(26px, 3vw, 40px)`, line-height `1.12–1.15`.
- Section heading: 400 weight, `20px`.
- Component heading: 600 weight, `16px`.
- Body: 400 weight, `14px/1.45`; lede: `15–16px` and muted.
- Labels: `12px`, 600 weight, slight letter spacing. Use uppercase only for compact metadata labels.
- Use tabular numerals for measures and mono only for data identifiers, code, and compact technical provenance.

## Tokens

Place these at the top of the page. Do not introduce direct colours in component rules unless a diagram marker genuinely needs one.

```css
:root {
  color-scheme: light dark;
  --bg: #f4f4f4;
  --layer: #ffffff;
  --layer-2: #e8e8e8;
  --ink: #161616;
  --muted: #525252;
  --line: #e0e0e0;
  --strong: #8d8d8d;
  --accent: #0f62fe;
  --accent-bg: #edf5ff;
  --good: #198038;
  --good-bg: #defbe6;
  --warn: #8e6a00;
  --warn-bg: #fcf4d6;
  --bad: #da1e28;
  --bad-bg: #fff1f1;
  --purple: #8a3ffc;
  --shell: #161616;
  --shell-ink: #f4f4f4;
  --tag-blue: #d0e2ff; --tag-blue-ink: #0043ce;
  --tag-purple: #e8daff; --tag-purple-ink: #6929c4;
  --tag-green: #a7f0ba; --tag-green-ink: #0e6027;
  --tag-red: #ffd7d9; --tag-red-ink: #a2191f;
  --tag-warm: #fcf4d6; --tag-warm-ink: #684e00;
  --tag-gray: #e0e0e0; --tag-gray-ink: #393939;
}
:root[data-theme="dark"] {
  --bg: #161616;
  --layer: #262626;
  --layer-2: #393939;
  --ink: #f4f4f4;
  --muted: #c6c6c6;
  --line: #393939;
  --strong: #6f6f6f;
  --accent: #78a9ff;
  --accent-bg: #001d6c;
  --good: #42be65;
  --good-bg: #044317;
  --warn: #f1c21b;
  --warn-bg: #3d3200;
  --bad: #fa4d56;
  --bad-bg: #520408;
  --purple: #be95ff;
  --tag-blue: #0043ce; --tag-blue-ink: #d0e2ff;
  --tag-purple: #6929c4; --tag-purple-ink: #e8daff;
  --tag-green: #0e6027; --tag-green-ink: #a7f0ba;
  --tag-red: #a2191f; --tag-red-ink: #ffd7d9;
  --tag-warm: #684e00; --tag-warm-ink: #fcf4d6;
  --tag-gray: #525252; --tag-gray-ink: #e0e0e0;
}
```

## Shell and backgrounds

- Background: flat `--bg`; never use a gradient.
- Shell: fixed or sticky `--shell`, 48px high, with `--shell-ink` text and 1px `#393939` separators.
- Main content: `max-width: 1584px`, centred; horizontal page padding `max(16px, 2vw)`.
- Use `--layer` for cards, `--layer-2` for table headers and hover states, and 1px `--line` to make joins explicit.
- Optional diagram stage: a restrained 24px engineering grid, never a decorative full-page grid.

```css
body { margin: 0; background: var(--bg); color: var(--ink); font: 400 14px/1.45 'IBM Plex Sans', 'Helvetica Neue', Arial, sans-serif; letter-spacing: .16px; overflow-x: clip; }
.shell { min-height: 48px; background: var(--shell); color: var(--shell-ink); display: flex; align-items: center; gap: 12px; padding: 0 max(16px, 2vw); }
main { max-width: 1584px; margin: 0 auto; padding: 24px max(16px, 2vw) 48px; }
.card { background: var(--layer); border: 1px solid var(--line); padding: 16px 20px 20px; }
.grid-bg { background-color: var(--bg); background-image: linear-gradient(to right, var(--line) 1px, transparent 1px), linear-gradient(to bottom, var(--line) 1px, transparent 1px); background-size: 24px 24px; }
```

## Layout grammar

- Use a sticky shell first, then a horizontally scrollable tab bar when the presentation has 3+ viewpoints.
- Default section layout: eyebrow, light-weight `h1`, muted lede, then evidence.
- Use a 1.35:1 two-column grid for a main visual plus explanation. Collapse to one column at 960px.
- Use 1px gutters and a matching border for KPI/tile grids. The result reads as a unified analytical surface.
- Cards have square corners, no shadows, and no floating appearance.
- Tables use left-aligned headings, clear row rules, and a distinct layer for column headers.

```css
.grid-2 { display: grid; grid-template-columns: minmax(0, 1.35fr) minmax(0, 1fr); gap: 16px; align-items: start; }
.kpis { display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 1px; background: var(--line); border: 1px solid var(--line); }
.kpi { background: var(--layer); padding: 14px 16px; }
.kpi b { display: block; font-size: clamp(24px, 2.4vw, 32px); font-weight: 300; line-height: 1.15; }
.tag { display: inline-block; border-radius: 24px; padding: 2px 10px; font-size: 12px; line-height: 18px; font-weight: 500; white-space: nowrap; background: var(--tag-gray); color: var(--tag-gray-ink); }
.tag.blue { background: var(--tag-blue); color: var(--tag-blue-ink); }
.tag.purple { background: var(--tag-purple); color: var(--tag-purple-ink); }
.tag.green { background: var(--tag-green); color: var(--tag-green-ink); }
.tag.red { background: var(--tag-red); color: var(--tag-red-ink); }
@media (max-width: 960px) { .grid-2 { grid-template-columns: 1fr; } }
```

## Interaction components

- Tabs are text-first, 46px high, `3px solid transparent` at the bottom. An active tab uses `--accent` bottom border and a 600-weight label.
- Buttons are 40px high and square. Primary: `--accent`; secondary: `--layer-2`; ghost: transparent with a 1px inset accent rule.
- A selected segmented-control item reverses to `--ink` background and `--bg` text.
- Status colours have fixed meaning: blue = active/informational, green = passing/approved, yellow = caution/review, red = failed/risk, purple = agentic/alternate conceptual layer. Never repurpose red as decoration.
- All controls need a 2px accent focus outline.

## Avoid

- Gradients, glass panels, drop shadows, decorative colour blocks, and rounded floating cards.
- Dense dashboards without a narrative question.
- More than one strong accent in a single small component unless the colours encode a legend.
- Status colours without a text label or a non-colour differentiator.
