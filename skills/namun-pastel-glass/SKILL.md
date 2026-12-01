---
name: namun-pastel-glass
description: "Reverse-engineered from all 15 pages and full CSS of the Namun pastel glassmorphic editorial web design (45-degree iridescent light/dark backdrop, shadowless rgba(255,255,255,0.3)/blur(5px) frosted cards with crisp 1px #ffffff borders, Plus Jakarta Sans + Jost typography, #c5a4f8 lavender accents, and 4 full-site page archetypes: Home Variants, Long-Form Prose/Media Detail, Archive/Profile/7-Widget Sidebar, and Utility/Forms/Overlays). Use when styling airy modern web apps, multi-page editorial platforms, showcase hubs, or SaaS tools to share the exact visual and structural DNA of Namun."
metadata:
  author: xinmiti
  version: "0.2.0"
  source_url: https://demo.mobanwang.com/mb/lo202601/202601086/html/index.html
  origin_theme: Namun Modern Blog & Magazine HTML Theme
  repo_url: https://github.com/xinmiti/ui-skills/tree/main/skills/namun-pastel-glass
  install_cmd: npx skills add xinmiti/ui-skills --skill namun-pastel-glass
---

# Namun — Soft Pastel Glassmorphic Editorial Design System (`v0.2.0`)

This skill distills the full-site **Visual Tokens (皮相)** and **4-Archetype Multi-Page Spatial Grammar (骨相)** reverse-engineered from all 15 HTML templates (`index`, `personal`, `freebies`, `post-classic`, `post-wide`, `post-full`, `post-gallery`, `post-video`, `post-audio`, `category`, `author`, `contact`, `404`, `style-guide`, `privacy-policy`) and complete stylesheets (`app.css` + `croothemes-toolkit.css`) of Namun.

---

## 1. Visual Tokens (皮相参数)

### 1.1 Iridescent 45° Fixed Backdrop & Theme Modes
- **Light Mode (`body::before`, `position: fixed; inset: 0; z-index: -1`)**:
  `linear-gradient(45deg, #e6fbff 0%, #f3e6ff 25%, #e7ebff 50%, #f3e6ff 75%, #e6fbff 100%)`
- **Dark Mode (`body.dark-mode::before`, toggled via `.style-switcher-light` / `.style-switcher-dark`, theme state persisted client-side)**:
  `linear-gradient(45deg, #39999f 0%, #7947b1 25%, #4878b1 50%, #7947b1 75%, #39999f 100%)` (base body `color: #ffffff`)
- Page wrappers stay `background: transparent` so the pastel aura shines continuously behind every frosted surface.

### 1.2 Shadowless Frosted Glass Surfaces & Controls
- **Primary Frosted Surface (`.bg-blur-white` for navbar, cards, widgets, footer, pagination)**:
  - Light: `background-color: rgba(255, 255, 255, 0.3); backdrop-filter: blur(5px); border: 1px solid #ffffff; box-shadow: none;`
  - Dark (`body.dark-mode`): `background-color: rgba(255, 255, 255, 0.05);` with `.border-white { border-color: rgba(255, 255, 255, 0.1) !important; }` and control/divider borders (`.mobile-navbar`, `.menu-toggle`, `.dropdown-menu`, `.dropdown-menu::before`, `.form-control`, `.header-default.clone`, `footer .footer-widgets`, `hr`, `blockquote`, `.table`, `--bs-accordion-border-color`) set to `rgba(255, 255, 255, 0.1)`.
- **Sticky Scroll Header Clone (`.header-default.clone`, active when `body.down`)**:
  - Light: `background-color: rgba(255, 255, 255, 0.5); backdrop-filter: blur(20px); border-bottom: 1px solid #ffffff;`
  - Dark: `background-color: rgba(255, 255, 255, 0.05); border-color: rgba(255, 255, 255, 0.1);`
