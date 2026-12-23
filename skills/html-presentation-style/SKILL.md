---
name: html-presentation-style
description: "Create or restyle a self-contained HTML presentation using Surjit's presentation design systems. Use whenever the user asks for an HTML deck, web presentation, interactive presentation, flowing presentation page, slide-like HTML presentation, or asks to apply Style 1 / Carbon workbench, Style 2 / Lifesphere editorial, or Style 3 / IBM brand-kit styling. First obtain or accept the layout type (flowing or slides) and style name (Style 1, Style 2, or Style 3)."
---

# HTML presentation style

Create presentation-quality HTML that is polished in a browser, practical to edit, and faithful to one selected visual system. This skill is for HTML presentations, not `.pptx` files. For PowerPoint work, use `pptx-surjit`.

## Start with two choices

Every use of this skill takes these two inputs:

1. **Layout type**
   - **Flowing** — a vertically scrolling report/presentation. It may use sticky chrome, tabs, accordions, in-page filters, and sections of differing length.
   - **Slides** — a fixed, one-slide-at-a-time 16:9-style deck with keyboard, touch, and visible-button navigation.
2. **Style name**
   - **Style 1 — Carbon workbench** — IBM Carbon-inspired, information-dense, calm, and operational.
   - **Style 2 — Lifesphere editorial** — art-directed editorial plates: warm paper, expressive type, a deliberately constrained single-ink look.
   - **Style 3 — IBM brand-kit** — clean corporate storytelling: white canvas, ice-blue regional washes, vivid IBM-blue markers, and open asymmetric composition.

### Input protocol

If either choice is explicitly given, use it without asking again. Accept concise inputs such as `flowing / style 1`, `slides, Lifesphere`, `Style 3 slides`, `IBM brand kit`, or `Carbon flow`.

If one or both choices are absent, ask **only** for the missing choice(s) before writing or changing the presentation:

> Which presentation treatment should I use? Please choose a layout (**Flowing** or **Slides**) and a style (**Style 1 — Carbon workbench**, **Style 2 — Lifesphere editorial**, or **Style 3 — IBM brand-kit**).

Do not silently select a style when the user has not chosen one. If the user asks for a hybrid, use the chosen style’s visual language and the chosen layout’s runtime; do not combine both visual languages on a page unless they explicitly request an intentional transition.

## Non-negotiable delivery requirements

Every created or materially restyled presentation must:

- be a standalone `.html` file unless the user requests an asset pipeline;
- include responsive desktop, tablet, and phone behavior;
- include a visible **Light theme / Dark theme** button, operating on `document.documentElement.dataset.theme`;
- honour `prefers-reduced-motion` and make no meaning depend on animation;
- use semantic sections, real buttons, and useful `aria-label`/`aria-current` attributes;
- retain a readable source order and keyboard focus treatment;
- use inline SVG for bespoke diagrams rather than generic stock icons;
- avoid external imagery by default. If an image is essential, use an explicit, licensed user-supplied or generated asset;
- leave the result usable without JavaScript where feasible. JavaScript adds navigation and enhancement rather than concealing all content in a flowing layout.

Use Google Fonts only when network access is acceptable. Always give solid system fallbacks. Do not import a UI framework for a single presentation.

## Build workflow

1. Read the user’s content, audience, and required interactions. Identify the narrative: cover, framing, evidence, comparison, recommendation, and close.
2. Confirm or collect the two selection inputs above.
3. Read the matching style reference:
   - Style 1: [references/style-1-carbon-workbench.md](references/style-1-carbon-workbench.md)
   - Style 2: [references/style-2-lifesphere-editorial.md](references/style-2-lifesphere-editorial.md)
   - Style 3: [references/style-3-ibm-brand-kit.md](references/style-3-ibm-brand-kit.md)
