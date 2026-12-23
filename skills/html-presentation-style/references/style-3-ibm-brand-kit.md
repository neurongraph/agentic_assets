# Style 3 — IBM brand-kit

## Intent

Use this style for a client-facing corporate narrative, delivery proposition, leadership update, roadmap, or capability story. It is based on the supplied IBM PowerPoint brand-kit analysis: a predominantly white canvas; black, high-contrast type and structural marks; selective vivid blue; and spacious ice-blue regional washes.

It is less application-like than Style 1 and less authored/editorial than Style 2. The visual outcome should feel open, engineered, and corporate without falling into a conventional dense dashboard.

## Core principles

- **White space leads.** Let the content breathe on a predominantly white or near-white canvas.
- **Blue identifies, it does not decorate.** Use it for a headline, section marker, active state, link, or key structural signal.
- **Ice-blue regions segment the story.** Use broad, soft asymmetric washes or columns instead of heavy black borders and boxed-in grids.
- **Containers isolate complexity.** Complex diagrams or data can sit in white panels against an ice-blue field.
- **Flat vector language.** Use minimally detailed line icons, thin circular geometries, or precise accent boxes when they explain the content.

## Typography

- Primary: `IBM Plex Sans`, with `Helvetica Neue`, Arial, sans-serif fallback.
- Technical labels: `IBM Plex Mono`, Menlo, Consolas, monospace, sparingly.
- Main title: 300–400 weight, `clamp(30px, 3.8vw, 54px)`, `1.08–1.15` line-height, normal-to-slightly-open tracking. Use `--brand-blue` or `--ink`.
- Section/column title: 600 weight, `20–26px`, usually `--ink`.
- Body: 400 weight, `15–17px/1.45–1.55`, `--muted` or `--ink` depending on hierarchy.
- Metadata/footer: 400 weight, `12–13px`, `--muted`.
- Prefer sentence case. Avoid all-caps except for short category labels or compact slide metadata.

## Tokens and themes

The source kit specifies its light values. The dark tokens below preserve the kit’s hierarchy and contrast while retaining blue and ice-blue roles for the required theme toggle.

```css
:root {
  color-scheme: light dark;
  --canvas: #ffffff;
  --canvas-subtle: #f4f4f4;
  --surface: #ffffff;
  --ice-blue: #e5f6ff;
  --soft-blue: #bae6ff;
  --sky-blue: #33b1ff;
  --brand-blue: #0961fd;
  --lavender: #a56eff;
  --ink: #000000;
  --muted: #525252;
  --line: #e0e0e0;
  --success: #198038;
  --success-bg: #defbe6;
  --warning-bg: #fcf4d6;
  --critical-bg: #fff1f1;
  --critical: #da1e28;
  --on-blue: #ffffff;
}
:root[data-theme="dark"] {
  --canvas: #161616;
  --canvas-subtle: #262626;
  --surface: #262626;
  --ice-blue: #003a6d;
  --soft-blue: #00539a;
  --sky-blue: #78a9ff;
  --brand-blue: #78a9ff;
  --lavender: #be95ff;
  --ink: #f4f4f4;
  --muted: #c6c6c6;
  --line: #525252;
  --success: #42be65;
  --success-bg: #044317;
  --warning-bg: #3d3200;
  --critical-bg: #520408;
  --critical: #fa4d56;
  --on-blue: #161616;
}
```

## Surface and background grammar

- Primary background: `--canvas`.
- Use `--ice-blue` for a full-height side region, one asymmetric column, an interstitial band, or a broad diagram field. It should occupy a purposeful region, never appear as a small random tint.
- Use `--soft-blue` only for a second-level fill or a visual progression. Use `--sky-blue` as a small highlight within that progression.
- Prefer whitespace and colour fields over thick black separators. Use a 1px `--line` only where a boundary is genuinely needed.
- Cards are white/`--surface`, square or very subtly rounded (`0–2px`), have no shadow, and are used to isolate a data table, model, or dense content group.
- Avoid gradients. Although the analysed kit recorded graduated blue structures, implement hierarchy with discrete colour steps that maintain accessibility and theme reliability.

```css
body { margin: 0; background: var(--canvas); color: var(--ink); font: 400 16px/1.5 'IBM Plex Sans', 'Helvetica Neue', Arial, sans-serif; }
.brand-region { background: var(--ice-blue); }
.content-panel { background: var(--surface); border: 1px solid var(--line); padding: clamp(20px, 2.4vw, 40px); }
.section-label { color: var(--brand-blue); font-size: 12px; font-weight: 600; letter-spacing: .04em; text-transform: uppercase; }
```

## Layout patterns

Choose one dominant pattern per slide or flowing section.

### 1. Asymmetric statement

- Two columns, roughly 60/40 or 65/35.
- White content field for the headline and central argument; ice-blue companion field for a short proof point, illustration, or stack of 2–4 metrics.
- Use a blue title or a small blue section label, not both at maximal visual weight.

### 2. Regional capability map

- A broad ice-blue background region holds a system map or process.
- Float one or two white diagram panels inside it, with slim rules and a concise legend.
- Use blue to show the primary route; lavender can separate a non-primary category or progression step.

### 3. White-container data story

- Light/ice-blue page field with 2–4 isolated white panels.
- Each panel has one concise heading and an analytical visual: metric, comparison, process, or evidence table.
- Avoid making all panels visually identical if one contains the dominant message.

### 4. Timeline or progression

- Use a horizontal sequence of 3–5 discrete blocks or markers.
- Progress through `--soft-blue`, `--sky-blue`, `--brand-blue`, and optionally `--lavender` only when the colours carry a category or stage distinction.
- Include direct labels and dates; never rely on the progression colours alone.

### 5. Headline plus proof

- Large left-aligned light/regular title at the top or left.
- One proof visual or simple architecture diagram beneath/beside it.
- Add only the metadata, source, or footnote the audience needs.

## Components

- **Section label:** small blue uppercase metadata label, used once per major region.
- **Active marker:** a narrow blue rule, square, or tab edge. Use one per slide/section.
- **Link/button:** flat blue fill with `--on-blue` text, or white background with a 1px blue outline. Use square corners and 40px minimum height.
- **Icon:** thin flat vector glyph. Circular outlines are permitted when they create a meaningful containment or a repeated structural language; avoid decorative icon circles.
- **Alert:** light green, amber, or soft-red fill with text and a visible title. Colour alone never conveys status.
- **Footer:** a thin muted rule or quiet text line, with page number and source/provenance set in `--muted`.

## Diagrams

- Use black/dark structural lines with blue active paths, arrows, or labels.
- Place complex systems inside a white panel over an ice-blue field.
- Use soft blue for grouped regions and lavender only to distinguish a secondary category, not for arbitrary visual variety.
- Keep connector strokes at 1–2px and nodes flat. Nodes may be white with fine outlines or solid blue when they represent the primary action.
- Refer to [SVG diagrams and subtle animation](svg-diagrams.md) for accessibility and motion requirements.

## Avoid

- Thick black boxes around every element, dense Carbon-style application chrome, and pervasive table-grid layouts. Choose Style 1 when an operational workbench is actually required.
- Large dark background fields in the light edition. The source language is bright and open.
- Gradients, glass effects, soft shadows, and rounded SaaS cards.
- Repeating corporate-blue decorative stripes or blue used solely to make a page feel branded.
- More than one non-status accent category without a stated visual meaning.