- **Floating Hero Overlay & Wide Cover Meta (Critical Hero Dark-Mode Exception)**:
  - `.post-featured-lg .post-details`: `background-color: rgba(255, 255, 255, 0.7); backdrop-filter: blur(5px); border: 1px solid #ffffff;`
  - `.post-wide .overlay-post`: `linear-gradient(0deg, white 0%, rgba(255, 255, 255, 0) 100%)` bottom fade under `.post-wide-meta`.
  - **Dark-Mode Ink Lock**: Under `body.dark-mode`, `.post-featured-lg .post-details` and `.post-wide-meta` retain light glass / white fade contrast and **force dark ink** (`#333333` `.post-title`, `#444444` author `.name`, `#999999` meta) instead of inverting to white.
- **Overlays, Dropdowns & Prose Surfaces**:
  - `.dropdown-menu`: `rgba(255, 255, 255, 0.3)` outer shell (`min-width: 200px; padding: 12px 10px; border: 1px solid #fff; border-radius: 5px`) + inner `::before` panel (`inset: 10px; background: rgba(255, 255, 255, 0.8); border: 1px solid #fff; border-radius: 5px; z-index: -1;`). Dark mode uses `rgba(0, 0, 0, 0.1)`.
  - `.search-popup`: `rgba(255, 255, 255, 0.3)` + `backdrop-filter: blur(50px)` (dark: `rgba(0, 0, 0, 0.2)` + white `.btn-close`).
  - `.mobile-navbar` (`width: 300px`): `rgba(255, 255, 255, 0.5)` + `backdrop-filter: blur(20px); border-right: 1px solid #fff` (dark: `rgba(0, 0, 0, 0.2)` + `rgba(255, 255, 255, 0.1)` border).
  - `blockquote`, `.table`, `.accordion`: `rgba(255, 255, 255, 0.2)` base; `.table-striped` odd rows & active `.accordion` use `rgba(255, 255, 255, 0.5)`.
- **Inputs & Form Controls (`.form-control`)**:
  - Light: `background-color: rgba(255, 255, 255, 0.5); border: 1px solid #ffffff; border-radius: 5px; padding: 8.5px 20px; font-size: 14px; color: #999999; box-shadow: none;`
  - Focus: switches border to `#c5a4f8` with zero drop shadow.
  - Dark: `background-color: rgba(255, 255, 255, 0.1); color: #ffffff; border-color: rgba(255, 255, 255, 0.1);` with `#ffffff` `::placeholder`.

### 1.3 Typography Pairing, Full Scale & Metrics
- **Headings (`h1`–`h6`, `.post-title`, `.section-title`, `.widget-title`)**: `"Plus Jakarta Sans", "PingFang SC", sans-serif` (`font-weight: 600`; `#333333` light / `#ffffff` dark). Exception: Freebies `.cta h1` uses `"Jost"` (`font-weight: 400`, `48px` desktop / `36px` `<=576px`).
- **Body, Nav, Buttons & Meta**: `"Jost", "PingFang SC", sans-serif` (`font-weight: 400`; body `#777777`, nav/author `#666666`, meta `#999999` light; dark `#ffffff` links/controls, `rgba(255, 255, 255, 0.7)` `.text-gray` / footer / captions).
- **Complete Type & Size Scale**:
  - UI Body: `16px / 1.5`
  - Long-Form Prose (`.post-single .content`): `17px / 1.7` (`p { margin-bottom: 20px; }`)
  - `h1–h6` Scale: `h1: 36px` · `h2: 28px` · `h3: 24px` · `h4: 20px` · `h5: 18px` · `h6: 16px` (prose margin `40px 0 20px 0`)
  - Display / Page Titles: `404` `.fs-60` `60px` · `.cta h1` `48px` · `.page-header h1.section-title` & `.post-single .post-title` `28px` (`20px` `<=767px`)
  - Section & Widget Underlines (`.section-title::after`, `.widget-title::after`): `30px × 1px` `#c5a4f8` (`display: block; margin-top: 20px`)
  - Card Titles: `.post-grid` / `.post-list` `18px` · `.post-sm` `15px`
  - Nav & Dropdown Items: `15px` (`16px` `.mobile-navbar .vertical-menu`)
  - Buttons, Inputs, Tags, Breadcrumb, Author Subline: `14px` (`.btn` `--bs-btn-padding-x: 30px; --bs-btn-padding-y: 9.5px`)
  - Meta & Captions: `13px` (`2×2px` `#aaaaaa` square separators) · Badges & Counters: `12px`
  - `.post-sm .thumb`: `75×75px` (`1px solid #fff`, `8px` radius). `Trending` uses plain `.post.post-sm` (no counters); `Most Popular` uses `.post.post-sm.counter` (`counter-increment: namun-counter`) showing **`1, 2, 3`** (`top: -5px; left: -5px; padding: 0 6px; border: 1px solid #fff; border-radius: 4px; background: #c5a4f8`).
  - Toolkit Scales (`croothemes-toolkit.css`): 19-step `10..100` spacing (`5px` steps, e.g., `.mt-30`, `.mt-40`, `.p-20`, `.py-100`), `.br-{0..50}`, `.fs-{1..80}`.

