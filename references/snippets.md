# Modern CSS & HTML Snippets Reference

82 old-vs-modern comparisons from modern-css.com. Each entry shows the legacy pattern, the modern replacement, and browser support percentage.

## Table of contents

1. [Layout](#layout)
2. [Animation](#animation)
3. [Typography](#typography)
4. [Colour](#colour)
5. [Selectors](#selectors)
6. [HTML](#html)
7. [Workflow](#workflow)

---

## Layout

### Centering elements (96%)
Old: `position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%)`
Modern: `display: grid; place-items: center`

### Aspect ratios (93%)
Old: `padding-top: 56.25%; position: relative` + absolute child
Modern: `aspect-ratio: 16 / 9`

### Spacing with gap (95%)
Old: `margin-right: 16px` on children + `:last-child { margin-right: 0 }`
Modern: `display: flex; gap: 16px`

### Sticky headers (96%)
Old: JS scroll listener + `getBoundingClientRect` + `.fixed` class
Modern: `position: sticky; top: 0`

### Positioning shorthand — inset (93%)
Old: `top: 0; right: 0; bottom: 0; left: 0`
Modern: `inset: 0`

### Responsive images (96%)
Old: `background-image` + `background-size: cover` + `background-position: center`
Modern: `object-fit: cover; width: 100%; height: 200px`

### Mobile viewport height (93%)
Old: `height: 100vh` (overflows on mobile)
Modern: `height: 100dvh`

### Scroll snapping (96%)
Old: Slick/Swiper JS carousel libraries
Modern: `scroll-snap-type: x mandatory` on container + `scroll-snap-align: start` on children

### Preventing scroll chaining (96%)
Old: JS `wheel` event `preventDefault()` on modal
Modern: `overscroll-behavior: contain`

### Scrollbar layout shift prevention (90%)
Old: `overflow-y: scroll` or `padding-right: 17px`
Modern: `scrollbar-gutter: stable`

### Media query range syntax (94%)
Old: `@media (min-width: 600px) and (max-width: 1200px)`
Modern: `@media (600px <= width <= 1200px)`

### Container queries (93%)
Old: `@media (max-width: 768px)` viewport queries for component layout
Modern: `@container (width < 400px) { .card { flex-direction: column; } }`

### Direction-aware layouts (96%)
Old: `margin-left`, `padding-right`, `[dir="rtl"]` overrides
Modern: `margin-inline-start`, `padding-inline-end`, `border-block-start`

### Named grid areas (96%)
Old: `float: left` or `grid-column: 1 / 3; grid-row: 2`
Modern: `grid-template-areas: "header header" "sidebar main" "footer footer"`

### Subgrid alignment (88%)
Old: Duplicate parent track definitions in child grid
Modern: `grid-template-columns: subgrid`

### Filling available space (90%)
Old: `width: calc(100% - 40px)`
Modern: `width: stretch`

### Auto-growing textarea (73%)
Old: JS `input` event listener setting `scrollHeight`
Modern: `field-sizing: content; min-height: 3lh`

### Scrollbar styling (75%)
Old: `::-webkit-scrollbar` pseudo-elements (WebKit only)
Modern: `scrollbar-width: thin; scrollbar-color: #888 transparent`

### Scaling elements (97%)
Old: `transform: scale(0.5); margin-bottom: -50%`
Modern: `zoom: 0.5`

### Path shapes (85%)
Old: `clip-path: path("M 0 0 L 800 0...")` with px values
Modern: `clip-path: shape(from 0% 0%, line to 100% 0%, curve to 0% 80% via 50% 105%)`

### Tooltip positioning with anchor (77%)
Old: Popper.js / Floating UI computed rects
Modern: `.trigger { anchor-name: --tip; } .tooltip { position-anchor: --tip; top: anchor(bottom); }`

### Carousel navigation (72%)
Old: Swiper.js or Slick carousel
Modern: `.carousel::scroll-button(right) { content: "→"; } .carousel li::scroll-marker { content: ''; }`

### Corner shapes (67%)
Old: Complex `clip-path: polygon(...)` with 20+ points
Modern: `border-radius: 2em; corner-shape: squircle`

### Hover tooltips (86%)
Old: JS mouseenter/mouseleave + focus/blur + positioning
Modern: `<button interestfor="tip">Hover me</button> <div id="tip" popover=hint>Tooltip</div>`

---

## Animation

### Independent transforms (92%)
Old: `transform: translateX(10px) rotate(45deg) scale(1.2)` — change one, rewrite all
Modern: `translate: 10px 0; rotate: 45deg; scale: 1.2` — animate independently

### Entry animations with @starting-style (85%)
Old: `requestAnimationFrame(() => el.classList.add('visible'))`
Modern: `.card { @starting-style { opacity: 0; transform: translateY(10px); } }`

### Animating display: none (85%)
Old: `transitionend` listener + `visibility` + `opacity` + `pointer-events`
Modern: `transition: opacity .2s, overlay .2s; transition-behavior: allow-discrete`

### Scroll-driven animations (78%)
Old: JS IntersectionObserver + style mutations
Modern: `animation-timeline: view(); animation-range: entry`

### Custom easing with linear() (87%)
Old: JS animation library (anime.js, GSAP) for bounce easing
Modern: `transition: transform 1s linear(0, 1.2, 0.9, 1.05, 1)`

### View/page transitions (89%)
Old: Barba.js or React Transition Group
Modern: `document.startViewTransition(() => updateDOM()); .hero { view-transition-name: hero; }`

### Smooth height: auto animations (69%)
Old: JS measuring `scrollHeight`, setting explicit px, then snapping to auto
Modern: `:root { interpolate-size: allow-keywords; } .accordion { height: 0; transition: height .3s; } .accordion.open { height: auto; }`

### Motion path animation (95%)
Old: GSAP motionPath plugin
Modern: `offset-path: path("M 0 0 C 150 -100 300 100 450 0"); offset-distance: 0%;`

### Reduced motion detection (96%)
Old: `window.matchMedia('(prefers-reduced-motion)')` JS check
Modern: `@media (prefers-reduced-motion: reduce) { * { animation-duration: 0.01ms !important; } }`

### Staggered animations (70%)
Old: `li:nth-child(1) { --i: 0; } li:nth-child(2) { --i: 1; }` repeated for every item
Modern: `li { transition-delay: calc(0.1s * (sibling-index() - 1)); }`

### Sticky/snapped element styling (50%)
Old: JS scroll event listener checking position
Modern: `@container scroll-state(stuck: top) { .header { ... } }`

### Random values per element (19% — very limited)
Old: JS setting inline `--r` custom property per element
Modern: `rotate: random(-15deg, 15deg); animation-delay: random(0s, 1s)`

### Responsive clip paths (96%)
Old: `clip-path: path('M0 200 L100 0...')` with fixed px
Modern: `clip-path: shape(from 0% 100%, ...)`

---

## Typography

### Balanced headlines (87%)
Old: Manual `<br>` or Balance-Text.js
Modern: `text-wrap: balance`

### Fluid typography (95%)
Old: Multiple `@media` breakpoints stepping font-size
Modern: `font-size: clamp(1rem, 2.5vw, 2rem)`

### Font loading (96%)
Old: Default invisible text until font loads (FOIT)
Modern: `font-display: swap` in `@font-face`

### Variable fonts (96%)
Old: Separate `@font-face` per weight (4+ files)
Modern: Single file with `font-weight: 100 900`

### Drop caps (91%)
Old: `::first-letter { float: left; font-size: 3em; line-height: 1; }`
Modern: `::first-letter { initial-letter: 3; }`

### Multiline text truncation (96%)
Old: JS slicing text by character count + appending "..."
Modern: `display: -webkit-box; -webkit-line-clamp: 3; line-clamp: 3`

### Vertical text centering (79%)
Old: Uneven `padding-top` / `padding-bottom` tweaks
Modern: `text-box: trim-both cap alphabetic`

---

## Colour

### Perceptually uniform colours (90%)
Old: Hand-picked hex per shade (`--brand: #4f46e5; --brand-light: #818cf8`)
Modern: `oklch(0.55 0.2 264)` — only L changes for light/dark variants, same perceived hue

### Colour mixing (89%)
Old: Sass `mix($blue, $pink, 60%)`
Modern: `color-mix(in oklch, #3b82f6, #ec4899)`

### Relative colour syntax / tints & shades (87%)
Old: Sass `lighten()` / `darken()` or hardcoded hex
Modern: `oklch(from var(--brand) calc(l + 0.2) c h)`

### Dark mode colours (83%)
Old: Duplicated `@media (prefers-color-scheme: dark) { color: #eee; }`
Modern: `color: light-dark(#111, #eee); color-scheme: light dark`

### Dark mode defaults (93%)
Old: Separate dark mode rules for inputs, selects, textareas
Modern: `color-scheme: light dark` on `:root`

### Form control theming (93%)
Old: `appearance: none` + 20+ lines of custom styling
Modern: `accent-color: #7c3aed`

### Frosted glass (96%)
Old: `::before` pseudo-element with `background-image` + `filter: blur(12px)` + `z-index: -1`
Modern: `backdrop-filter: blur(12px); background: rgba(255,255,255,.1)`

### Vivid P3 colours (90%)
Old: `rgb(200, 80, 50)` — sRGB only, washed on wide-gamut displays
Modern: `oklch(0.7 0.25 29)` or `color(display-p3 1 0.2 0.1)`

### Readable text contrast (6% — very limited, Firefox + Safari only)
Old: Manually hardcoding `color: white` or `color: black` per background
Modern: `color: contrast-color(var(--bg))`

---

## Selectors

### Parent selection with :has() (94%)
Old: JS `el.closest('.parent').classList.add(...)`
Modern: `.card:has(img) { grid-template: auto 1fr; }`

### Grouping selectors (96%)
Old: `.card h1, .card h2, .card h3, .card h4 { ... }`
Modern: `.card :is(h1, h2, h3, h4) { ... }`

### Low-specificity resets (96%)
Old: `.reset ul, .reset ol { ... }` with unwanted specificity
Modern: `:where(ul, ol) { margin: 0; padding-inline-start: 1.5rem; }`

### Focus styles (95%)
Old: `:focus { outline: 2px solid blue; }` — triggers on mouse click too
Modern: `:focus-visible { outline: 2px solid var(--focus-color); }`

### Form validation (85%)
Old: JS blur + `.touched` class + `:invalid`
Modern: `input:user-invalid { border-color: red; } input:user-valid { border-color: green; }`

### Specificity control (95%)
Old: Increasingly specific selectors + `!important`
Modern: `@layer base, components, utilities; @layer utilities { .mt-4 { margin-top: 1rem; } }`

### Scoped styles (84%)
Old: BEM naming (`.card__title`) or CSS Modules
Modern: `@scope (.card) { .title { font-size: 1.25rem; } }`

### Text highlighting (93%)
Old: `el.innerHTML.replace(/term/g, '<mark>$&</mark>')`
Modern: `::highlight(search) { background: yellow; }` with CSS Highlight API

### Scroll spy (48% — limited)
Old: IntersectionObserver JS (15+ lines)
Modern: `nav a:target-current { color: var(--accent); }`

---

## HTML

### Modal dialogs (96%)
Old: `.overlay { position: fixed; z-index: 999; }` + JS open/close/ESC/focus-trap
Modern: `<dialog>` element with `::backdrop` styling

### Modal commands (72%)
Old: `<button onclick="document.querySelector('#dlg').showModal()">Open</button>`
Modern: `<button commandfor="dlg" command="show-modal">Open</button>`

### Dialog light dismiss (69%)
Old: JS click listener checking backdrop bounds
Modern: `<dialog closedby="any">Click outside to close</dialog>`

### Accordions (96%)
Old: JS toggle class + aria on click
Modern: `<details><summary>Title</summary>Content</details>`

### Exclusive accordions (85%)
Old: JS close-all-others logic
Modern: `<details name="faq">...</details>` — browser closes others in same group

### Dropdown menus (86%)
Old: JS class toggling + click-outside + ESC + aria
Modern: `<button popovertarget="menu"> + <div id="menu" popover>`

### Autocomplete (96%)
Old: Typeahead.js or Awesomplete
Modern: `<input list="browsers" /> <datalist id="browsers"><option>Chrome</option></datalist>`

### Live form output (96%)
Old: JS `input` event listener writing to display element
Modern: `<output for="vol">50</output>`

### Lazy loading images (95%)
Old: IntersectionObserver JS
Modern: `<img src="photo.jpg" loading="lazy" />`

### Mobile keyboard hints (96%)
Old: JS user-agent sniffing + type swapping
Modern: `<input inputmode="numeric" enterkeyhint="search" />`

### Customisable selects (96%)
Old: Select2 or Choices.js rebuilding entire DOM
Modern: `select, select ::picker(select) { appearance: base-select; }`

---

## Workflow

### CSS nesting (91%)
Old: Sass/Less compiler required
Modern: `.nav { & a { color: #888; } }` in plain CSS

### Custom properties (96%)
Old: Sass `$primary: #7c3aed` — compiles to static value
Modern: `:root { --primary: #7c3aed; } .btn { background: var(--primary); }`

### Typed custom properties (92%)
Old: `--hue` as untyped string, no animation
Modern: `@property --hue { syntax: "<angle>"; inherits: false; initial-value: 0deg; }`

### Feature detection (96%)
Old: Modernizr JS or `CSS.supports()` call
Modern: `@supports (display: grid) { .layout { display: grid; } }`

### Lazy rendering (93%)
Old: IntersectionObserver JS for off-screen elements
Modern: `content-visibility: auto; contain-intrinsic-size: auto 500px`

### CSS functions (67% — Chrome only currently)
Old: Sass `@function fluid($min, $max) { @return clamp(...); }`
Modern: `@function --fluid(--min, --max) { @return clamp(...); }`

### CSS if() (35% — Chrome only currently)
Old: JS class toggling for conditional styles
Modern: `.btn { background: if(style(--variant: primary): blue; else: gray); }`

### Range style queries (88%)
Old: Multiple `@container style(--p: 51%) {}` blocks
Modern: `@container style(--progress > 50%) { .bar { ... } }`

### Typed attr() values (42% — Chrome only currently)
Old: JS reading dataset and setting style
Modern: `.bar { width: attr(data-pct type(<percentage>)); }`
