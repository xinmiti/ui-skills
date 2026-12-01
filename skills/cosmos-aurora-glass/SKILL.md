---
name: cosmos-aurora-glass
description: "Reverse-engineered from both live pages (index.html and app.html), complete style.min.css (55,538 chars), and app.js (14,477 chars) of the AI company dark aurora glassmorphic SaaS & AI workspace design system (dark-only #05010d cosmic void, Unbounded chrome-silver gradient headings + Manrope body, 131.19deg aurora gradients #f85e76 -> #a324b0 -> #7807cd -> #514fd8 -> #2baedf, blur(40px) floating pill navbar & 90% mobile drawer, 9-band marketing landing with 3-col bento grid & hairline pricing matrix, 150px left-rail AI chat workspace with 900px prose + 588px #autoResize composer, and .popup auth/PRO modals). Use when building dark cosmic AI SaaS landing pages, multi-model AI chat workspaces, or aurora glassmorphic web apps."
metadata:
  author: xinmiti
  version: "0.2.0"
  source_url: https://demo.mobanwang.com/mb/lo202602/202602027/html/index.html
  origin_theme: AI company — All-in-One AI Platform HTML Template (202602027)
  repo_url: https://github.com/xinmiti/ui-skills/tree/main/skills/cosmos-aurora-glass
  install_cmd: npx skills add xinmiti/ui-skills --skill cosmos-aurora-glass
---

# Cosmos Aurora Glass — Dark Cosmic AI SaaS & Workspace Design System (`v0.2.0`)

This skill distills the full-site **Visual Tokens (皮相)** and **2-Archetype Multi-Page Spatial Grammar (骨相)** reverse-engineered from both live HTTP 200 HTML templates (`index.html` and `app.html`), complete `css/style.min.css` (`55,538` chars), and `js/app.js` (`14,477` chars) of the AI company platform template (`202602027`).

---

## 1. Visual Tokens (皮相参数)

### 1.1 Dark-Only Cosmic Void & Aurora Glow Ellipses
- **Confirmed Dark-Only System**: Zero `:root` CSS custom properties, zero `.light-mode` / `.dark-mode` / `data-theme` selectors, zero `prefers-color-scheme` queries, and zero theme switchers in CSS or JS.
- **Locked Base Canvas**: `body { background: #05010d; color: #ffffff; }`
- **Elevated / Focused Composer Surface**: `#281c32` (`.app__main-control-panel.focused`, and base `<= 767px` `.app__main-control-panel`)
- **Brand & Selection Accents**:
  - Primary Violet: `#7001d3` (`::selection`, `.prices__cell-sep`, `.chat__client-message-text`, `.chat__scroller`, `.faq__item:hover` & `.faq__item.active .faq__question-arrow`, `.footer__menu a:hover`)
  - Secondary Spectrum Stops: `#f85e76` · `#a324b0` · `#c338d2` · `#7807cd` · `#a353df` (`.form__loading` spinner & price gradient) · `#c787ff` (`.menu ul a:hover`, `.password-eye:hover svg`) · `#514fd8` · `#8280ee` · `#2baedf` · `#4dbae1`
  - Star Badge Yellow: `#ffb712` (`.menu__body-plan-tip` 24×24px floating asterisk badge)
- **Atmospheric Aurora Blur Ellipses** (`linear-gradient(131.19deg, #f85e76 3.025%, #a324b0 22.986%, #7807cd 45.185%, #514fd8 72.222%, #2baedf 100.153%)`, `pointer-events: none`):
  - `.main-blur` (`#prices` left anchor): `1000×1000px`, `top: 50px; left: 0; transform: translateX(-50%)`, `filter: blur(400px); opacity: .6` (`<= 767px`: `600×600px; top: 450px; translateX(-20%); blur(200px)` · `<= 500px`: `400×400px; translateX(-30%); blur(150px)`)
  - `.main-blur-2` (`#request` right anchor): `1000×1000px`, `top: 0; right: 0; transform: translateX(40%)`, `filter: blur(400px); opacity: .6` (`<= 767px`: `500×500px; blur(200px)`)
  - `.app__main-blur` (`app.html` bottom-right): `1000×1000px`, `bottom: 0; right: 0; transform: translate(45%, 50%)`, `filter: blur(400px); opacity: .6; z-index: -1` (`<= 980px`: `500×500px; blur(200px)` · `<= 767px`: `500×500px; blur(150px)`)
  - `.app__aside-body-blur` (`app.html` mobile drawer `<= 767px`): `300×300px`, `bottom: 0; left: 0; filter: blur(100px); opacity: .5`
  - `.popup__blur`: `520×520px`, `top: 0; left: 50%; transform: translate(-50%, -50%)`, `filter: blur(208px); opacity: .8` (`.registration-popup .popup__blur` overrides to `416×416px` at `bottom: 0; right: 0; transform: translate(26%, 53%)`)

