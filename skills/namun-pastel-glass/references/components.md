# Namun Reference Components (`v0.2.0`)

Verified directly against Namun's full `app.css` and `croothemes-toolkit.css` across all 15 HTML templates.

---

## 1. Fixed 45° Backdrop, Dark Mode & Frosted Glass Surfaces

```css
/* Light mode fixed iridescent backdrop */
body::before,
.namun-backdrop {
  content: "";
  position: fixed;
  inset: 0;
  z-index: -1;
  background: linear-gradient(
    45deg,
    #e6fbff 0%,
    #f3e6ff 25%,
    #e7ebff 50%,
    #f3e6ff 75%,
    #e6fbff 100%
  );
}

/* Primary frosted container (.bg-blur-white + .border.border-white.rounded-3) */
.bg-blur-white,
.namun-glass {
  background-color: rgba(255, 255, 255, 0.3);
  -webkit-backdrop-filter: blur(5px);
  backdrop-filter: blur(5px);
  border: 1px solid #ffffff;
  border-radius: 8px; /* Bootstrap --bs-border-radius-lg: 0.5rem */
  box-shadow: none;
}

/* Sticky scroll clone header (shown when body has .down) */
.header-default.clone {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background-color: rgba(255, 255, 255, 0.5);
  border-bottom: solid 1px #ffffff;
  -webkit-backdrop-filter: blur(20px);
  backdrop-filter: blur(20px);
  transform: translateY(-100%);
  transition: transform 0.3s ease;
  z-index: 4;
}
body.down .header-default.clone {
  transform: translateY(0);
}

/* Hero floating card & wide-cover fade */
.post-featured-lg .post-details,
.namun-glass-overlay {
  background-color: rgba(255, 255, 255, 0.7);
  -webkit-backdrop-filter: blur(5px);
  backdrop-filter: blur(5px);
  border: 1px solid #ffffff;
  border-radius: 8px;
}

.post-wide .overlay-post {
  position: absolute;
  inset: 0;
  background: linear-gradient(0deg, #ffffff 0%, rgba(255, 255, 255, 0) 100%);
}

.post-wide-meta {
  position: absolute;
  bottom: 20px;
  left: 20px;
  right: 20px;
  z-index: 1;
}
```

### Real Dark Mode (`body.dark-mode`) + Critical Hero Ink Exception

```css
body.dark-mode {
  color: #ffffff;
}
body.dark-mode::before {
  background: linear-gradient(
    45deg,
    #39999f 0%,
    #7947b1 25%,
    #4878b1 50%,
    #7947b1 75%,
    #39999f 100%
  );
}

body.dark-mode .bg-blur-white,
body.dark-mode .header-default.clone {
  background-color: rgba(255, 255, 255, 0.05);
}

body.dark-mode .border-white {
  border-color: rgba(255, 255, 255, 0.1) !important;
}

body.dark-mode footer .footer-widgets::after,
body.dark-mode footer .footer-widgets > .row > div,
body.dark-mode .mobile-navbar,
body.dark-mode .menu-toggle,
body.dark-mode .dropdown-menu::before,
body.dark-mode .dropdown-menu,
body.dark-mode .form-control,
body.dark-mode .header-default.clone,
body.dark-mode hr.white,
body.dark-mode hr,
body.dark-mode blockquote,
body.dark-mode .table {
  border-color: rgba(255, 255, 255, 0.1);
}

body.dark-mode .form-control {
  background-color: rgba(255, 255, 255, 0.1);
  color: #ffffff;
}
body.dark-mode .form-control::placeholder {
  color: #ffffff;
}

body.dark-mode .search-popup,
body.dark-mode .mobile-navbar {
  background: rgba(0, 0, 0, 0.2);
}

body.dark-mode .dropdown-menu,
body.dark-mode .dropdown-menu::before {
  background-color: rgba(0, 0, 0, 0.1);
}

body.dark-mode .text-gray,
body.dark-mode footer .footer-copyright,
body.dark-mode .figure-caption {
  color: rgba(255, 255, 255, 0.7);
}

/* CRITICAL EXCEPTION: Hero overlay & wide cover meta stay dark ink in dark mode */
body.dark-mode .post-featured-lg .post-title a,
body.dark-mode .post-wide-meta .post-title {
  color: #333333;
}
body.dark-mode .post-featured-lg .post-author .author-details .name,
body.dark-mode .post-wide-meta .post-author .author-details .name {
  color: #444444;
}
body.dark-mode .post-featured-lg .post-author .author-details span,
body.dark-mode .post-wide-meta .post-author .author-details span,
body.dark-mode .post-wide-meta .post-meta {
  color: #999999;
}
```

