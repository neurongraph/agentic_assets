# Style 2 — Lifesphere editorial

## Intent

Use this system for an authored concept deck, manifesto, cultural narrative, or visual architecture story. It is distilled from the supplied LifeSphereOS deck: warm paper, terracotta single-ink graphics, deliberately editorial typography, ruled systems, and large controlled composition.

The identity comes from contrast between a forceful sans display face and a literary serif. It must feel designed, not like a generic slide template.

## Typography

- Display: `Bricolage Grotesque`, system sans-serif fallback. Use 700–800 weight, normally uppercase, tight tracking, and `0.9–0.96` line height.
- Narrative text: `Fraunces`, Georgia, serif. Use italic for pull quotes, descriptions, metadata, and soft labels; use roman selectively for denser explanation.
- Display title: `clamp(54px, min(6vw, 10vh), 136px)` depending on layout.
- Main body: `clamp(16px, 1.2vw, 22px)`, `1.45–1.5` line height.
- Small metadata: `clamp(13px, .95vw, 16px)` with gentle tracking.
- Do not use IBM Plex, UI chips, or code-heavy styles in the primary composition. If code is necessary, use a restrained monospace run inside editorial body copy.

## Tokens and dark theme

Style 2 remains single-ink in both modes: the paper and ink exchange into a low-glare night edition. Use opacity tokens rather than new decorative colours.

```css
:root {
  color-scheme: light dark;
  --paper: #faf1e2;
  --paper-deep: #f2e5cf;
  --paper-very-deep: #e8d7b6;
  --ink: #b53d2a;
  --ink-deep: #8e2d1f;
  --ink-78: rgb(181 61 42 / .78);
  --ink-50: rgb(181 61 42 / .50);
  --ink-32: rgb(181 61 42 / .32);
  --frame: #0a0a0a;
}
:root[data-theme="dark"] {
  --paper: #241713;
  --paper-deep: #30201a;
  --paper-very-deep: #422a21;
  --ink: #ff9b7d;
  --ink-deep: #ffc0ac;
  --ink-78: rgb(255 155 125 / .78);
  --ink-50: rgb(255 155 125 / .50);
  --ink-32: rgb(255 155 125 / .32);
  --frame: #0a0a0a;
}
```

## Surface and composition

- The stage uses `--paper`; outside the stage is `--frame` in slide mode.
- Add a subtle risograph-like dot texture with `opacity: .08–.10`. It is atmosphere, not content.
- Default safe area: `clamp(56px, 5vw, 110px)` horizontally and `clamp(54px, 6vh, 110px)` vertically. Never let titles or page numbers touch the frame.
- Use fine `1–1.5px` `--ink` rules; dashed rules use `--ink-32`.
- Frame information with rules, bordered panels, ledger rows, or an editorial grid. Avoid soft cards and shadows.
- Preserve ample blank paper. Empty space is part of the composition.

```css
body { margin: 0; background: var(--frame); color: var(--ink); font-family: 'Fraunces', Georgia, serif; }
.stage { position: relative; width: 100vw; height: 100vh; overflow: hidden; background: var(--paper); }
.stage::before { content: ''; position: absolute; inset: 0; pointer-events: none; opacity: .09; background-image: radial-gradient(circle at 1px 1px, var(--ink-50) .5px, transparent 1px); background-size: 4px 4px; }
.display { font-family: 'Bricolage Grotesque', system-ui, sans-serif; font-style: normal; font-weight: 800; text-transform: uppercase; line-height: .92; letter-spacing: -.012em; }
.editorial-copy { font-family: 'Fraunces', Georgia, serif; font-style: italic; line-height: 1.45; }
```

## Reusable visual grammar

### Cover / impact

- Two columns: large display headline on the left and a custom single-ink SVG emblem, diagram, or typographic construct on the right.
- Use outlined pills and rectangular tags as semantic descriptors. Pills may be rounded here; they are a deliberate editorial motif, not generic UI.
- Keep controls visually secondary and outside the narrative cluster.

### Manifesto / feature

- Two balanced columns: bold statement and tags on the left, a small number of considered paragraphs on the right.
- Add a signature or provenance rule at the base of the narrative column.

### Ledger / programme

- One strong top bar, an array of ruled horizontal rows, and a small status or metadata mark at the far edge.
- Aim for 4–7 rows. On narrow displays, stack each row’s cells while retaining its rule.

### Index cards

- Use 2×2 or 3-column arrangements of simple bordered cards.
- Every card needs a small top row, an assertive title, short description, and small bottom metadata row.

### Diagram plate

- Place the diagram in a fine outlined box. Use one ink colour only.
- Accompany it with 2–3 captions below rather than overfilling nodes.
- Use circles, rings, precise rectangles, dashed connectors, and labels. Keep stroke widths consistent.

## Theme control

The theme control must remain available but subordinate. Place it at the upper edge of the stage or in a compact persistent navigation strip. It should use the paper background, an ink border, and normal `Fraunces` text. It must not introduce a blue UI treatment.

## Avoid

- Multiple accent hues, colour-coded category badges, gradients, photos used as decoration, shadows, and dashboard widgets.
- Conventional “corporate” slide fragments such as an accent line beneath every title.
- Excessive rounded containers. Only the outlined pill is rounded.
- Tiny copy. Reduce content before reducing type below legibility.
- An all-italic presentation. The tension between display sans, italic serif, and occasional roman serif is necessary.
