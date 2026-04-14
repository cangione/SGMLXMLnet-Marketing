# SGMLXML.net — Brand Identity Guide

**Developer Network**
*April 2026*

---

## Brand Overview

SGMLXML.net is the Developer Network brand for structured content tools, technologies, and expertise. The brand identity centers on the **rearing horse** mark — a legacy graphic tracing back to the founder's family chemical business, where the horse symbolized the real horsepower behind the product. That spirit of power, reliability, and craftsmanship carries forward into SGMLXML.net.

The commercial domain **sgmlxml.com** is a separate property. **SGMLXML.net** is the primary brand identity.

---

## Color Palette

The brand palette is rooted in a steel blue-to-navy gradient, evoking professionalism, technical depth, and trust.

| Role | Name | Hex | Usage |
|------|------|-----|-------|
| Primary Dark | Dark Navy | `#1A2736` | Deep backgrounds, footers |
| Primary | Brand Navy | `#2D3E54` | Primary brand color, icon background, text |
| Secondary | Steel Blue | `#3A5068` | Gradient top, headers, navbar |
| Tertiary | Light Steel | `#4A6278` | Hover states, secondary elements |
| Accent | Accent Blue | `#5A8AB5` | Links, highlights, CTAs |
| Neutral | Mid Gray | `#6B7D8D` | Subheadings, secondary text |
| Light | Light Gray | `#E8ECF0` | Dividers, subtle backgrounds |
| Base | White | `#FFFFFF` | Backgrounds, icon container |

**Gradient usage:** The primary brand gradient runs top-to-bottom from Steel Blue (`#3A5068`) to Brand Navy (`#2D3E54`). This is used on the icon outer frame, navbar, and hero sections.

---

## The Horse Mark

The rearing horse is the core identity element. It always appears inside a **white rounded-rectangle container**, which itself sits within a navy/steel-blue outer frame. This two-layer structure — colored frame surrounding a white field with the horse — is the fundamental building block of the brand.

**Key principles:**

- The horse always appears within its white container — never floating on its own
- The white container uses generous rounded corners (approximately 20% of the container width)
- The outer colored frame provides contrast and brand color association
- Minimum display size: 16×16 pixels

**Source note:** The current horse graphic is a raster image (96×63px). A professional vector trace is recommended for future scalability. All current assets embed the raster original, which renders cleanly at the sizes provided. Replacing the embedded PNG with vector paths in each SVG would make the entire system fully resolution-independent.

---

## Logo System

### Icon Mark (Square)

The icon mark is the horse in its container, used wherever a compact square identifier is needed.

| Variant | File | Use Case |
|---------|------|----------|
| Color (rounded) | `icon-color-512.svg` | Primary app icon, high-res |
| Color (rounded) | `icon-color-256.svg` | Medium-size icon |
| Color (rounded) | `icon-color-128.svg` | Small icon |
| Black & White | `icon-bw-512.svg` | Print, monochrome contexts |
| White on transparent | `icon-white-transparent-512.svg` | Overlay on dark photos or backgrounds |
| Circle | `icon-circle-512.svg` | Social media avatars, circular placements |

### Horizontal Logo (Primary)

The horizontal logo pairs the icon mark with the wordmark to the right. This is the primary logo format for most applications.

| Variant | File | Use Case |
|---------|------|----------|
| Color on light | `logo-horizontal-color.svg` | Default — websites, documents, slides |
| White on dark | `logo-horizontal-white.svg` | Dark backgrounds, dark-mode contexts |
| Black & White | `logo-horizontal-bw.svg` | Print, fax, single-color reproduction |

### Stacked Logo (Vertical)

The stacked logo places the icon above the wordmark, centered. Use for square-format placements.

| Variant | File | Use Case |
|---------|------|----------|
| Color | `logo-stacked-color.svg` | Square placements, slides, merch |
| White on dark | `logo-stacked-white.svg` | Dark backgrounds |
| Black & White | `logo-stacked-bw.svg` | Print, monochrome |

