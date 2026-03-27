# CSS At-Rules Reference

Modern at-rules for CSS architecture, scoping, animation, and feature detection.

## @container (93% — Widely Available)
Style elements based on parent container size, not viewport.
```css
.parent { container-type: inline-size; }
@container (width < 400px) { .card { flex-direction: column; } }
```

## @layer (94% — Widely Available)
Organise CSS into priority layers for specificity control.
```css
@layer base, components, utilities;
@layer utilities { .mt-4 { margin-top: 1rem; } }
```

## @property (94% — Newly Available)
Register typed custom properties with initial values. Enables animating gradients and other previously impossible transitions.
```css
@property --hue {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}
```

## @scope (86% — Newly Available)
Limit style reach to a specific subtree. Native alternative to CSS Modules.
```css
@scope (.card) to (.card-content) {
  :scope { border: 1px solid #ddd; }
  h2 { font-size: 1.25rem; }
}
```

## @starting-style (87% — Newly Available)
Define initial styles for entry animations from display: none.
```css
@starting-style {
  dialog[open] { opacity: 0; transform: scale(0.95); }
}
```

## @supports (96% — Widely Available)
Feature detection without JavaScript.
```css
@supports (display: grid) { .layout { display: grid; } }
```

## @view-transition (82% — Limited)
Control native view transitions for page state changes.
```css
@view-transition { navigation: auto; }
```

## @position-try (77% — Limited)
Define fallback positions for anchor-positioned elements.
```css
@position-try --flip-top { top: anchor(top); bottom: auto; }
```

## @counter-style (93% — Newly Available)
Create custom numbering systems for list markers.
```css
@counter-style emoji { system: cyclic; symbols: "🔴" "🟢" "🔵"; suffix: " "; }
```

## @function (67% — Limited, Chrome only)
Define reusable CSS functions with logic and return values.
```css
@function --fluid(--min, --max) { @return clamp(var(--min), ..., var(--max)); }
```

## @font-face (96% — Widely Available)
Load custom fonts. Use `font-display: swap` and variable font ranges.
```css
@font-face {
  font-family: "MyVar";
  src: url("MyVar.woff2");
  font-weight: 100 900;
  font-display: swap;
}
```

## @keyframes (96% — Widely Available)
Define animation steps.
```css
@keyframes fade-in { from { opacity: 0; } to { opacity: 1; } }
```

## @media (96% — Widely Available)
Use modern range syntax.
```css
@media (600px <= width <= 1200px) { /* styles */ }
@media (prefers-reduced-motion: reduce) { * { animation-duration: 0.01ms !important; } }
@media (prefers-color-scheme: dark) { /* dark styles */ }
```

## @page (93% — Newly Available)
Print-specific styles for page margins, size, orientation.
```css
@page { margin: 2cm; size: A4 landscape; }
```