### 1.4 Pastel Accents, Radii & Responsive Breakpoints
- **Primary CTA / Active Accent**: `#c5a4f8` (text `#ffffff`, `border: 0`)
- **Category Hues**: Purple `#c5a4f8` · Blue `#a2b9fc` · Green `#97d7a1` · Pink `#fca2bd` · Orange `#fea98e`
- **Radii**: `8px` (`.rounded-3`) cards, navbar, footer, media frames · `5px` buttons, inputs, badges, `.tags`, `.dropdown-menu`, `blockquote`, Slick arrows · `4px` (`.rounded-1`) `.pagination .page-link` & counter badges · `3px` `.social-icons-square`/`.social-icons-text` icons & `.play-time` · `50%` avatars (`40px`, `62px`, `98.77px`, `.post-author.inline` `25px`).
- **Breakpoints**:
  - `>= 1400px`: `.container-xl` `max-width: 1164px` (`1140px` inner)
  - `< 992px`: Navbar collapses to `.menu-toggle` (`37×37px`) + `300px` `.mobile-navbar` drawer
  - `<= 767px`: `.search-popup .search-content` `width: 100%; px: 20px`; footer dividers removed; `.post-featured-lg` `height: 450px` (`.post-details` `400px`); `.post-single .post-title` `20px`
  - `<= 576px`: `.post-featured-lg` `height: 435px` (`.post-details` `calc(100% - 20px)`, `left/bottom: 10px`, `p: 10px`, `.post-title: 20px`); `.post-list .thumb` `100%` width; `.post-wide-meta` `position: relative; margin-bottom: 20px`; `.slick-arrows-absolute` hidden; `.go-top-wrap` `right: 20px; bottom: 40px`; `.cta h1` `36px`
  - `<= 425px`: `.post-featured-lg` `height: 280px` · `<= 320px`: `height: 240px`

---

## 2. Spatial & Layout Grammar (骨相结构 — 4 Multi-Page Archetypes)

Global shell across all pages: centered `1164px` floating canvas (`mt-30`/`mt-40` rhythm), `72px` (`min-height: 70px`) frosted navbar (`logo` + `Home`/`Features`/`Categories`/`Podcast`/`Contact` + moon/search/`#subscribe`), and `footer.mt-40` 3-column `.footer-widgets` (`Most Recent`, `Lifestyle`, `Quick Links` divided by `1px solid #fff`) + `.footer-copyright` & `.social-icons-simple`.

### 2.1 Home Variants (`index.html`, `personal.html`, `freebies.html`)
- **`index.html` (Magazine)**: Asymmetric `8:4` hero split (`.post-featured-lg` Slick slider + `.post-details` + `.slick-arrows-absolute` on left; `Trending` plain `.post-sm` stack on right) → `3-column` `.post-grid` (`Editor's Pick` / `Latest Posts` with filter tabs + inline Slick steppers) → `8:4` lower feed (`.post-list` horizontal media cards + `.sticky-sidebar`).
- **`personal.html`**: Full-width `1098×520px` `.post-featured-lg` slider → `8:4` split with `2-column` `.post-grid` on left and single-author `Emily Smith` widget (instead of `About Us`) on right.
- **`freebies.html`**: Centered `.cta` hero (`max-width: 650px`, `48px` Jost `h1` + `20px` `.fs-20` lead) → full-width `3-column` `.row.g-3 > .col-sm-6.col-md-4` (`12` cards), NO sidebar and NO pagination.