### Toolkit Utility Scales (`croothemes-toolkit.css`)

Namun pairs `app.css` with `croothemes-toolkit.css` (601 rules):
- **Spacing**: `.m-*`, `.mt-*`, `.mb-*`, `.ml-*`, `.mr-*`, `.mx-*`, `.my-*` and `.p-*`, `.pt-*`, `.pb-*`, `.pl-*`, `.pr-*`, `.px-*`, `.py-*` for `10..100` in `5px` steps (e.g., `.mt-20`, `.mt-30`, `.mt-40`, `.p-20`, `.px-20`, `.py-30`, `.py-100`).
- **Radii**: `.br-{0..50}`, `.br-tl-{0..50}`, `.br-tr-{0..50}`, `.br-bl-{0..50}`, `.br-br-{0..50}` (`0px..50px`).
- **Font Sizes**: `.fs-{1..80}` (`1px..80px`, e.g., `.fs-14`, `.fs-18`, `.fs-20`, `.fs-60`).

---

## 2. Navbar, Double-Layer Dropdowns, Search Overlay & Mobile Drawer

```css
.navbar {
  min-height: 70px; /* renders ~72px with 1px border */
  padding: 0 20px;
}

/* Double-layer frosted dropdown */
.dropdown-menu {
  position: relative;
  min-width: 200px;
  padding: 12px 10px;
  margin-top: 5px;
  background-color: rgba(255, 255, 255, 0.3);
  border: solid 1px #ffffff;
  border-radius: 5px;
  transform: translateY(10px);
  transition: transform 0.3s ease, opacity 0.3s ease;
}
.dropdown-menu::before {
  content: "";
  position: absolute;
  inset: 10px;
  background-color: rgba(255, 255, 255, 0.8);
  border: 1px solid #ffffff;
  border-radius: 5px;
  z-index: -1;
}
.nav-item:hover > .dropdown-menu {
  transform: translateY(0);
}
.dropdown .dropdown-menu .dropdown-menu {
  left: calc(100% + 15px);
  top: -18px;
}
.dropdown-item {
  padding: 6px 10px;
  font-size: 15px;
  color: #666666;
  transition: all 0.2s ease-in-out;
}
.dropdown-item:hover {
  margin-left: 5px;
  color: #c5a4f8;
  background: transparent;
}

/* Full-screen search overlay */
.search-popup {
  position: fixed;
  inset: 0;
  background: rgba(255, 255, 255, 0.3);
  -webkit-backdrop-filter: blur(50px);
  backdrop-filter: blur(50px);
  z-index: 6;
  opacity: 0;
  visibility: hidden;
  transition: all 0.3s ease;
}
.search-popup.visible {
  opacity: 1;
  visibility: visible;
}
.search-popup .search-content {
  width: 400px;
}

/* Mobile menu button (< 992px) & 300px slide-in drawer */
.menu-toggle {
  width: 37px;
  height: 37px;
  background-color: rgba(255, 255, 255, 0.3);
  border: 1px solid #ffffff;
  border-radius: 50px;
  padding: 6px 10px;
}
.menu-toggle span {
  display: block;
  width: 15px;
  height: 1px;
  background-color: #c5a4f8;
}
.mobile-navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 300px;
  height: 100%;
  background: rgba(255, 255, 255, 0.5);
  -webkit-backdrop-filter: blur(20px);
  backdrop-filter: blur(20px);
  border-right: solid 1px #ffffff;
  transform: translateX(-350px);
  transition: transform 0.3s ease;
  z-index: 1000;
}
.mobile-navbar.open {
  transform: translateX(0);
}
.mobile-navbar .vertical-menu li {
  padding: 6px 0;
}
.mobile-navbar .vertical-menu li a {
  font-size: 16px;
  color: #666666;
}
.mobile-navbar .vertical-menu li.active > a {
  color: #c5a4f8;
}
.mobile-navbar .vertical-menu .submenu {
  padding: 6px 20px 0;
}
.mobile-navbar .vertical-menu .switch {
  transition: transform 0.2s ease;
}
.mobile-navbar .vertical-menu .switch.rotated {
  transform: rotate(180deg);
}
```

