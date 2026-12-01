---
name: namun-pastel-glass
description: Reverse-engineered from the Namun pastel glassmorphic editorial web design (45-degree iridescent backdrop, shadowless rgba white frosted cards with crisp 1px #ffffff borders, Plus Jakarta Sans + Jost typography, #c5a4f8 lavender accents, and 8:4 hero + 3-column editorial gallery grammar). Use when styling airy modern web apps, showcase platforms, or SaaS tools to share the exact visual DNA of Namun.
metadata:
  author: xinmiti
  source_url: https://demo.mobanwang.com/mb/lo202601/202601086/html/index.html
  origin_theme: Namun Modern Blog & Magazine HTML Theme
  repo_url: https://github.com/xinmiti/ui-skills/tree/main/skills/namun-pastel-glass
  install_cmd: npx skills add xinmiti/ui-skills --skill namun-pastel-glass
---

# Namun — Soft Pastel Glassmorphic Editorial Design System

This skill distills the full **Visual Tokens (皮相)** and **Spatial & Structural Grammar (骨相)** of the Namun template so any web application—from editorial blogs to developer tools and SaaS sandboxes—feels as though it was designed by the same hand.

---

## 1. Visual Tokens (皮相参数)

### 1.1 Iridescent 45° Fixed Backdrop
- **Light Mode Backdrop** (`position: fixed; inset: 0; z-index: -1`):
  `linear-gradient(45deg, #e6fbff 0%, #f3e6ff 25%, #e7ebff 50%, #f3e6ff 75%, #e6fbff 100%)`
- **Dark Mode Backdrop** (toggled via crescent moon button):
  `linear-gradient(45deg, #39999f 0%, #7947b1 25%, #4878b1 50%, #7947b1 75%, #39999f 100%)`
- Main page wrapper remains `background: transparent` so the pastel aura shines continuously behind every frosted card.

### 1.2 Shadowless Frosted Glass Surfaces
- **Primary Frosted Surface** (`.namun-glass` for navbar, cards, footer):
  - Light: `background: rgba(255, 255, 255, 0.34); backdrop-filter: blur(8px); border: 1px solid #ffffff; box-shadow: none;`
  - Dark: `background: rgba(255, 255, 255, 0.08); backdrop-filter: blur(10px); border: 1px solid rgba(255, 255, 255, 0.16); box-shadow: none;`
- **Floating Hero Overlay Card** (`.namun-glass-overlay`):
  - Light: `background: rgba(255, 255, 255, 0.76); backdrop-filter: blur(8px); border: 1px solid #ffffff;`
  - Dark: `background: rgba(24, 20, 44, 0.76); backdrop-filter: blur(10px); border: 1px solid rgba(255, 255, 255, 0.18);`
- **Inputs & Form Controls**:
  - `background: rgba(255, 255, 255, 0.55); border: 1px solid #ffffff; border-radius: 5px; box-shadow: none;`
  - Focus state switches border to `#c5a4f8` with zero heavy ring.

### 1.3 Typography Pairing & Scale
- **Headings (`h1`–`h6`, Card Titles)**: `"Plus Jakarta Sans", "PingFang SC", sans-serif` (`font-weight: 600`, color `#333333` in light mode / `#ffffff` in dark mode).
- **Body, Navigation, Buttons & Meta**: `"Jost", "PingFang SC", sans-serif` (`font-weight: 400`, body `#777777`, nav/author `#666666`, meta `#999999` in light mode).
- **Scale**:
  - Brand / Hero Title: `22px`–`26px` (`font-weight: 600`)
  - Section Heading: `22px` (`font-weight: 600`) with a `30px × 1.5px` `#c5a4f8` underline bar `12px`–`20px` below
  - Card Heading: `18px` (`font-weight: 600`)
  - Nav Links & Body: `15px`–`16px` (`font-weight: 400`)
  - Buttons, Inputs & Tags: `14px`
  - Badges & Captions: `12px`–`13px`

### 1.4 Pastel Accent & Radius Palette
- **Primary CTA / Active Accent**: `#c5a4f8` (text `#ffffff`, `border: 0`)
- **Complementary Category Hues**: Purple `#c5a4f8` · Blue `#a2b9fc` · Green `#97d7a1` · Pink `#fca2bd` · Orange `#fea98e`
- **Radii**: `8px` (`0.5rem`) on outer glass containers, navbar, cards, and media frames; `5px` on buttons, inputs, badges, and tag pills; `50%` on author avatars.

---

## 2. Spatial & Layout Grammar (骨相结构)

1. **Centered Floating Canvas (`max-width: 1164px`, `margin-top: 30px`)**:
   Surround the entire layout with wide luminous pastel breathing room. Never clamp panels edge-to-edge across `100vw`.
2. **Floating `72px` Frosted Top Navbar (`padding: 0 20px`)**:
   - Left: Rounded square `#c5a4f8` monogram + lowercase brand wordmark (`name.`).
   - Center: Spacious text navigation links (`padding: 0 15px`) directly on glass—never wrapped inside opaque gray boxes.
   - Right: Moon dark-mode switcher + `#c5a4f8` primary action button.
3. **Asymmetric `8 : 4` Hero Split (`margin-top: 30px`, `gap: 24px`)**:
   - Left (`8 cols`, `p: 20px`): Large white-framed showcase stage containing a floating `.namun-glass-overlay` details panel and twin `32×32px` `#c5a4f8` square `←` / `→` stepper buttons.
   - Right (`4 cols`, `p: 20px`): Compact `Trending` / Ranked list featuring `56×56px` rounded `1px #fff` thumbnails with top-left `#c5a4f8` counter badges (`0`, `1`, `2`...).
4. **`3-Column` Frosted Editorial Gallery (`margin-top: 40px`, `gap: 24px`)**:
   - Section title with `#c5a4f8` underline bar on left, filter links and twin `#c5a4f8` prev/next buttons on right.
   - Each card (`p: 20px`) includes: circular `1px #fff` author header → `1px #fff` framed preview media with floating top-left pastel category badge → `18px` title → `13px` muted metadata footer.

---

## 3. Hierarchy & Anti-Slop Red Lines

- **Shadowless Elevation**: Never add `box-shadow` drop shadows to cards or buttons; separate layers strictly through glass translucency and crisp `1px solid #ffffff` edges.
- **No Edge-to-Edge Admin Sidebars**: Replace full-height fixed utility sidebars with the centered `1164px` floating `8:4` + `3-column` magazine rhythm.
- **No Gray Border Soup**: Never use `#e2e8f0` or `#d1d5db` card borders over the gradient; use `#ffffff` hairlines in light mode.
- **Signature Micro-Interactions**:
  - Diagonal white light-shimmer (`skew(30deg)`) sweeping across `.namun-btn` and `.namun-badge` on hover.
  - Smooth left-to-right `1px` underline growth on card titles (`background-size: 0 100%` → `100% 100%`).
  - Gentle `scale(1.05)` thumbnail zoom inside `overflow: hidden` frames.

For copy-paste component blueprints, consult [references/components.md](references/components.md).