### 2.2 Long-Form Detail & Media Pages (`post-classic`, `post-wide`, `post-full`, `post-gallery`, `post-video`, `post-audio`)
- **No Breadcrumb on Post Detail**: None of the 6 detail templates render `.breadcrumb`.
- **`post-classic.html` (`8:4` Baseline)**: `.col-lg-8` `.post-single` (`.category-badge` → `28px` `h1.post-title` → `40×40px` author + `.post-meta` → `~1.37:1` `.overflow-hidden.rounded-3.border.border-white` cover → `.content.mt-4` prose → `.post-tags`) + `.col-lg-4 .sticky-sidebar`. Below `.post-single`: Share bar (`.social-icons-square.lg` `30×30px` + `.permalink-input` `30px` + `.copy-button`), Prev/Next `.col-sm-6` `.post-sm` cards (`75×75px` thumb, Next reversed via `.text-end.pr-10`), Author Bio card (`98.77×98.77px` avatar + `.social-icons-text`), nested `.comments` (`64×62px` avatars, `ul.children` `padding-left: 80px; margin-top: 30px`), and `#comment-form` (`textarea[rows=4]` `103px` + Email/Website `col-md-6` + Name `col-md-12` + `button#submit`).
- **`post-wide.html`**: Hoists header + cover image out of `.col-lg-8` into full-width `1140×562px` `.post-single` above `.row.g-3`; cover sits under `.overlay-post` white bottom-fade with `.post-wide-meta` (`position: absolute; bottom/left/right: 20px; z-index: 1`).
- **`post-full.html`**: Sidebarless `1140px` `.post-full .post-single`, centering header, media, and prose inside `.content-wrapper` (`max-width: 715px; margin: 0 auto`).
- **Media Variants**: `post-gallery.html` swaps static cover for Slick gallery (`30×30px` `#c5a4f8` arrows + `10×10px` dots); `post-video.html` uses `.videoWrapper` (`16:9` `padding-bottom: 56.25%`); `post-audio.html` uses `.audioWrapper` (`width: 100%` `232px` iframe).
- **Prose Grammar (`.post-single .content`)**: `17px / 1.7`, `p` `mb: 20px`, `h1–h6` `margin: 40px 0 20px`, `circle` lists (distinct from sidebar `.styled-list`), `figure` + `14px` `#999` `figcaption`, `blockquote` (`rgba(255,255,255,0.2)`, `1px #fff`, `❝`/`❞`, `cite` with `20×1px` `#c5a4f8` rule), `hr`, `.table` (`20%`/`50%` striping).

### 2.3 Archive & Profile Pages (`category.html`, `author.html`, `.post-grid` vs `.post-list`, 7-Widget Sidebar, `.pagination`)
- **`category.html`**: Transparent `section.mt-30.page-header` (`h1.section-title` `28px` + `--bs-breadcrumb-divider: '—'` `ol.breadcrumb`; NO frosted card or count badge) → `8:4` with `2-col` `.post-grid` (`327×240px` `4:3` media + optional `.play-button`/`.play-time`) + `.pagination` (`35×35px` `.page-link.rounded-1`) + `.sticky-sidebar`.
- **`author.html`**: Omits `.page-header`; opens `.col-lg-8` with frosted Author Profile card (`98.77×98.77px` circular avatar + `h4.fs-18` + `span.fs-14.text-gray` + bio + `.social-icons-text`) above `2-col` `.post-grid` + `.pagination`.
- **`.post-list` (Horizontal Feed on `index.html`)**: `255×210px` fixed left `.thumb` + right `.details` starting with `.post-author.inline` (`25×25px` avatar + `14px` name + `10×1px` `#aaa` rule) → `18px` title → excerpt → `.post-meta`.
- **`.sticky-sidebar` (`position: sticky; top: 20px`, `mb: 20px` per `.widget`)**: (1) Search (`.input-group`), (2) Author Bio (`62×62px`) OR About Us (4 overlapping `margin-left: -15px` avatars), (3) Most Popular (`3×` `.post-sm.counter` `1, 2, 3`), (4) Sponsored Ad (borderless un-frosted image), (5) Topics (`ul.styled-list` with `17×17px` `#c5a4f8` chevron circles + right `(N)` counts), (6) Meet Authors (Slick single-slide carousel + `10×10px` dots), (7) Tag Clouds (`.tags` pills).