---

## 3. Buttons, Category Badges, Tags, Play Overlays & Social Icons

```css
.btn {
  --bs-btn-padding-x: 30px;
  --bs-btn-padding-y: 9.5px;
  position: relative;
  overflow: hidden;
  border-radius: 5px;
  font-family: "Jost", "PingFang SC", sans-serif;
  font-size: 14px;
  font-weight: 400;
  box-shadow: none;
}
.btn-primary {
  background-color: #c5a4f8;
  color: #ffffff;
  border: 0;
}

/* Shimmer sweep on buttons & badges */
.btn::before,
.category-badge::before,
.namun-btn::before,
.namun-badge::before {
  content: "";
  position: absolute;
  top: 0;
  left: -130%;
  width: 120%;
  height: 100%;
  background: rgba(255, 255, 255, 0.24);
  transform: skew(30deg);
  transition: transform 0.3s cubic-bezier(0.4, 0.5, 0.5, 0.8);
}
.btn:hover::before,
.category-badge:hover::before,
.namun-btn:hover::before,
.namun-badge:hover::before {
  transform: translate3d(100%, 0, 0);
}

.category-badge {
  position: relative;
  overflow: hidden;
  display: inline-block;
  padding: 4px 10px;
  border-radius: 5px;
  font-size: 12px;
  color: #ffffff;
}
.category-badge.purple { background-color: #c5a4f8; }
.category-badge.blue   { background-color: #a2b9fc; }
.category-badge.green  { background-color: #97d7a1; }
.category-badge.pink   { background-color: #fca2bd; }
.category-badge.orange { background-color: #fea98e; }

/* Tags */
.tags {
  display: inline-block;
  font-size: 14px;
  border: solid 1px #c5a4f8;
  border-radius: 5px;
  padding: 2px 10px;
  margin-bottom: 5px;
  color: inherit;
  transition: all 0.2s ease;
}
.tags:hover {
  color: #ffffff;
  background-color: #c5a4f8;
}

/* Social icon variants */
.social-icons-square.lg li a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  border-radius: 3px;
  background-color: #c5a4f8;
  color: #ffffff;
  font-size: 12px;
}
.social-icons-text li:not(:last-child) {
  margin-right: 1rem;
}
.social-icons-text li a i {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  border-radius: 3px;
  background-color: #c5a4f8;
  color: #ffffff;
  font-size: 12px;
}
.social-icons-text li a span {
  font-size: 14px;
  color: #c5a4f8;
  margin-left: 10px;
}

/* Video / Audio card thumb overlays */
.play-button {
  background-color: rgba(255, 255, 255, 0.7);
  -webkit-backdrop-filter: blur(5px);
  backdrop-filter: blur(5px);
  padding: 13px;
  border-radius: 50%;
}
.play-time {
  font-size: 12px;
  color: #ffffff;
  background-color: rgba(0, 0, 0, 0.4);
  border-radius: 3px;
  padding: 0 5px;
  bottom: 15px;
  left: 15px;
}
```

