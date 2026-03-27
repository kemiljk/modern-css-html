# CSS Properties Reference

Modern CSS properties worth knowing. Grouped by category with browser support.

## Layout

### aspect-ratio (95%)
```css
.video { aspect-ratio: 16 / 9; }
```

### inset (93%)
Shorthand for top/right/bottom/left.
```css
.overlay { position: absolute; inset: 0; }
.padded { position: absolute; inset: 1rem; }
```

### gap / row-gap / column-gap (95%+)
Spacing between grid, flex, and multi-column children.
```css
.flex { display: flex; gap: 1rem; }
.grid { display: grid; gap: 1rem 2rem; }
```

### place-items / place-content / place-self (95%)
Shorthand alignment.
```css
.center { display: grid; place-items: center; }
```

### container-type / container-name (93%)
Enable container queries on an element.
```css
.card-wrapper { container-type: inline-size; container-name: card; }
```

### content-visibility (92%)
Skip rendering for off-screen content.
```css
.section { content-visibility: auto; contain-intrinsic-size: auto 500px; }
```

### scrollbar-gutter (90%)
Reserve scrollbar space to prevent layout shift.
```css
body { scrollbar-gutter: stable; }
```

### overscroll-behavior (95%)
Prevent scroll chaining.
```css
.modal { overscroll-behavior: contain; }
```

### scroll-snap-type / scroll-snap-align (96%)
Native scroll snapping.
```css
.scroller { scroll-snap-type: x mandatory; }
.slide { scroll-snap-align: start; }
```

### scroll-behavior (95%)
Smooth scrolling for anchor links and JS.
```css
html { scroll-behavior: smooth; }
```

### scroll-margin / scroll-padding (95%)
Offset for scroll snapping and anchor navigation.
```css
[id] { scroll-margin-top: 5rem; } /* account for sticky header */
.scroller { scroll-padding: 1rem; }
```

### order (96%)
Reorder flex/grid items visually.
```css
.sidebar { order: -1; }
```

## Anchor Positioning (77% — Limited)

### anchor-name
```css
.trigger { anchor-name: --my-anchor; }
```

### position-anchor
```css
.tooltip { position-anchor: --my-anchor; }
```

### position-area
```css
.tooltip { position-area: top; }
```

### position-try-fallbacks
```css
.tooltip { position-try-fallbacks: flip-block, flip-inline; }
```

## Animation

### animation-timeline (80% — Limited)
Link animation to scroll position or element visibility.
```css
.el { animation-timeline: view(); }
.progress { animation-timeline: scroll(root); }
```

### translate / rotate / scale (92%)
Independent transform properties.
```css
.icon { translate: 10px 0; rotate: 45deg; scale: 1.2; }
```

### offset-path / offset-distance / offset-rotate (95%)
Motion path animation.
```css
.el {
  offset-path: path("M 0 0 C 50 -80 150 80 200 0");
  offset-distance: 0%;
  animation: move 3s linear infinite;
}
@keyframes move { to { offset-distance: 100%; } }
```

## Typography

### text-wrap (87%)
Control line wrapping algorithm.
```css
h1 { text-wrap: balance; }
p { text-wrap: pretty; }
```

### text-box / text-box-trim / text-box-edge (79% — Newly Available)
Trim font metric space for optical centering.
```css
.btn { text-box: trim-both cap alphabetic; }
```

### initial-letter (91%)
Drop caps.
```css
p::first-letter { initial-letter: 3; }
```

### line-clamp / -webkit-line-clamp (96%)
Multiline text truncation.
```css
.excerpt { display: -webkit-box; -webkit-line-clamp: 3; line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; }
```

### font-display (96%)
Control font loading behaviour.
```css
@font-face { font-display: swap; }
```

### font-size-adjust (85% — Newly Available)
Match fallback font x-height to primary font.
```css
body { font-size-adjust: 0.5; }
```

## Colour

### accent-color (93%)
Theme form controls without rebuilding them.
```css
:root { accent-color: #7c3aed; }
```

### color-scheme (93%)
Opt into light/dark system defaults.
```css
:root { color-scheme: light dark; }
```

### backdrop-filter (93% — Newly Available)
Graphical effects on the area behind an element.
```css
.glass { backdrop-filter: blur(12px) saturate(180%); }
```

### scrollbar-width / scrollbar-color (75%)
Cross-browser scrollbar styling.
```css
* { scrollbar-width: thin; scrollbar-color: #888 transparent; }
```

## Form

### field-sizing (73% — Limited)
Auto-growing form controls.
```css
textarea { field-sizing: content; min-height: 3lh; }
```

### appearance (95%)
Control native vs custom form control rendering.
```css
select { appearance: base-select; } /* customisable select */
```