### 1.2 Frosted Glass Surfaces, Borders, Inputs & Scrollbars
- **Floating Header Pill (`.menu__body`, desktop)**: `background: rgba(255, 255, 255, .1); backdrop-filter: blur(40px); border: 1px solid rgba(255, 255, 255, .3); border-radius: 50px; box-shadow: 0 30px 60px 0 rgba(0, 0, 0, .25); padding: 10px 14px; min-height: 44px; min-width: 365px`. *(Only element in the entire system that carries a `box-shadow`.)*
- **Dark Frosted Glass Cards**:
  - `.interface__card`: `linear-gradient(134.56deg, rgba(217, 217, 217, .34) -104.51%, rgba(5, 1, 13, .57) 89.334%)` + `backdrop-filter: blur(4px); border-radius: 20px;` (mobile `<= 767px`: `border: 1px solid rgba(255, 255, 255, .1); border-radius: 10px`)
  - `.offer__card` (`01.` & `03.`): `linear-gradient(134.56deg, rgba(217, 217, 217, .34) -104.546%, rgba(5, 1, 13, .57) 89.323%)` + `backdrop-filter: blur(4px); border: 1px solid rgba(255, 255, 255, .3)`
  - `.agitation`: `linear-gradient(240deg, rgba(217, 217, 217, .34) -105.937%, rgba(5, 1, 13, .57) 88.883%)` + `backdrop-filter: blur(4px); border-radius: 20px`
- **Modal Backdrop & Workspace Chrome**:
  - `.popup`: `background: rgba(0, 0, 0, .5); backdrop-filter: blur(10px)` (`body.blocked::after` on mobile app drawer: `rgba(0, 0, 0, .4)`)
  - `.popup__body`: `background: #05010d; border-radius: 10px`
  - `.app__aside` & `.app__main-control-panel`: `background: rgba(255, 255, 255, .1)` (NO `backdrop-filter`; `.app__aside-ai-link` rests at `rgba(255, 255, 255, .05)` with `1px solid rgba(255, 255, 255, .3)`)
  - `.tips-item`: `background: rgba(255, 255, 255, .1); backdrop-filter: blur(3px); border-radius: 10px`
- **Input Surface Contrast Rule**:
  - **Request Form (`.request__form`, `rgba(255, 255, 255, .1)` shell with `.74px solid rgba(255, 255, 255, .3)`)**: Inputs use **solid `#ffffff` background** (`min-height: 45px; border-radius: 10px; padding: 10px 20px; border: 1px solid transparent`, `:focus` & `:hover` `1px solid #a324b0`, `:user-invalid` `border-color: red; border-width: 2px`).
  - **Footer Newsletter & Modal Auth Forms (`.footer__subscribe-form input`, `.popup__body-form-area input`)**: Inputs use **translucent `rgba(255, 255, 255, .1)`** with `#ffffff` text (`rgba(255, 255, 255, .5)` footer placeholder / `rgba(255, 255, 255, .4)` popup placeholder; popup `.7px solid rgba(255, 255, 255, .3)`, footer `1px solid transparent` -> `:focus/:hover` `1px solid #a324b0`).