### 2.4 Utility Pages & Interactive Overlays (`contact.html`, `404.html`, `style-guide.html`, `privacy-policy.html`, Overlays)
- **`contact.html`**: `.page-header` → `8:4` with `Talk with Us` (`#contact-form`: Name/Email `col-md-6`, Subject `col-md-12`, `textarea[rows=4]`, `w-100` primary submit) on left + `About Us` overlapping-avatar widget on right.
- **`404.html`**: No `.page-header`; centered frosted `.not-found.py-100.px-20` with `.fs-60` (`60px`) `"Oops!"`, `max-width: 404px` `.search-form-404`, and `Home` CTA button.
- **`style-guide.html` & `privacy-policy.html`**: `.page-header` → full-width `1140px` frosted card showcasing typography/grid/tables/accordions or legal sections (`h4.mt-40.mb-20`, `strong` `#333`, `circle` lists).
- **Interactive Overlays**: Multi-level hover `.dropdown-menu` (double-layer `0.3` outer + `0.8` `::before` inner, nested flyout `left: calc(100% + 15px); top: -18px`), `.search-popup` (`blur(50px)` `400px` centered `"Press ESC to close"`), `300px` `.mobile-navbar` slide-in drawer (`translateX(-350px) -> 0` + `.vertical-menu` rotating `gg-chevron-down-o.switch`), and `.go-top-wrap` (`40×40px` `#c5a4f8` progress SVG ring).

---

## 3. Hierarchy & Anti-Slop Red Lines

- **Shadowless Elevation**: Never add `box-shadow` drop shadows to cards, dropdowns, inputs, or buttons (`box-shadow: none`); separate depth strictly via glass translucency (`0.3` / `0.5` / `0.7` / `0.8`) and `1px solid #ffffff` (`rgba(255,255,255,0.1)` in dark mode) edges.
- **Hero Dark-Mode Ink Lock**: Never invert `.post-featured-lg .post-details` or `.post-wide-meta` text to white in dark mode; keep `#333` title + `#444` author over `.7` frosted light glass or `.overlay-post` white fade.
- **No Gray Border Soup or Edge-to-Edge Admin Sidebars**: Never use opaque slate borders over the gradient, and keep the centered `1164px` floating canvas rather than edge-to-edge sidebars.
- **No Hallucinated Chrome or Prose-List Confusion**: Never add `.breadcrumb` on post detail pages, frosted boxes around `.page-header`, masonry archive grids, or unverified sidebar widgets (no newsletter box or Instagram grid exists in Namun). Keep `circle` bullets for article prose and `.styled-list` chevrons strictly for sidebar Topics.

---

## 4. Signature Micro-Interactions

1. **Diagonal Light Shimmer (`skew(30deg)`)**: `.btn` and `.category-badge` sweep a `rgba(255,255,255,0.2)` / `0.3` sheen across `::before` on hover.
2. **Left-to-Right `1px` Title Underline Sweep**: `.post-title a` grows a `background-size: 0 100% -> 100% 100%` underline over `0.3s ease-in-out`.
3. **Frame-Contained Thumbnail Zoom**: `.post .thumb img` scales smoothly (`scale(1.05)`) inside `overflow: hidden` `1px #fff` frames.
4. **Hover Nudge & Flyout Lift**: `.dropdown-item` and `.styled-list li a` shift `margin-left: 5px` + `#c5a4f8` on hover, while `.dropdown-menu` rises `translateY(10px) -> 0`.

Consult [references/components.md](references/components.md) for copy-paste CSS recipes and [references/page-templates.md](references/page-templates.md) for all 4 page-archetype HTML skeletons.
