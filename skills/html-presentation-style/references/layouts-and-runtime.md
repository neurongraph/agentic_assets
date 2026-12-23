# Layouts and runtime

Use the selected style’s tokens and type rules with one of these layout implementations. Do not use the slide runtime for a flowing page or hide flowing content behind JavaScript.

## Flowing layout

### Structure

```html
<header class="shell">
  <strong>Presentation title</strong>
  <span class="shell-context">Short contextual descriptor</span>
  <div class="shell-actions">
    <button class="shell-button" type="button" data-theme-toggle>Dark theme</button>
    <button class="shell-button" type="button" onclick="window.print()">Print / PDF</button>
  </div>
</header>
<nav class="section-tabs" aria-label="Presentation sections">
  <a href="#context">Context</a>
  <a href="#approach">Approach</a>
  <a href="#recommendation">Recommendation</a>
</nav>
<main>
  <section id="context"><!-- content remains visible without JS --></section>
  <section id="approach"><!-- content --></section>
  <section id="recommendation"><!-- content --></section>
</main>
```

### Required behavior

- Use real anchor links for high-level navigation. The current link may be enhanced using `IntersectionObserver`, but never replace anchors with div click handlers.
- Make the shell and tabs sticky only if their combined height remains manageable on small screens.
- Add `scroll-margin-top: 116px` to sections if both bars are sticky.
- Tables and wide diagrams go inside `overflow-x: auto` wrappers. Do not set an arbitrary global `min-width` that breaks phones.
- If you include local, in-section tabs, use buttons with `aria-selected`, `role="tablist"`, and connected tab panels. Keep one default panel visible before JavaScript runs.

### Print rule

```css
@media print {
  @page { margin: 10mm; }
  .shell, .section-tabs, .no-print { display: none !important; }
  main { max-width: none; padding: 0; }
  section { break-after: page; }
}
```

## Slide layout

### Structure

Keep each slide as a semantic section. The deck runtime adds `.active`, URL hash support, keyboard support, button state, and swipe support.

```html
<main class="deck" aria-label="Presentation">
  <div class="stage">
    <section class="slide active" aria-roledescription="slide" aria-label="Slide 1: Cover">
      <div class="slide-frame">...</div>
      <div class="page-number"></div>
    </section>
    <section class="slide" aria-roledescription="slide" aria-label="Slide 2: The context">...</section>
  </div>
</main>
<div class="deck-controls no-print" aria-label="Slide controls">
  <button type="button" data-prev aria-label="Previous slide">←</button>
  <span data-progress aria-live="polite"></span>
  <button type="button" data-next aria-label="Next slide">→</button>
  <button type="button" data-theme-toggle>Dark theme</button>
</div>
```

### Base slide CSS

Use the selected style’s colours and type on top of this structural layer.

```css
.deck { position: fixed; inset: 0; display: grid; place-items: center; }
.stage { position: relative; width: 100vw; height: 100vh; overflow: hidden; }
.slide { position: absolute; inset: 0; opacity: 0; pointer-events: none; transition: opacity 280ms ease; }
.slide.active { opacity: 1; pointer-events: auto; }
.slide-frame { position: absolute; inset: clamp(56px, 6vh, 110px) clamp(56px, 5vw, 110px); }
.deck-controls { position: fixed; right: clamp(16px, 2vw, 32px); top: clamp(12px, 2vh, 24px); z-index: 20; display: flex; gap: 6px; align-items: center; }
@media (prefers-reduced-motion: reduce) { .slide { transition: none; } }
@media (max-width: 700px) {
  .slide { overflow-y: auto; }
  .slide-frame { inset: 72px 24px 68px; min-height: calc(100vh - 140px); }
}
@media print { .deck { position: static; display: block; } .stage { height: auto; overflow: visible; } .slide { position: relative; opacity: 1; pointer-events: auto; min-height: 100vh; break-after: page; } .deck-controls { display: none; } }
```

### Required deck runtime

Place this after the deck markup. It assumes `.slide`, `[data-prev]`, `[data-next]`, `[data-progress]`, and `.page-number` exist.

```html
<script>
(() => {
  const slides = [...document.querySelectorAll('.slide')];
  const prev = document.querySelector('[data-prev]');
  const next = document.querySelector('[data-next]');
  const progress = document.querySelector('[data-progress]');
  if (!slides.length) return;
  let current = 0;
  const total = slides.length;

  function show(index, updateHash = true) {
    current = Math.max(0, Math.min(total - 1, index));
    slides.forEach((slide, i) => {
      const active = i === current;
      slide.classList.toggle('active', active);
      slide.setAttribute('aria-hidden', String(!active));
    });
    prev.disabled = current === 0;
    next.disabled = current === total - 1;
    progress.textContent = `${current + 1} / ${total}`;
    if (updateHash) history.replaceState(null, '', `#${current + 1}`);
  }

  slides.forEach((slide, i) => {
    const page = slide.querySelector('.page-number');
    if (page) page.textContent = `${String(i + 1).padStart(2, '0')} / ${String(total).padStart(2, '0')}`;
  });
  prev.addEventListener('click', () => show(current - 1));
  next.addEventListener('click', () => show(current + 1));
  document.addEventListener('keydown', (event) => {
    if (/INPUT|TEXTAREA|SELECT/.test(event.target.tagName)) return;
    if (['ArrowRight', 'PageDown', ' '].includes(event.key)) { event.preventDefault(); show(current + 1); }
    if (['ArrowLeft', 'PageUp'].includes(event.key)) { event.preventDefault(); show(current - 1); }
    if (event.key === 'Home') { event.preventDefault(); show(0); }
    if (event.key === 'End') { event.preventDefault(); show(total - 1); }
  });
  let startX = null;
  document.addEventListener('touchstart', event => { startX = event.touches[0].clientX; }, { passive: true });
  document.addEventListener('touchend', event => {
    if (startX === null) return;
    const change = event.changedTouches[0].clientX - startX;
    if (Math.abs(change) > 40) show(current + (change < 0 ? 1 : -1));
    startX = null;
  }, { passive: true });
  const requested = Number.parseInt(location.hash.slice(1), 10);
  show(Number.isInteger(requested) && requested >= 1 && requested <= total ? requested - 1 : 0, false);
  window.addEventListener('hashchange', () => {
    const target = Number.parseInt(location.hash.slice(1), 10);
    if (Number.isInteger(target) && target >= 1 && target <= total) show(target - 1, false);
  });
})();
</script>
```

## Shared theme runtime

Use this for either layout. It defaults to system preference and persists an explicit selection without failing in restrictive browser contexts.

```html
<script>
(() => {
  const root = document.documentElement;
  const button = document.querySelector('[data-theme-toggle]');
  const stored = (() => { try { return localStorage.getItem('presentation-theme'); } catch { return null; } })();
  const preferred = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
  function setTheme(theme) {
    root.dataset.theme = theme;
    if (button) button.textContent = theme === 'dark' ? 'Light theme' : 'Dark theme';
    try { localStorage.setItem('presentation-theme', theme); } catch {}
  }
  setTheme(stored === 'dark' || stored === 'light' ? stored : preferred);
  button?.addEventListener('click', () => setTheme(root.dataset.theme === 'dark' ? 'light' : 'dark'));
})();
</script>
```