- **Hairline Borders & Scrollbars**:
  - Desktop `.prices__cell` & `.faq__item` dividers: `1px solid rgba(134, 1, 211, .5)` (reflows `<= 1200px` / `<= 767px` to `rgba(121, 27, 110, .5)`).
  - Global scrollbar: `scrollbar-color: rgba(120, 7, 205, .4) #05010d; scrollbar-width: thin` (`::-webkit-scrollbar` `8px`, track `#05010d`).
  - Workspace scrollbars: `.app__aside-ai-list` (`4px`, `direction: rtl`, `rgba(255,255,255,.1) rgba(255,255,255,.05)`), `.chat` (`4px`, `rgba(255,255,255,.1)` thumb), `#autoResize` (`8px`, `rgba(255,255,255,.2)` thumb).

### 1.3 Self-Hosted Typography Pairing & Full Scale
- **Display & Card Headings**: `"Unbounded"` (`400`, `500`, `.woff2`/`.woff`, `font-display: swap`), filled via chrome-silver text gradient `linear-gradient(90deg, #fafafa, rgba(148, 148, 148, .6))` on `.title` / `.hero__title` and `rgba(148, 148, 148, .5)` on `.interface__card-name`.
- **Body, UI Controls, Forms & Chat**: `"Manrope"` (`400`, `500`, `600`, `.woff2`/`.woff`, `font-display: swap`).

| Role / Selector | Family | Weight | Desktop Size / Line-Height | Responsive Override |
|---|---|---|---|---|
| `body` | Manrope | 400 | `14px` / `135%` | — |
| `.hero__title`, `.title`, `.offer__card-num` | Unbounded | 500 | `38px` / `123.68%` | `.offer__card-num` `30px` (`<=980px`); `.title`, `.hero__title` `30px` (`<=600px`) |
| `.unlock-popup__title` | Unbounded | 500 | `32px` / `125%` | `24px` (`<=600px`) |
| `.app__main-control-title` | Manrope | 500 | `30px` / `136.67%` | `24px` (`<=767px`) |
| `.popup__aside-title` | Unbounded | 500 | `26px` / `123.68%` | — |
| `.hero__user-text span` | Unbounded | 500 | `25px` / `124%` | `20px` (`<=600px`) |
| `.hero__description`, `.subtitle`, `.prices__cell-name`, `.community__item-head`, `.popup__body-title` | Manrope | 500–600 | `20px` / `135%`–`137.5%` | `16px` (`<=600px`), `.community__item-head` `18px` (`<=767px`), `.prices__cell-name` `14px` (`<=374px`) |
| `.marquee__slide span` | Manrope | 500 | `19px` / `136.84%` | — |
| `.faq__question`, `.offer__card-text`, `.offer__card-desc`, `.form-status` | Manrope | 400–500 | `18px` / `138.89%` | `.faq__question` `16px` (`<=767px`), `.offer__card-*` `16px` (`<=980px`) |
| `.interface__card-name` | Unbounded | 500 | `17px` / `123.53%` | — |
| `#autoResize`, `.chat__client-message-text`, `.chat__ai-message`, `.btn-gradient` (Hero/Offer/Request/Agitation) | Manrope | 400–500 | `16px` / `22px`–`140%` (`24px` textarea) | — |
| `.btn`, `.btn-grey`, `.menu ul a`, `.hero__subtitle`, `.interface__card-text`, `.faq__answer`, `.footer__*` | Manrope | 400–600 | `14px` / `133%`–`160%` | `.menu ul a` `20px` (`<=980px`) -> `16px` (`<=600px`) |
| `.app__aside-ai-link`, `.app__aside-user-name`, `.popup__body-subtitle`, `.popup__body-form-area input`, `.tips-item` | Manrope | 400–500 | `12px` / `137.5%`–`200%` | — |
| `.app__main-upgrade`, `.popup__body-att`, `.footer__subscribe-text` | Manrope | 400–500 | `10px` / `140%`–`160%` | — |