---

## 4. Form Controls, Permalink Copy Bar, Tables & Accordions

```css
.form-control {
  background-color: rgba(255, 255, 255, 0.5);
  border: 1px solid #ffffff;
  border-radius: 5px;
  padding: 8.5px 20px;
  font-size: 14px;
  color: #999999;
  box-shadow: none;
}
.form-control:focus {
  border-color: #c5a4f8;
  box-shadow: none;
  background-color: rgba(255, 255, 255, 0.65);
}

/* Permalink input + 30x30 copy icon button in share bar */
.permalink-input {
  height: 30px;
  padding: 0.25rem 0.5rem;
  font-size: 12px;
}
.copy-button {
  width: 30px;
  height: 30px;
  padding: 0;
  background-color: #c5a4f8;
  color: #ffffff;
  border: 0;
  border-radius: 5px;
}

/* Style Guide & Prose Table + Accordion */
.table {
  --bs-table-bg: rgb(255 255 255 / 20%);
  --bs-table-striped-bg: rgb(255 255 255 / 50%);
  --bs-table-color: #444444;
  border: solid 1px #ffffff;
}
.accordion {
  --bs-accordion-bg: rgb(255 255 255 / 20%);
  --bs-accordion-active-bg: rgb(255 255 255 / 50%);
  --bs-accordion-active-color: #000000;
  --bs-accordion-border-color: #ffffff;
}
.accordion-button {
  font-size: 14px;
  font-weight: 600;
}
.accordion-button:not(.collapsed) {
  color: #c5a4f8;
}
```

---

## 5. Headings, Title Sweep, Inline Author, Post Meta & Breadcrumb

```css
/* Section & Widget underline bar: exact 30x1px, margin-top 20px */
.section-title::after,
.widget .widget-title::after,
.namun-section-heading::after {
  content: "";
  display: block;
  width: 30px;
  height: 1px;
  background-color: #c5a4f8;
  margin-top: 20px;
}

/* Left-to-right title underline sweep */
.post-title a,
.namun-link-sweep {
  background-image: linear-gradient(transparent calc(100% - 1px), currentColor 1px);
  background-repeat: no-repeat;
  background-size: 0 100%;
  transition: background-size 0.3s ease-in-out;
}
.post:hover .post-title a,
.post-title a:hover,
.namun-card:hover .namun-link-sweep {
  background-size: 100% 100%;
}

/* Inline author (used inside .post-list horizontal cards) */
.post-author.inline .author-thumb {
  width: 27px;
  height: 27px;
}
.post-author.inline .author-thumb img {
  width: 25px;
  height: 25px;
}
.post-author.inline .name {
  font-size: 14px;
  color: #666666;
}
.post-author.inline span::before {
  content: "";
  display: inline-block;
  width: 10px;
  height: 1px;
  background-color: #aaaaaa;
  vertical-align: middle;
  margin: 0 8px;
}

/* Post meta 2x2px square separators */
.post-meta {
  font-size: 13px;
  color: #999999;
}
.post-meta li:not(:last-child)::after {
  content: "";
  display: inline-block;
  width: 2px;
  height: 2px;
  background-color: #aaaaaa;
  margin: 0 10px;
  vertical-align: middle;
}

/* Transparent Archive/Utility Page Header & Breadcrumb (divider: '—') */
.page-header {
  background: transparent;
  border: 0;
}
.page-header h1.section-title {
  font-size: 28px;
}
.breadcrumb {
  font-size: 14px;
  margin-bottom: 20px;
}
.breadcrumb .breadcrumb-item a {
  color: #777777;
}
.breadcrumb .breadcrumb-item a:hover,
.breadcrumb .breadcrumb-item.active {
  color: #c5a4f8;
}
```

---

## 6. Post Card Variants, Media Embeds, Long-Form Prose & Slick Controls