### Wordmark Only

Text-only versions when the icon has already been established in context.

| Variant | File | Use Case |
|---------|------|----------|
| Color | `wordmark-color.svg` | Inline text reference on light bg |
| White | `wordmark-white.svg` | Inline on dark backgrounds |
| Black | `wordmark-black.svg` | Print, monochrome |

---

## Special-Purpose Assets

### Navigation Bar

| File | Description |
|------|-------------|
| `navbar-banner.svg` | Full-width site header bar matching the current SGMLXML.net website design (800×80) |

### Favicons & App Icons

| File | Size | Purpose |
|------|------|---------|
| `favicon.svg` | 32×32 | Browser tab icon |
| `apple-touch-icon.svg` | 180×180 | iOS home screen |

### Social Media

| File | Size | Purpose |
|------|------|---------|
| `og-image-social.svg` | 1200×630 | Open Graph card for Twitter, LinkedIn, Facebook link previews |

---

## Typography

The wordmark uses a system font stack optimized for cross-platform consistency:

**Primary stack:** `'SF Pro Display', 'Helvetica Neue', 'Segoe UI', Arial, sans-serif`

| Element | Weight | Size | Tracking |
|---------|--------|------|----------|
| Brand name ("SGMLXML.net") | Bold (700) | 38px (logo), 26px (navbar) | -0.5px |
| Tagline ("Developer Network") | Regular (400) | 15px (logo), 12px (navbar) | +2px |

---

## Clear Space & Minimum Size

**Clear space:** Maintain a minimum clear zone around the logo equal to the height of the icon mark on all sides. No other graphic elements, text, or edges should intrude into this zone.

**Minimum sizes:**

| Asset | Minimum Width |
|-------|---------------|
| Horizontal logo | 200px |
| Stacked logo | 120px |
| Icon mark | 32px |
| Favicon | 16px |

---

## Usage Guidelines

### Do

- Use the rounded-square icon as the primary mark
- Maintain the white container around the horse at all times
- Use the color version on light or neutral backgrounds
- Use the white version on navy, dark, or photographic backgrounds
- Use SVG format wherever possible for crisp rendering at any size
- Maintain the aspect ratio — never stretch or compress

### Don't

- Remove the white container from around the horse
- Place the horse directly on a colored or photographic background without its container
- Stretch, skew, rotate, or distort the logo
- Place on busy, patterned, or color-conflicting backgrounds
- Alter the brand colors or substitute new colors
- Add drop shadows, glows, bevels, or other effects
- Use the icon below 16×16px
- Recreate the wordmark in a different typeface

---

## File Inventory

All 19 assets are delivered as SVG files in the accompanying `sgmlxml-brand-assets.zip`:

```
sgmlxml-brand-assets/
├── Icons
│   ├── icon-color-512.svg
│   ├── icon-color-256.svg
│   ├── icon-color-128.svg
│   ├── icon-bw-512.svg
│   ├── icon-white-transparent-512.svg
│   └── icon-circle-512.svg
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
│   ├── apple-touch-icon.svg
│   └── og-image-social.svg
```

---

## Future Recommendations

1. **Vector trace of the horse:** Commission a professional SVG vector trace of the rearing horse from the highest-quality source available. This will allow fully resolution-independent logos at any size, including large-format print, signage, and embroidery.

2. **PNG rasterization:** Once vector paths are in place, generate PNG exports at standard sizes (16, 32, 48, 64, 128, 180, 192, 256, 512, 1024px) for contexts that don't support SVG.

3. **ICO file:** Create a multi-resolution `.ico` file combining 16, 32, and 48px PNGs for legacy browser favicon support.

4. **Brand font licensing:** If a distinctive display typeface is desired beyond the system stack, consider licensing a font that reinforces the technical-yet-approachable character of the brand.

---

*SGMLXML.net Brand Guide · Generated April 2026*