### 1.4 Aurora Gradients, Radii & Complete 13-Breakpoint Matrix
- **5-Stop `131.19deg` Aurora Gradient**:
  - `.btn-gradient` & `.interface__card:nth-child(6)`: `linear-gradient(131.19deg, #f85e76 .853%, #a324b0 21.993%, #7807cd 45.503%, #514fd8 74.136%, #2baedf 103.716%)` (`background-size: 100% auto; background-position: left center`)
  - `.offer__card-big`: `linear-gradient(131.19deg, #f85e76 2.829%, #a324b0 22.897%, #7807cd 45.214%, #514fd8 72.395%, #2baedf 100.474%)`
  - `.app__aside-ai-link.active`: `linear-gradient(131.19deg, #f85e76 1.106%, #a324b0 22.109%, #7807cd 45.466%, #514fd8 73.913%, #2baedf 103.301%)`
  - `.unlock-popup__body`: `linear-gradient(131.19deg, #f85e76 2.315%, #a324b0 22.661%, #7807cd 45.289%, #514fd8 72.848%, #2baedf 101.318%)`
  - `.app__main-upgrade::before`: `linear-gradient(90deg, #f85e76 1%, #a324b0 21%, #7807cd 44%, #514fd8 71%, #2baedf 100%)` masked via `conic-gradient(#000 0 0) content-box exclude`
- **Radii Scale**: `100px` pills/buttons · `50px` `.menu__body` · `30px` `.app__main-control-panel` · `20px` bento/offer/request/agitation/footer-copyright/mobile-drawer (`0 20px 20px 0`) · `10px` hero screen, request inputs, footer inputs, modals, `.tips-item`, `.chat__client-message-text`, mobile bento cards · `6px` app sidebar pills, toggle, close, `Upgrade PRO`, `.login-popup__icon` · `5px` popup CTA & inputs · `2px` custom checkbox · `50%` circular badges, avatars, spinner, `.chat__scroller`, send button.
- **Complete `@media` Breakpoint Thresholds (13 Width Queries + `(hover:hover)`)**:
  - `<= 1800px`: `.hero__body` `padding: 40px 0`, `.hero__title` `mb: 40px`, `.hero__screen img` `min-height: 500px`
  - `<= 1680px`: `.marquee__body` `padding: 20px 0 18px`
  - `<= 1500px`: `.globe` `translateX(40%)` · `<= 1400px`: `.hero__screen` `margin-right: 0` · `<= 1300px`: `.globe` `translateX(60%)`
  - `<= 1200px`: `.interface__cards` switches `3-col` -> `2-col` (`card1 card1 / card2 card4 / card5 card3 / card6 card6`); `.prices__table` switches `4-col` -> `3-col` (`rgba(121, 27, 110, .5)` dividers); `.request__body` `gap: 60px`; `.request__form` `width: 600px`
  - `<= 980px`: `.container` `min(100% - 60px)`; `.menu` moves `order: -1` and `.menu__body` becomes fixed `90%` left glass drawer (`0 20px 20px 0`, `padding: 40px`, `box-shadow: none`); `.hero__body` & `.request__body` stack; `.footer__subscribe-form` stacks; `.offer__card` shrinks (`padding: 30px 28px; min-height: 260px`); `.globe` `translateX(70%)`; `.app__main-blur` `500px` (`blur(200px)`)
  - `<= 767px`: `.container` `min(100% - 32px)`; `.main__image img` Ken Burns disabled; `.interface__cards` -> `card1 / card2 / card4+card5 / card3 / card6` (`card1` `16/9`, `card4/5` `1/1`, `card6` pill); `.prices__table` -> `2-col`; `.community__items` `70%` 1-col; `.offer__cards` stacks vertically (`20px !important`); `.footer` `border-top: 1px solid rgba(255,255,255,.4)` & `20px 20px 0 0`; `.registration-popup__body` stacks & hides `.popup__body-title`; `.app__container` turns into `60px` top bar + `190px` `#05010d` slide-out `.app__aside-body`, `.app__main-control` full width (`calc(100% - 20px)`), `.app__main-version` hidden
  - `<= 600px`: buttons `8px 20px`; `.title`/`.hero__title` `30px`; `.subtitle`/`.hero__description` `16px`; `.header__logo` `100px`; `.hero__user` `40px`; `.prices__cell` `16px` name / `12px` items; `.request__form` `40px 30px`; `.unlock-popup__title` `24px` & 1-col advantages
  - `<= 500px`: `.main-blur` `400px` (`blur(150px)`) · `<= 400px`: `.header__body` `gap: 0` · `<= 374px`: compact `.prices__cell` (`padding: 16px !important`, `14px` name) · `<= 359px`: `.header__logo` `max-width: 80px`
  - `(hover:hover)`: gates every pointer hover transition.

