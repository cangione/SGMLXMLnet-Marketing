# SGMLXML.net — Brand Identity Guide

**Developer Network**
*v2 — April 2026*

---

## Brand Overview

SGMLXML.net is the Developer Network brand for structured content tools, technologies, and expertise. The brand identity centers on the **rearing horse** — a legacy graphic tracing back to the founder's grandfather's chemical business, where the horse symbolized the real horsepower behind the product. That spirit of power, reliability, and craftsmanship carries forward into SGMLXML.net.

The commercial domain **sgmlxml.com** is a separate property. **SGMLXML.net** is the primary brand identity.

---

## The Horse Mark

The horse has been **vector traced** from the original raster graphic using OpenCV preprocessing and potrace bitmap-to-vector conversion. The result is a fully scalable SVG path that preserves the pen-and-ink character, flowing mane, and powerful rearing pose of the original.

**Rendering treatment:** The horse is rendered at **70% opacity** — a "lightly aged" faded-ink effect that evokes the heritage and history behind the mark. This is not a decorative choice; it's a deliberate nod to the graphic's origins as an ink stamp from a family business.

**Key principles:**

- The horse is a **standalone silhouette** — no container, frame, or background shape required
- Always rendered at **70% opacity** (`opacity="0.7"`) regardless of color or background
- The horse faces left with front legs raised (rearing/rampant heraldic pose)
- Minimum display size: 32px wide
- The standalone vector file `horse-vector-standalone.svg` contains the raw traced path for developer use

---

## Color Palette

The brand palette is rooted in a steel blue-to-navy gradient, evoking professionalism, technical depth, and trust.

| Role | Name | Hex | Usage |
|------|------|-----|-------|
| Primary Dark | Dark Navy | `#1A2736` | Deep backgrounds, footers |
| Primary | Brand Navy | `#2D3E54` | Primary brand color, horse fill, text |
| Secondary | Steel Blue | `#3A5068` | Gradient top, headers, navbar |
| Tertiary | Light Steel | `#4A6278` | Hover states, secondary elements |
| Accent | Accent Blue | `#5A8AB5` | Links, highlights, CTAs |
| Neutral | Mid Gray | `#6B7D8D` | Subheadings, secondary text |
| Light | Light Gray | `#E8ECF0` | Dividers, subtle backgrounds |
| Base | White | `#FFFFFF` | Backgrounds |

**Gradient:** The primary gradient runs top-to-bottom from Steel Blue (`#3A5068`) to Brand Navy (`#2D3E54`). Used on the navbar and hero sections.

---

## Typography

The brand pairs a refined serif display face with a clean sans-serif:

**Display / wordmark:** Cormorant Garamond, 600 weight — an elegant serif with heraldic character that complements the horse mark.

**Body / tagline:** DM Sans, 400 weight — clean, modern, highly legible at small sizes.

**Fallback stack:** `'Cormorant Garamond', Georgia, serif` and `'DM Sans', 'Helvetica Neue', Helvetica, Arial, sans-serif`

| Element | Font | Weight | Size | Tracking |
|---------|------|--------|------|----------|
| Brand name | Cormorant Garamond | 600 | 36px (logo), 24px (navbar) | -0.5px |
| Tagline | DM Sans | 400 | 13px (logo), 10px (navbar) | +3.5px |
| Tagline text | — | — | — | All caps |

---

## Logo System

### Icon Mark (Standalone Horse)

The horse silhouette at 70% opacity, used wherever a compact identifier is needed.

| Variant | File | Use Case |
|---------|------|----------|
| Navy 512px | `icon-navy-512.svg` | Primary icon, high-res |
| Navy 256px | `icon-navy-256.svg` | Medium icon |
| Navy 128px | `icon-navy-128.svg` | Small icon |
| Navy 64px | `icon-navy-64.svg` | UI icon |
| Navy 32px | `icon-navy-32.svg` | Minimum size |
| White 512px | `icon-white-512.svg` | Dark backgrounds, high-res |
| White 256px | `icon-white-256.svg` | Dark backgrounds, medium |
| White 128px | `icon-white-128.svg` | Dark backgrounds, small |
| Black 512px | `icon-black-512.svg` | Monochrome / print |

### Horizontal Logo (Primary)

The horse silhouette paired with the Cormorant Garamond wordmark to the right. This is the primary logo format.

