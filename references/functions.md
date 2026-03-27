# CSS Functions Reference

Modern CSS functions for calculation, colour, layout, and logic.

## Calculation

### calc() (96% — Widely Available)
Mix units in calculations.
```css
width: calc(100% - 2rem);
```

### clamp() (95% — Widely Available)
Value between min and max bounds. Essential for fluid typography.
```css
font-size: clamp(1rem, 2.5vw, 2rem);
padding: clamp(1rem, 3vw, 3rem);
```

### min() / max() (95% — Widely Available)
```css
width: min(90vw, 1200px);
padding: max(1rem, 2vw);
```

### abs() (82% — Newly Available)
Absolute value.
```css
margin: abs(var(--offset));
```

### pow() / sqrt() / log() / exp() (88% — Newly Available)
Exponential and mathematical functions.
```css
font-size: calc(1rem * pow(1.25, var(--level)));
```

### Trigonometric: sin(), cos(), tan(), asin(), acos(), atan(), atan2() (92% — Widely Available)
Circular layouts and wave animations.
```css
translate: calc(cos(var(--angle)) * 100px) calc(sin(var(--angle)) * 100px);
```

### hypot() (88% — Newly Available)
Hypotenuse / diagonal distance.
```css
--diagonal: hypot(var(--w), var(--h));
```

### round() / mod() / rem() (88% — Newly Available)
Rounding and modular arithmetic.
```css
width: round(nearest, 100%, 50px);
```

## Colour

### color-mix() (89% — Widely Available)
Mix two colours in any colour space.
```css
background: color-mix(in oklch, #3b82f6, #ec4899);
background: color-mix(in oklch, var(--brand) 80%, white);
```

### oklch() / oklab() (90% — Widely Available)
Perceptually uniform colour spaces.
```css
--brand: oklch(0.55 0.2 264);
--brand-light: oklch(0.75 0.2 264);
```

### color() (90% — Widely Available)
Access wide-gamut colour spaces like Display P3.
```css
color: color(display-p3 1 0.2 0.1);
```

### light-dark() (83% — Newly Available)
Return different values based on active colour scheme.
```css
color: light-dark(#111, #eee);
```

### Relative colour syntax (87% — Newly Available)
Derive colours from a base colour.
```css
color: oklch(from var(--brand) calc(l + 0.2) c h);
background: oklch(from var(--bg) l calc(c * 0.5) h);
```

### contrast-color() (6% — Very Limited, Firefox + Safari only)
Automatic WCAG-compliant text colour.
```css
color: contrast-color(var(--bg));
```

## Layout

### anchor() / anchor-size() (77% — Limited)
Position elements relative to anchor targets.
```css
.tooltip {
  top: anchor(--trigger bottom);
  left: anchor(--trigger center);
  width: anchor-size(--trigger width);
}
```

### calc-size() (70% — Limited)
Math on intrinsic sizes like `auto`, enabling height: auto animation.
```css
height: calc-size(auto, size);
```

### ray() (88% — Widely Available)
Define directional motion paths.
```css
offset-path: ray(45deg closest-side);
```

### shape() (Limited — Chrome only)
Complex responsive clip paths.
```css
clip-path: shape(from 0% 50%, curve to 50% 0% with 0% 0%, ...);
```

## Selectors / Counting

### sibling-index() / sibling-count() (Limited — Chrome only)
Dynamic element indexing.
```css
animation-delay: calc(sibling-index() * 80ms);
flex-basis: calc(100% / sibling-count());
```

## Logic (Limited — Chrome only)

### if()
Inline conditional values.
```css
padding: if(media(width >= 768px): 40px; else: 16px);
```

### random()
Per-element random values.
```css
rotate: random(-15deg, 15deg);
```

## Values

### attr() (96% basic, 42% typed — Limited for typed)
Read HTML attributes as CSS values. Basic `content` usage is universal; typed parsing is Chrome-only.
```css
/* Basic (universal) */
content: attr(data-label);

/* Typed (Chrome only) */
width: attr(data-size type(<length>), 100px);
background: attr(data-color type(<color>));
```