---

## 2. Spatial & Layout Grammar (骨相结构 — 2-Page Sitemap & Overlays)

- **Verified Live HTTP 200 Routes (2 total)**:
  1. `index.html` — AI SaaS Marketing Landing (9 main bands + header + footer)
  2. `app.html` — AI Chat & Tools Workspace (left `150px` model rail + centered chat/composer)
- **Verified HTTP 404 Non-Existent Routes (8 checked)**: `pricing.html`, `about.html`, `contact.html`, `login.html`, `signup.html`, `faq.html`, `blog.html`, and `404.html` all return `404 Not Found`. Auth and PRO upgrade are handled strictly via `.popup` modal overlays, while pricing, community, and FAQ live as anchored sections (`#prices`, `#community`, `#faq`) on `index.html`.

### 2.1 Global Marketing Shell (Non-Sticky Header, 90% Drawer & 3-Column Footer)
- **`.container`**: `width: min(100% - 80px, 1360px); margin-inline: auto` (`min(100% - 60px)` `<= 980px`, `min(100% - 32px)` `<= 767px`).
- **Non-Sticky `.header`** (`88.625px` height, `padding: 20px 0`, scrolls naturally out of flow — NOT `fixed`/`sticky`):
  - Left: `.header__logo` (`max-width: 165px`)
  - Center: `.header__menu.menu > .menu__body` frosted pill (`App` -> `app.html`, `Price Comparison` -> `index.html#prices`, `Community` -> `index.html#community`, `FAQ` -> `index.html#faq`). Below `980px`, `.menu__icon` (`24×24px`, `order: -1`) triggers `.menu__body.active` (`90%` width left slide drawer revealing `.menu__body-panel` close button + `.menu__body-plan` `Get Pro +` `.btn-gradient` with `#ffb712` `.menu__body-plan-tip`).
  - Right: `.header__buttons` (`gap: 6px`): `Sign in` (`.btn.open-popup[data-popup="login-popup"]`) + `Sign up` (`.btn-gradient.open-popup[data-popup="registration-popup"]`).
- **`.footer`**: `.footer__body.container` (`padding: 120px 0 100px`, 3 equal `.footer__col` columns `gap: 30px`, stacks `<= 767px`) with logo + uppercase slogan, `.footer__menu` links (`Interface`, `Price Comparison`, `Community`, `FAQ`), and `.footer__subscribe` (`max-width: 488px` email form + `10px` privacy note). Bottom `.footer__copyright` (`border-top: 1px solid rgba(255,255,255,.1); border-radius: 20px 20px 0 0`) holds copyright + five `38×38px` social icon links.