4. Read [references/layouts-and-runtime.md](references/layouts-and-runtime.md) for the selected layout. Copy and adapt its runtime rather than inventing partial navigation.
5. Read [references/svg-diagrams.md](references/svg-diagrams.md) before creating an SVG diagram or motion.
6. Keep all tokens at the beginning of the document. Build components from the selected style’s rules only.
7. Perform a QA pass using the checklist below. Fix overflow, contrast, navigation, and theme defects before declaring it complete.

## Style selection rules

| Need | Recommended treatment |
| --- | --- |
| Operating model, data, architecture, controls, technical readout | Flowing + Style 1 |
| Interactive analysis, tabbed workbench, evidence review | Flowing + Style 1 |
| Vision, manifesto, concept paper, personal/cultural story | Slides + Style 2 |
| Minimal high-craft executive narrative | Slides + Style 2 |
| Executive business story, delivery proposition, client-facing capability narrative | Slides + Style 3 |
| Clean corporate overview, roadmap, or lightweight operating model | Flowing or Slides + Style 3 |
| An unusual pairing requested by the user | Honour it; use the selected layout runtime and selected visual language |

## Content and composition rules

- Design for the content before decoration. One dominant idea per slide, or one clear question per flowing section.
- Write headings in sentence case unless Style 2 calls for a short intentional display headline in uppercase.
- Keep copy concise. Do not fill empty space with generic “key takeaways,” stock icon rows, or repeated boilerplate.
- Use 2–6 meaningful metrics, nodes, or cards in a visual group. Give each a clear hierarchy.
- Put explanatory text outside a diagram when it would make a node unreadable.
- Use cards, rules, or frames to structure information, not to create a “dashboard” look by default.
- Do not combine arbitrary gradients, glassmorphism, large shadows, rounded-card SaaS styling, or mixed icon families with either system.

## Theme behavior

Each style reference defines paired theme tokens. Theme switching must:

1. Set `document.documentElement.dataset.theme` to `light` or `dark`.
2. Update the button label to describe the next action (`Dark theme` in light mode; `Light theme` in dark mode).
3. Persist the choice in `localStorage` when it is available.
4. Default to the operating system preference when no saved choice exists.
5. Use CSS variables in HTML and SVG (`fill="var(--ink)"`, `stroke="var(--line)"`) so diagrams switch correctly too.

## QA checklist

### Both layouts

- [ ] The selected style is recognisable throughout, and no second style has leaked in.
- [ ] Light and dark themes are both legible, including SVG text, borders, and states.
- [ ] Theme toggle works and its label is accurate.
- [ ] No horizontal page overflow at 320px, 768px, and desktop width.
- [ ] Headings, labels, and body copy have a clear hierarchy.
- [ ] All controls can be reached by keyboard and have visible focus states.
- [ ] Motion stops or is substantially reduced under `prefers-reduced-motion: reduce`.
- [ ] SVGs have a `viewBox`, useful labels/titles where needed, and remain legible when scaled.

### Flowing layout

- [ ] Sticky header and tab bars do not obscure anchor targets (`scroll-margin-top`).
- [ ] Tab state is clearly indicated and keyboard-operable.
- [ ] Long tables and diagrams scroll within their own region instead of forcing the page wide.
- [ ] Print CSS reveals all important sections and removes UI-only chrome.

### Slide layout

- [ ] One and only one slide is active and exposed to interaction at a time.
- [ ] Previous/next buttons, arrow keys, Page Up/Down, Home/End, and swipe work.
- [ ] The URL hash updates to the current slide and restores it on reload.
- [ ] Copy fits within the slide at 16:9 desktop and remains usable on a narrow viewport.
- [ ] Each slide has a page number and the navigation control exposes progress.

## References

- [Style 1 — Carbon workbench](references/style-1-carbon-workbench.md)
- [Style 2 — Lifesphere editorial](references/style-2-lifesphere-editorial.md)
- [Style 3 — IBM brand-kit](references/style-3-ibm-brand-kit.md)
- [Layouts and runtime](references/layouts-and-runtime.md)
- [SVG diagrams and subtle animation](references/svg-diagrams.md)
