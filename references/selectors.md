# CSS Selectors Reference

Modern selectors, pseudo-classes, and pseudo-elements.

## Pseudo-classes

### :has() (94% — Newly Available)
Parent/relational selector. Match elements containing specific descendants.
```css
.card:has(img) { grid-template: auto 1fr; }
.form:has(:user-invalid) { border-color: red; }
```

### :is() (96% — Widely Available)
Group selectors, takes highest specificity of its arguments.
```css
.card :is(h1, h2, h3) { margin-bottom: 0.5em; }
```

### :where() (96% — Widely Available)
Group selectors with zero specificity. Ideal for resets.
```css
:where(ul, ol) { margin: 0; padding-inline-start: 1.5rem; }
```

### :focus-visible (95% — Widely Available)
Focus styles only for keyboard navigation, not mouse clicks.
```css
:focus-visible { outline: 2px solid var(--focus-color); }
```

### :user-invalid / :user-valid (87% — Newly Available)
Form validation after user interaction only.
```css
input:user-invalid { border-color: red; }
input:user-valid { border-color: green; }
```

### :popover-open (87% — Newly Available)
Style popovers when visible.
```css
[popover]:popover-open { opacity: 1; transform: scale(1); }
```

### :dir() (87% — Newly Available)
Target elements by text directionality.
```css
:dir(rtl) { text-align: right; }
```

### :autofill (92% — Widely Available)
Style browser-autofilled form fields.
```css
input:autofill { background: transparent; }
```

### CSS Nesting & (86% — Newly Available)
Native nesting without preprocessors.
```css
.nav { & a { color: #888; &:hover { color: #000; } } }
```

## Pseudo-elements

### ::backdrop (95% — Widely Available)
Style area behind dialogs and fullscreen elements.
```css
dialog::backdrop { background: rgb(0 0 0 / 0.5); backdrop-filter: blur(4px); }
```

### ::highlight() (92% — Widely Available)
Style custom text highlights via the Highlight API.
```css
::highlight(search) { background: yellow; color: black; }
```

### ::marker (95% — Widely Available)
Style list item bullets/numbers independently.
```css
li::marker { color: var(--accent); font-weight: bold; }
```

### ::details-content (83% — Newly Available)
Target the expandable content of `<details>`.
```css
::details-content { padding: 1rem; }
```

### ::selection (84% — Limited)
Style user-selected text.
```css
::selection { background: oklch(0.8 0.15 260); color: white; }
```

### ::placeholder (95% — Widely Available)
Style input placeholder text.
```css
::placeholder { color: oklch(0.6 0 0); }
```

### ::picker() (69% — Limited)
Style customisable select dropdown.
```css
select::picker(select) { background: #1a1a2e; border-radius: 12px; }
```

### ::scroll-button() (69% — Limited)
Carousel navigation arrows.
```css
.carousel::scroll-button(right) { content: "→"; }
```

### ::scroll-marker (69% — Limited)
Carousel dot indicators.
```css
.carousel > *::scroll-marker { content: ''; width: 10px; height: 10px; border-radius: 50%; }
```

### View Transition pseudo-elements (91% — Newly Available)
```css
::view-transition-old(root) { animation: fade-out 0.3s; }
::view-transition-new(root) { animation: fade-in 0.3s; }
::view-transition-group(hero) { animation-duration: 0.4s; }
```

### ::target-text (92% — Newly Available)
Style text targeted via URL fragment.
```css
::target-text { background: oklch(0.9 0.1 90); }
```