### 2.2 Archetype 1 — AI SaaS Marketing Landing (`index.html`, All 9 Bands)
Wrapped in `.wrapper > main` (`overflow-x: clip`) with top-right decorative `.main__image` (`opacity: .5`, 30s Ken Burns):
1. **`.hero`**: `padding: 120px 0 0` (`40px 0` `<= 1800px`), `flex; gap: 45px` (stacks `<= 980px`). Left `.hero__text` (`flex: 0 1 50%`): uppercase `.hero__subtitle` (`14px`) -> `h1.hero__title` (`38px` gradient) -> `.hero__users` (5 overlapping `67×67px` avatars `margin-left: -26px` + `+25K active users`) -> `.hero__description` (`20px`) -> `.hero__button` (`246px` `Go to App` `.btn-gradient` linking to `app.html` + `#ffb712` `.menu__body-plan-tip`). Right `.hero__screen` (`width: 50vw; margin-right: calc(-1 * (100vw - 1360px)/2)` right-bleed; static `<img>` mockup of `app.html`, `min-height: 586px`/`500px`, `2px solid rgba(255,255,255,.2)`, `10px` radius).
2. **`.marquee`**: `padding: 42px 0` (`20px 0 18px` `<= 1680px`). Non-interactive linear Swiper (`slidesPerView: "auto"`, `loop: true`, `freeMode: true`, `simulateTouch: false`, `speed: 4000`, `autoplay: { delay: 0 }`) of 12 `35×35px` `grayscale(1)` SVG tool logos + `19px` names (`90/30/16` gaps).
3. **`.interface` (`#interface`)**: `padding: 160px 0 60px`. `.interface__cards` (`1fr 1fr 1fr`, `gap: 10px`, 12-row `grid-template-areas`): `card1` (`min-height: 455px`, 2×7), `card4` (1×5), `card5` (`min-height: 364px`, 1×6) render **static** `.interface__card-media` mockups; `card2` (`min-height: 310px`, 1×4) & `card3` (`min-height: 310px`, 1×5) render feature cards with `26×26px` icon, `17px` Unbounded title, `14px` text, and bottom-right `.interface__card-decore`; `card6` (`max-height: 80px`, 1×2) is the **only interactive card** (`<a href="app.html" class="interface__card">Open Demo</a>`).
4. **`.prices` (`#prices`)**: Anchored `.main-blur` (`1000×1000px`) behind centered title, subtitle (`$89/year` `1.5em` gradient `<span>` vs `$2,500+/month`), and `.prices__table` (`4-col`, 12 `.prices__cell` items separated strictly by open inner hairline borders `1px solid rgba(134,1,211,.5)`). Each cell pairs `.prices__cell-ai` (`10×40px` `#7001d3` `.prices__cell-sep` bar + `35×35px` icon + `20px` name) with 4 `.prices__cell-row` lines (`padding-left: 30px`, ending in `1.2em` gradient `On our platform:` price).
5. **`.community` (`#community`)**: `padding: 100px 0 160px` with right-bleed `.globe` (`top: 10%; height: 80%; translateX(20%)`). `.community__items` (`grid-template-columns: 280px 280px; gap: 40px 127px`) holds 4 feature blocks (`50×50px` circular aurora icon + `20px` head + `14px` text) above interactive `245px` `.btn-grey.open-popup[data-popup="registration-popup"]` (`Join now`).
6. **`.faq` (`#faq`)**: `padding: 50px 0 100px`. Centered header -> 4 single-open `.faq__item` accordion rows (`border-bottom: 1px solid rgba(134,1,211,.5)`, `.faq__question` `padding: 30px 0 40px` + `16×9` inline chevron, `.faq__answer` `max-width: 80%`) -> centered `<a href="#request" class="btn-grey">Didn’t find your question? Ask us directly</a>`.
7. **`.offer`**: `padding: 100px 0 60px`. `.offer__cards` (`display: flex; align-items: flex-end`): static `32%` dark glass cards `01.` (`border-radius: 20px 0 0 20px`) & `03.` (`0 20px 20px 0`) flanking elevated interactive `36%` `.offer__card-big` `02.` (`border-radius: 20px 20px 0 0`, full `131.19deg` aurora gradient, `Only 500 spots available`, and `<a href="app.html" class="btn-grey">Get Access</a>` with `rgba(255,255,255,.5)` fill & `#05010d` ink).
8. **`.request` (`#request`)**: Anchored `.main-blur-2` (`1000×1000px` right). `gap: 100px` split: left title + right `form.request__form` (`width: 692px; padding: 60px 54px; border: .74px solid rgba(255,255,255,.3); border-radius: 20px; background: rgba(255,255,255,.1)`) holding 3 solid `#fff` inputs (`Name *`, `Email *`, `Telegram`) and `242px` `.btn-gradient` submit.
9. **`.agitation`**: `margin-top: 100px; border-radius: 20px` `240deg` dark glass banner (`padding: 80px 0`) with 4 floating SVG corner/edge ornaments (`.agitation-img-1..4`), centered title, and `300px` `<a href="app.html" class="btn-gradient">Try for free</a>`.

