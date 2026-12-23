# SVG diagrams and subtle animation

## Diagram first principles

SVG diagrams are part of the presentation’s argument. They must make structure, direction, grouping, comparison, or scale clearer than prose would.

- Start with a `viewBox`; render with `width: 100%; height: auto; display: block`.
- Use semantic groups (`<g id="inputs">`, `<g id="decision-gate">`) and a `<title>`/`<desc>` for diagrams that need an accessible summary.
- Define markers in `<defs>` and use them consistently. Use CSS variables for fill and stroke so theme switching works.
- Keep node text short. Labels explain a node; captions explain the implication.
- Ensure connectors never run through labels. Use elbows or gentle curves deliberately.
- Make a complex diagram horizontally scrollable on a phone rather than shrinking its labels below legibility.

## Visual treatment by style

### Style 1 — Carbon workbench

- Rectangular nodes, 1px `--line` outlines, `--layer` fills, and concise IBM Plex labels.
- Use blue for the active data flow, green for an approved outcome, yellow for review, red for a risk or rework loop, and purple for a distinct agentic/service layer.
- An optional 24px grid belongs behind a diagram stage, not behind normal copy.
- Use a subtle dashed connector and 1–2 travelling dots only when flow is central to the explanation.

### Style 2 — Lifesphere editorial

- Single `--ink` stroke and paper fill. Vary hierarchy through solid/dashed line, opacity, weight, scale, and space, never extra colours.
- Use rings, ruled rectangles, fine lines, and editorial labels. The diagram should read as a printed plate.
- The enclosing border and caption strip are part of the diagram composition.

### Style 3 — IBM brand-kit

- Build diagrams primarily with `--ink` structural lines over a white `--surface` panel or an `--ice-blue` regional field.
- Use `--brand-blue` for the primary route, active decision, or selected system component. Use `--lavender` only for a consistently labelled secondary category.
- Prefer spatial grouping with ice-blue regions over enclosing every component in a heavy border.
- Small flat vector glyphs and thin circular geometries are allowed if they communicate type or status. They are not decoration.

## Safe motion

Motion should reveal a flow, not decorate a static diagram. Limit a diagram to one motion idea: for example, a dashed path moving or one small dot travelling along a connector.

```css
.flow-edge { fill: none; stroke: var(--accent); stroke-width: 2; stroke-dasharray: 6 6; animation: dash-move 1.6s linear infinite; }
@keyframes dash-move { to { stroke-dashoffset: -24; } }
@media (prefers-reduced-motion: reduce) {
  .flow-edge { animation: none; }
  .motion-packet { display: none; }
}
```

```html
<svg viewBox="0 0 820 240" role="img" aria-labelledby="diagram-title diagram-desc">
  <title id="diagram-title">Evidence moves through a review gate into an approved outcome</title>
  <desc id="diagram-desc">Three rectangular stages joined by a moving dashed line. The final stage is marked approved.</desc>
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="var(--accent)" />
    </marker>
  </defs>
  <path class="flow-edge" d="M 190 120 H 630" marker-end="url(#arrow)" />
  <circle class="motion-packet" r="4" fill="var(--accent)">
    <animateMotion dur="2.6s" repeatCount="indefinite" path="M 190 120 H 630" />
  </circle>
  <!-- nodes use fill="var(--layer)" and stroke="var(--line)" -->
</svg>
```

`animateMotion` is broadly useful for small diagram packets; it must be paired with the reduced-motion CSS above. Do not animate every connector, fade every card, or add continuous background motion.

## Interaction

If a diagram’s nodes are interactive:

- Use actual buttons or links layered beside/over the SVG, or give SVG elements `role="button"`, `tabindex="0"`, an accessible name, Enter/Space handling, and a visible focus state.
- The interaction must expose explanatory content outside the SVG for screen readers and small screens.
- Hover effects cannot be the only way to discover an annotation.