```css
/* Compact 75x75px sidebar/prev-next post rows & Most Popular counters (1, 2, 3) */
.post-sm .thumb {
  width: 75px;
  height: 75px;
  flex: 0 0 75px;
  border-radius: 8px;
  border: 1px solid #ffffff;
  overflow: hidden;
}
.post-sm .post-title {
  font-size: 15px;
}
.post-sm.counter {
  position: relative;
  counter-increment: namun-counter;
}
.post-sm.counter::before {
  content: counter(namun-counter);
  position: absolute;
  top: -5px;
  left: -5px;
  z-index: 1;
  background-color: #c5a4f8;
  color: #ffffff;
  border: 1px solid #ffffff;
  border-radius: 4px;
  font-size: 12px;
  padding: 0 6px;
}

/* Horizontal media card (.post-list) */
.post-list {
  margin-bottom: 20px;
}
.post-list .thumb {
  min-width: 255px;
  max-width: 255px;
  min-height: 210px;
  max-height: 210px;
  overflow: hidden;
}

/* Centered reader measure (post-full.html) & 16:9 Video / Audio embeds */
.content-wrapper {
  max-width: 715px;
  margin-left: auto;
  margin-right: auto;
}
.videoWrapper {
  position: relative;
  padding-bottom: 56.25%;
  padding-top: 0;
  height: 0;
}
.videoWrapper iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}
.audioWrapper iframe {
  width: 100%;
}

/* Long-form prose scale inside .post-single .content */
.post-single .post-title {
  font-size: 28px;
}
.post-single .content {
  font-size: 17px;
  line-height: 1.7;
}
.post-single .content p {
  margin-bottom: 20px;
}
.post-single .content h1 { font-size: 36px; margin: 40px 0 20px; }
.post-single .content h2 { font-size: 28px; margin: 40px 0 20px; }
.post-single .content h3 { font-size: 24px; margin: 40px 0 20px; }
.post-single .content h4 { font-size: 20px; margin: 40px 0 20px; }
.post-single .content h5 { font-size: 18px; margin: 40px 0 20px; }
.post-single .content h6 { font-size: 16px; margin: 40px 0 20px; }
.post-single .content ul {
  list-style-type: circle;
}
.post-single .content a {
  color: #c5a4f8;
}
.post-single .content a:hover {
  color: #333333;
}
body.dark-mode .post-single .content a:hover {
  color: #ffffff;
}

.figure-caption {
  font-size: 14px;
  margin-top: 10px;
  color: #999999;
}

blockquote.blockquote {
  margin: 0 0 1rem;
  border: 1px solid #ffffff;
  background: rgba(255, 255, 255, 0.2);
  padding: 10px 20px;
  border-radius: 5px;
}
blockquote p {
  color: #333333;
}
blockquote p::before { content: "❝"; margin-right: 10px; }
blockquote p::after  { content: "❞"; margin-left: 10px; }
blockquote cite {
  font-size: 15px;
}
blockquote cite::before {
  content: "";
  display: inline-block;
  width: 20px;
  height: 1px;
  background: #c5a4f8;
  vertical-align: middle;
  margin-right: 10px;
}

/* Slick arrows (30x30px) & dots (10x10px) */
.slick-prev,
.slick-next,
.slick-prev-inline,
.slick-next-inline {
  width: 30px;
  height: 30px;
  background-color: #c5a4f8;
  border: 0;
  border-radius: 5px;
}
.slick-arrows-absolute {
  position: absolute;
  left: 70px;
  bottom: 70px;
}
.slick-dots li,
.slick-dots li button {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}
.slick-dots li button {
  border: solid 1px #c5a4f8;
  background-color: transparent;
}
.slick-dots li.slick-active button,
.slick-dots li button:hover {
  background-color: #c5a4f8;
}
```

---

## 7. Sidebar Widgets, Overlapping Avatars, Comments & Pagination