### 2.3 Archetype 2 — AI Chat & Tools Workspace (`app.html`)
- **Viewport Shell**: `.app` (`100vw × 100dvh; max-height: 100vh; overflow: hidden`) -> `.app__container` (`grid-template-columns: 150px 1fr; grid-template-rows: 1fr`; collapses `<= 767px` to `60px 1fr` with `190px` `#05010d` slide-out `.app__aside-body.opened` and `body.blocked` dim).
- **Left `150px` Rail (`.app__aside`)**: `background: rgba(255, 255, 255, .1)` (no blur):
  - `.app__aside-head` (`padding: 16px; margin-bottom: 14px`): `28×28px` `.app__aside-logo` (`index.html`). Below `767px`, shows `30×30px` `.app__aside-toggle` (`order: -1`) and mobile `.app__main-upgrade`.
  - `ul.app__aside-ai-list` (`max-height: calc(100vh - 176px); direction: rtl` scrollbar on left): 7 `12px` model pills (`padding: 6px 14px; margin-bottom: 20px; border-radius: 6px; 18×18px` icon) — `ChatGPT` (`.active` aurora fill) + 6 locked PRO pills (`Claude`, `Gemini`, `LLaMA`, `DALL·E`, `DeepSeek`, `Midjourney`) wired to `.open-popup[data-popup="unlock-popup"]`.
  - `.app__aside-footer` (`padding: 0 16px 16px`): interactive `Account` (`.app__aside-user.open-popup[data-popup="login-popup"]`) + static `Settings` (`.app__aside-settings`, no popup).
- **Main Workspace (`.app__main` / `.app__main.app__main-with-chat`)**:
  - **Minimal Corner Chrome (NO full topbar, NO chat history drawer)**: Only two `position: absolute` badges: top-left (`top: 15px; left: 27px`) `button.app__main-upgrade` (`Upgrade PRO` + lightning SVG, `10px`, `mask-composite` gradient border, static in template HTML) and top-right (`top: 15px; right: 27px`) static `div.app__main-version` (`ChatGPT 4.1`, hidden `<= 767px`).
  - **`.chat` & `900px` `.chat__container`**: `.chat` (`padding: 10vh 0; max-height: calc(100vh - 160px); overflow-y: auto`) centers `.chat__container` (`max-width: 900px`): right-aligned user bubbles (`.chat__client-message-text`: `max-width: 80%; padding: 12px 30px; border-radius: 10px; background: #7001d3; 16px / 22px`) alternating with unboxed left-aligned AI prose (`.chat__ai-message`: `max-width: 80%; 16px / 140%`, `p:not(:last-child) mb: 16px`, zero cards/avatars/action toolbars). Scroll-to-bottom button `.chat__scroller` (`33×33px` `#7001d3` circle at `bottom: 140px; left: calc(50% + 75px)`) toggles `.visible` when `scrollDiff > 200`.
  - **`588px` Composer (`.app__main-control`)**: `width: min(100% - 30px, 588px); position: fixed; left: calc(50% + 75px); transform: translateX(-50%)`. Centered (`bottom: 40%`) with `.app__main-control-title` (`"How can i help you?"`, `30px`) in empty state; pinned to `bottom: 20px` with title hidden when `.app__main-with-chat` is present. `.app__main-control-panel` (`border: 1px solid rgba(255,255,255,.3); border-radius: 30px; background: rgba(255,255,255,.1); padding: 0 10px`, turns `#281c32` on `.focused` or `<= 767px`) holds `#autoResize` (`44px..172px`, `"Ask anything..."`), `.app__main-control-elements` (`plus.svg` `<label>` shell, conditional `30×30px` `#fff` `.app__main-control-send`, disabled `microphone.svg` button), and `.app__main-blur` (`1000×1000px`) behind.

### 2.4 Interactive Modal Popups (`.popup`: Login, Registration, Unlock PRO)
- **`.login-popup`** (`385px` `.popup__body`): `40×40px` `.login-popup__icon` badge, `520×520px` top `.popup__blur`, `Email *` + `Password *` (with `.password-eye` visibility toggle), `12×12px` `check2.svg` checkbox, `Forget password?`, `Get started` `.btn-gradient`, and rotating close icon.
- **`.registration-popup`** (`700px` 40/60 flex split): left `.popup__aside` (`40%`, `padding: 42px`, `26px` title + `img/popup-img.webp`/`.png`) + right `.popup__main` (`60%`, `padding: 68px 48px`, 5 translucent inputs + password hint + `Get started` + `416×416px` bottom-right `.popup__blur`; stacks vertically `<= 767px`).
- **`.unlock-popup`** (`765px` full-aurora gradient card): `32px` Unbounded `"Unlock PRO features and content"`, 2-col `.unlock-popup__advantages` (`max-width: 438px`), `$ 2500` vs `$ 89/year` (`40px` span), `198px` `rgba(255,255,255,.5)`/`#05010d` `.btn-grey`, and `Maybe later` `.popup-close`.