| Variant | File | Use Case |
|---------|------|----------|
| Color on light | `logo-horizontal-color.svg` | Default — website, docs, slides |
| White on dark | `logo-horizontal-white.svg` | Dark backgrounds, dark-mode |
| Black & White | `logo-horizontal-bw.svg` | Print, fax, single-color |

### Stacked Logo (Vertical)

Horse above wordmark, centered. For square-format placements.

| Variant | File | Use Case |
|---------|------|----------|
| Color | `logo-stacked-color.svg` | Square placements, slides |
| White on dark | `logo-stacked-white.svg` | Dark backgrounds |
| Black & White | `logo-stacked-bw.svg` | Print, monochrome |

### Wordmark Only

Text-only versions when the horse has already been established in context.

| Variant | File | Use Case |
|---------|------|----------|
| Color | `wordmark-color.svg` | Light backgrounds |
| White | `wordmark-white.svg` | Dark backgrounds |
| Black | `wordmark-black.svg` | Print, monochrome |

---

## Special-Purpose Assets

| File | Description |
|------|-------------|
| `navbar-banner.svg` | Full-width site header bar (800×72) with gradient background |
| `favicon.svg` | Browser tab icon (32×21) |
| `og-image-social.svg` | Open Graph card for social link previews (1200×630) |
| `horse-vector-standalone.svg` | Raw traced horse path — for developers to embed |

---

## Developer Notes

The horse is a single SVG `<path>` element inside a transform group. To embed it in any context:

```svg
<svg viewBox="0 0 960 630" width="YOUR_WIDTH" height="YOUR_HEIGHT">
  <g transform="translate(0,630) scale(0.1,-0.1)"
     fill="#2d3e54" stroke="none" opacity="0.7">
    <path d="[path data from horse-vector-standalone.svg]"/>
  </g>
</svg>
```

The coordinate system uses potrace's convention: the path data lives in a 9600×6300 space, scaled down by 0.1 and y-flipped via the transform. The `viewBox="0 0 960 630"` gives you a clean coordinate space to work with.

To change the color, change `fill`. To adjust the fade, change `opacity`. The 70% value is the brand standard.

---

## Clear Space & Minimum Size

**Clear space:** Maintain a zone equal to 25% of the horse's width on all sides.

**Minimum sizes:**

| Asset | Minimum Width |
|-------|---------------|
| Horizontal logo | 200px |
| Stacked logo | 120px |
| Horse mark | 32px |

---

## Usage Guidelines

### Do

- Render the horse at 70% opacity — this is the brand standard
- Use navy (`#2d3e54`) on light backgrounds, white on dark
- Pair the horse with the Cormorant Garamond wordmark
- Use SVG format for crisp rendering at all sizes
- Maintain the aspect ratio (960:630)

### Don't

- Render the horse at full 100% opacity in brand contexts
- Place the horse inside a container, frame, or badge shape
- Stretch, skew, rotate, or distort the silhouette
- Place on busy or patterned backgrounds that compete with the detail
- Alter the traced paths — the horse is a direct trace of the family original
- Use below 32px wide — the ink detail becomes illegible
- Recreate the wordmark in a different typeface

---

## File Inventory

22 SVG assets in `sgmlxml-brand-assets-v2.zip`:

```
sgmlxml-brand-assets-v2/
├── Icons
│   ├── icon-navy-512.svg
│   ├── icon-navy-256.svg
│   ├── icon-navy-128.svg
│   ├── icon-navy-64.svg
│   ├── icon-navy-32.svg
│   ├── icon-white-512.svg
│   ├── icon-white-256.svg
│   ├── icon-white-128.svg
│   └── icon-black-512.svg
├── Horizontal Logos
│   ├── logo-horizontal-color.svg
│   ├── logo-horizontal-white.svg
│   └── logo-horizontal-bw.svg
├── Stacked Logos
│   ├── logo-stacked-color.svg
│   ├── logo-stacked-white.svg
│   └── logo-stacked-bw.svg
├── Wordmarks
│   ├── wordmark-color.svg
│   ├── wordmark-white.svg
│   └── wordmark-black.svg
├── Special Purpose
│   ├── navbar-banner.svg
│   ├── favicon.svg
│   ├── og-image-social.svg
│   └── horse-vector-standalone.svg
```

---

*SGMLXML.net Brand Guide v2 · Vector-traced horse at 70% opacity · April 2026*