```css
.sticky-sidebar {
  position: sticky;
  top: 20px;
}
.widget {
  margin-bottom: 20px;
}

/* About Us overlapping avatars */
.about-author-thumbs a {
  margin-left: -15px;
}
.about-author-thumbs a:first-child {
  margin-left: 0;
}

/* Topics widget styled list (distinct from article prose circle lists) */
.widget ul.styled-list li {
  position: relative;
  margin-bottom: 10px;
  padding-left: 26px;
}
.widget ul.styled-list li::before {
  content: "\f054";
  font-family: "Font Awesome 6 Free";
  font-weight: 900;
  font-size: 7px;
  line-height: 17px;
  text-align: center;
  color: #ffffff;
  background-color: #c5a4f8;
  width: 17px;
  height: 17px;
  border-radius: 50%;
  position: absolute;
  left: 0;
  top: 3px;
}
.widget ul.styled-list li a {
  color: #666666;
  transition: all 0.2s ease-in-out;
}
.widget ul.styled-list li a:hover {
  margin-left: 5px;
  color: #c5a4f8;
}

/* Pagination (35x35px frosted squares) */
.pagination .page-item {
  margin: 0 5px;
}
.pagination .page-item .page-link {
  width: 35px;
  height: 35px;
  line-height: 35px;
  padding: 0;
  font-size: 14px;
  color: #444444;
  text-align: center;
}
.pagination .page-item.active .page-link,
.pagination .page-item .page-link:hover {
  background-color: #c5a4f8;
  border-color: #c5a4f8 !important;
  color: #ffffff;
}

/* Nested Comments (80px .children indent) */
ul.comments li.comment {
  margin-bottom: 30px;
}
ul.comments li.comment:last-child {
  margin-bottom: 0;
}
ul.comments li.comment .thumb {
  flex: 0 0 auto;
}
ul.comments ul.children {
  padding-left: 80px;
  margin: 30px 0 0;
}

/* Back-to-top circular progress ring */
.go-top-wrap {
  position: fixed;
  right: 50px;
  bottom: 50px;
  width: 40px;
  height: 40px;
  border-radius: 50px;
  box-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.1);
  z-index: 10000;
}
.go-top-wrap svg.progress-circle path {
  stroke: #c5a4f8;
  stroke-width: 4;
}
```

---

## 8. Complete Responsive Breakpoints (`app.css`)

```css
@media (min-width: 1400px) {
  .container,
  .container-lg,
  .container-md,
  .container-sm,
  .container-xl,
  .container-xxl {
    max-width: 1164px;
  }
}

@media only screen and (max-width: 767px) {
  .search-popup .search-content {
    padding-left: 20px;
    padding-right: 20px;
    width: 100%;
  }
  footer .footer-widgets > .row > div {
    border-right: 0;
  }
  .post-featured-lg {
    height: 450px;
  }
  .post-featured-lg .post-details {
    width: 400px;
  }
  .post-single .post-title {
    font-size: 20px;
  }
}

@media only screen and (max-width: 576px) {
  .post-featured-lg {
    height: 435px;
  }
  .post-featured-lg .post-details {
    width: calc(100% - 20px);
    left: 10px;
    bottom: 10px;
    padding: 10px !important;
  }
  .post-featured-lg .post-title {
    font-size: 20px;
  }
  .post-list .thumb {
    max-height: 100%;
    min-height: auto;
    min-width: 100%;
  }
  .post-wide-meta {
    position: relative;
    bottom: 0;
    left: 0;
    right: 0;
    margin-bottom: 20px;
  }
  .slick-arrows-absolute {
    display: none;
  }
  .go-top-wrap {
    right: 20px;
    bottom: 40px;
  }
  .cta h1 {
    font-size: 36px;
  }
}

@media only screen and (max-width: 425px) {
  .post-featured-lg {
    height: 280px;
  }
}

@media only screen and (max-width: 320px) {
  .post-featured-lg {
    height: 240px;
  }
}
```