---

## 3. Hierarchy & Anti-Slop Red Lines

- **Zero Hallucinated Subpages**: Never invent `pricing.html`, `about.html`, `contact.html`, `login.html`, `signup.html`, `faq.html`, `blog.html`, or `404.html` (all verified 404). Keep pricing, community, and FAQ on `index.html` and auth/paywall inside `.popup` modals.
- **Strictly Dark-Only `#05010d` Void**: Never add light mode, `:root` theme variables, white page backgrounds, or a theme toggle.
- **No Sticky Header on Marketing Landing**: Keep `.header` in normal document flow; never pin it `position: fixed` or `sticky`.
- **No Fabricated App Workspace Chrome**: Never add a full topbar, conversation history sidebar, "New Chat" button, topbar model selector dropdown, or AI message copy/thumbs/regenerate toolbars to `app.html`. Keep `.app__aside-settings` and `.app__main-upgrade` true to the template (unless explicitly building product behavior beyond template chrome).
- **Static-vs-Interactive Card Discipline**: Keep `.hero__screen` and bento `card1`/`card4`/`card5` as static `<img>` previews (only `card6` `"Open Demo"` navigates); keep `.prices__table` as an open `1px solid rgba(134,1,211,.5)` hairline matrix rather than 12 boxed cards.
- **Shadow & Input Surface Discipline**: Reserve `box-shadow: 0 30px 60px 0 rgba(0,0,0,.25)` strictly for the desktop `.menu__body` pill (never add drop shadows to `.interface__card`, `.offer__card`, or `.agitation`). Keep `.request__form` inputs solid `#ffffff` while `.footer__subscribe-form` and `.popup__body-form-area` inputs stay translucent `rgba(255,255,255,.1)`.

---

## 4. Signature Micro-Interactions

1. **Aurora Gradient `background-size` Flow (`0.3s ease`)**: `.btn-gradient` and `.interface__card:nth-child(6)` transition `background-size: 100% auto` -> `400% auto` on `(hover:hover)` to pan across the 5-stop `131.19deg` spectrum.
2. **CSS `mask-composite: exclude` Border & Icon Micro-Motion**: `.app__main-upgrade::before` carves a `1px` (`2px` on hover) `90deg` gradient outline via `conic-gradient(#000 0 0) content-box exclude`; `.popup__body-close:hover img` rotates `-90deg`; `.menu__body-plan-tip` loops `flip-scale-down-diag-2` (`4s linear infinite`).
3. **GSAP ScrollTrigger Scrubbing + Lenis + Linear Marquee**: Scroll-scrubbed `.prices__cell-sep` bars shift vertically (`y: 145` desktop / `700%` mobile) while morphing `#7001d3` -> `rgb(195, 56, 210)`; `.anim-title` enters via `y: 40, skewX: 10`; `.offer__card` uses `bounce.out` on desktop (`xPercent: 20` on `<= 768px`); `Lenis` (`1 - Math.pow(1 - t, 3)`) syncs with `ScrollTrigger`; Swiper runs continuous `speed: 4000, delay: 0` linear marquee.
4. **Chat Composer State Machine & Single-Open FAQ**: `#autoResize` dynamically tracks `Math.min(scrollHeight, 172) + 'px'`, toggles `.app__main-control-panel.focused` (`#281c32`), reveals `.app__main-control-send` (`display: flex`) only when non-empty, and pairs with `MutationObserver` on `.chat__container` to transition `.app__main` -> `.app__main-with-chat` (hiding the centered prompt title and docking the composer to `bottom: 20px`). FAQ rows expand single-open via `scrollHeight + 30px`, and forms run a `2000ms` `.form-loading` spinner -> `5000ms` `.completed` status cycle.

Consult [references/components.md](references/components.md) for verbatim CSS recipes and JS interaction handlers, and [references/page-templates.md](references/page-templates.md) for complete HTML skeletons across `index.html`, `app.html`, and all `.popup` / mobile drawer states.
