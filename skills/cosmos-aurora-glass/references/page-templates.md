# Cosmos Aurora Glass Multi-Page HTML Skeletons (`v0.2.0`)

Complete structural DOM blueprints covering both verified live HTML routes (`index.html` and `app.html`) plus all `.popup` overlays and the `90%` mobile slide drawer.

*(Verified HTTP 404 routes — DO NOT create: `pricing.html`, `about.html`, `contact.html`, `login.html`, `signup.html`, `faq.html`, `blog.html`, `404.html`.)*

---

## 1. Archetype 1 — AI SaaS Marketing Landing (`index.html`, 9 Bands + Shell)

```html
<div class="wrapper">
  <!-- Non-Sticky Header (scrolls naturally out of flow) -->
  <header class="header">
    <div class="header__body container">
      <div class="header__logo">
        <a href="index.html" aria-label="Home page">
          <img src="img/logo.svg" width="165" height="46" alt="Logo" />
        </a>
      </div>

      <div class="header__menu menu">
        <button type="button" class="menu__icon" aria-label="Open menu">
          <!-- Burger lines visible <= 980px -->
        </button>
        <nav class="menu__body">
          <!-- Mobile Drawer Header (visible <= 980px) -->
          <div class="menu__body-panel">
            <div class="menu__body-logo">
              <img src="img/logo.svg" width="165" height="46" alt="Logo" />
            </div>
            <div class="menu__body-close">
              <img src="img/icons/back.svg" width="24" height="24" alt="Close menu" />
            </div>
          </div>

          <ul>
            <li><a href="app.html">App</a></li>
            <li><a href="index.html#prices">Price Comparison</a></li>
            <li><a href="index.html#community">Community</a></li>
            <li><a href="index.html#faq">FAQ</a></li>
          </ul>

          <!-- Mobile Drawer PRO CTA (visible <= 980px) -->
          <div class="menu__body-plan">
            <span class="menu__body-plan-tip">
              <img src="img/icons/asterisk.svg" width="14" height="14" alt="icon" />
            </span>
            <a href="app.html" class="btn-gradient">Get Pro +</a>
          </div>
        </nav>
      </div>

      <div class="header__buttons">
        <button type="button" class="header__button btn open-popup" data-popup="login-popup">Sign in</button>
        <button type="button" class="header__button btn-gradient open-popup" data-popup="registration-popup">Sign up</button>
      </div>
    </div>
  </header>

  <main>
    <!-- Top Decorative Ken Burns Layer -->
    <div class="main__image">
      <img src="img/bg-waves.webp" alt="" />
    </div>

    <!-- Band 1: Asymmetric 50/50 Hero with Right-Bleed Static App Preview -->
    <section class="hero">
      <div class="hero__body container">
        <div class="hero__text">
          <div class="hero__subtitle">1 service. 100 tasks. 10x productivity</div>
          <h1 class="hero__title">Top AI tools for business, creativity, and automation</h1>

          <div class="hero__users">
            <div class="hero__user"><img src="img/users/1.png" alt="User 1" /></div>
            <div class="hero__user"><img src="img/users/2.png" alt="User 2" /></div>
            <div class="hero__user"><img src="img/users/3.png" alt="User 3" /></div>
            <div class="hero__user"><img src="img/users/4.png" alt="User 4" /></div>
            <div class="hero__user"><img src="img/users/5.png" alt="User 5" /></div>
            <div class="hero__user-text"><span>+25K</span>active users</div>
          </div>

          <p class="hero__description">
            Connect to powerful AI tools with no hassle. Everything you need — right here.
          </p>

          <div class="hero__button">
            <span class="menu__body-plan-tip">
              <img src="img/icons/asterisk.svg" width="14" height="14" alt="icon" />
            </span>
            <a href="app.html" class="btn-gradient">Go to App</a>
          </div>
        </div>

        <!-- Static image mockup (never interactive iframe) -->
        <div class="hero__screen">
          <img src="img/app-preview.webp" alt="App interface preview" />
        </div>
      </div>
    </section>

    <!-- Band 2: Linear Continuous AI Logos Marquee (Swiper) -->
    <section class="marquee">
      <div class="marquee__body">
        <div class="marquee__slider swiper">
          <div class="marquee__slider-wrapper swiper-wrapper">
            <div class="marquee__slide swiper-slide">
              <img src="img/ai-logos/ChatGPT.svg" width="35" height="35" alt="ChatGPT Pro" />
              <span>ChatGPT Pro</span>
            </div>
            <div class="marquee__slide swiper-slide">
              <img src="img/ai-logos/claude.svg" width="35" height="35" alt="Claude 3 (Opus)" />
              <span>Claude 3 (Opus)</span>
            </div>
            <div class="marquee__slide swiper-slide">
              <img src="img/ai-logos/Gemini.svg" width="35" height="35" alt="Gemini Advanced" />
              <span>Gemini Advanced</span>
            </div>
            <!-- Repeat across 12 AI tool slides (Mistral Pro, Midjourney MegaPlan, Leonardo, Runway, ElevenLabs, Synthesia, HeyGen, Descript...) -->
          </div>
        </div>
      </div>
    </section>

    <!-- Band 3: 3-Col 12-Row Bento Grid (cards 1/4/5 static media, 2/3 feature text, 6 ONLY interactive link) -->
    <section id="interface" class="interface">
      <div class="interface__body container">
        <h2 class="interface__title title anim-title">User-friendly interface</h2>
        <div class="interface__subtitle subtitle anim-subtitle">All AI Tools at Your Fingertips</div>

        <div class="interface__cards">
          <div class="interface__card">
            <img class="interface__card-media" src="img/interface/1.webp" alt="Workspace preview" />
          </div>

          <div class="interface__card">
            <div class="interface__card-head">
              <div class="interface__card-icon"><img src="img/icons/command.svg" alt="" /></div>
              <div class="interface__card-name">Efficiency &amp; Control</div>
            </div>
            <p class="interface__card-text">
              Full control at your fingertips: manage AI tools effortlessly and efficiently with a well-designed interface.
            </p>
            <img class="interface__card-decore" src="img/icons/hand-ai.svg" alt="" />
          </div>

          <div class="interface__card">
            <div class="interface__card-head">
              <div class="interface__card-icon"><img src="img/icons/steps.svg" alt="" /></div>
              <div class="interface__card-name">Ease of Use</div>
            </div>
            <p class="interface__card-text">
              Intuitive design: harness the power of AI without unnecessary complexity.
            </p>
            <img class="interface__card-decore" src="img/icons/check.svg" alt="" />
          </div>

          <div class="interface__card">
            <img class="interface__card-media" src="img/interface/2.webp" alt="Model picker preview" />
          </div>

          <div class="interface__card">
            <img class="interface__card-media" src="img/interface/3.webp" alt="Mobile chat preview" />
          </div>

          <a href="app.html" class="interface__card">Open Demo</a>
        </div>
      </div>
    </section>

    <!-- Band 4: Open Hairline Price Comparison Matrix (4x3 grid, NO outer card border) -->
    <section id="prices" class="prices">
      <div class="main-blur"></div>
      <div class="prices__body container">
        <h2 class="prices__title title anim-title">All AI tools under one subscription</h2>
        <div class="prices__subtitle subtitle anim-subtitle">
          <span>$89/year</span> vs <i>$2,500+/month separately</i>
        </div>

        <div class="prices__table">
          <!-- Repeat 12 .prices__cell blocks -->
          <div class="prices__cell">
            <div class="prices__cell-ai">
              <span class="prices__cell-sep"></span>
              <div class="prices__cell-icon"><img src="img/ai-logos/ChatGPT.svg" alt="ChatGPT Pro" /></div>
              <div class="prices__cell-name">ChatGPT Pro</div>
            </div>
            <div class="prices__cell-items">
              <div class="prices__cell-row">Advanced AI model (GPT-4o)</div>
              <div class="prices__cell-row">Unlimited usage</div>
              <div class="prices__cell-row">Official price: <span>$20/month</span></div>
              <div class="prices__cell-row">On our platform: <span>$0.60/month</span></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Band 5: Community 2x2 Grid + Right-Bleed 3D Globe -->
    <section id="community" class="community">
      <div class="globe"><img src="img/globe.webp" alt="" /></div>
      <div class="community__body container">
        <h2 class="community__title title anim-title">Join our community</h2>
        <div class="community__subtitle subtitle anim-subtitle">Over 25K members are already with us</div>

        <div class="community__items">
          <div class="community__item">
            <div class="community__item-head">
              <div class="community__item-icon"><img src="img/icons/list-add.svg" alt="" /></div>
              <div>Templates</div>
            </div>
            <p class="community__item-decr">Ready-made templates for a fast start. Save time and work more efficiently.</p>
          </div>
          <!-- Repeat for Support, Learning, Strategy Sharing -->
        </div>

        <div class="community__button">
          <button type="button" class="btn-grey open-popup" data-popup="registration-popup">Join now</button>
        </div>
      </div>
    </section>

    <!-- Band 6: Single-Open FAQ Accordion -->
    <section id="faq" class="faq">
      <div class="faq__body container">
        <h2 class="faq__title title anim-title">What would you like to know?</h2>
        <div class="faq__subtitle subtitle anim-subtitle">Your questions — our answers. Clear, concise, and to the point.</div>

        <div class="faq__content">
          <div class="faq__items">
            <!-- Repeat 4 .faq__item blocks; JS sets .active and max-height: scrollHeight + 30px -->
            <div class="faq__item">
              <div class="faq__question">
                <span>What’s included in the DEMO version?</span>
                <svg width="16" height="9" class="faq__question-arrow" viewBox="0 0 16 9" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <path d="M1 1L8 8L15 1" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
                </svg>
              </div>
              <div class="faq__answer">
                The DEMO version gives you limited access to key features, so you can explore the platform before subscribing.
              </div>
            </div>
          </div>

          <div class="faq__button">
            <a href="#request" class="btn-grey">Didn’t find your question? Ask us directly</a>
          </div>
        </div>
      </div>
    </section>

    <!-- Band 7: Bottom-Aligned 3-Card Offer Trio -->
    <section class="offer">
      <div class="offer__body container">
        <h2 class="offer__title title anim-title">Try everything for free</h2>
        <div class="offer__subtitle subtitle anim-subtitle">Upgrade anytime — whenever it works best for you</div>

        <div class="offer__cards">
          <div class="offer__card">
            <div class="offer__card-num">01.</div>
            <div class="offer__card-text">One subscription unlocks unlimited access to all tools</div>
          </div>

          <div class="offer__card offer__card-big">
            <div class="offer__card-num">02.</div>
            <div class="offer__card-text">More generations, queue priority, and early access to new features</div>
            <div class="offer__card-desc">Only 500 spots available</div>
            <div class="offer__card-button">
              <a href="app.html" class="btn-grey">Get Access</a>
            </div>
          </div>

          <div class="offer__card">
            <div class="offer__card-num">03.</div>
            <div class="offer__card-text">Perfect for work, creativity, and learning</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Band 8: Request Form with Solid #ffffff Inputs -->
    <section id="request" class="request">
      <div class="main-blur-2"></div>
      <div class="request__body container">
        <h2 class="request__title title anim-title">Submit a request without signing up</h2>
        <div class="request__card">
          <form class="request__form" data-success="Request sent successfully!">
            <div class="request__form-area"><input type="text" name="name" placeholder="Name *" required /></div>
            <div class="request__form-area"><input type="email" name="email" placeholder="Email *" required /></div>
            <div class="request__form-area"><input type="text" name="telegram" placeholder="Telegram" /></div>
            <div class="request__form-submit">
              <button type="submit" class="btn-gradient">Send a request</button>
            </div>
            <div class="form__loading"></div>
            <div class="form-status"></div>
          </form>
        </div>
      </div>
    </section>

    <!-- Band 9: Full-Width Glass Agitation Banner -->
    <section class="agitation">
      <div class="agitation__body container">
        <img class="agitation-img-1" src="img/code-bg.svg" alt="" />
        <img class="agitation-img-2" src="img/image-bg.svg" alt="" />
        <img class="agitation-img-3" src="img/playlist-bg.svg" alt="" />
        <img class="agitation-img-4" src="img/music-bg.svg" alt="" />
        <h2 class="agitation__title title anim-title">
          Create text, images, videos, code, and more — all in one place
        </h2>
        <div class="agitation__button">
          <a href="app.html" class="btn-gradient">Try for free</a>
        </div>
      </div>
    </section>
  </main>

  <!-- 3-Column Footer + Copyright Bar -->
  <footer class="footer">
    <div class="footer__body container">
      <div class="footer__col">
        <div class="footer__logo"><img src="img/logo.svg" width="165" height="46" alt="Logo" /></div>
        <div class="footer__slogan">1 service. 100 tasks. 10x productivity</div>
      </div>
      <div class="footer__col">
        <ul class="footer__menu">
          <li><a href="#interface">Interface</a></li>
          <li><a href="#prices">Price Comparison</a></li>
          <li><a href="#community">Community</a></li>
          <li><a href="#faq">FAQ</a></li>
        </ul>
      </div>
      <div class="footer__col">
        <div class="footer__subscribe">
          <form class="footer__subscribe-form" data-success="Successfully subscribed!">
            <input type="email" name="email" placeholder="E-mail" required />
            <button type="submit">Subscribe</button>
            <div class="form__loading"></div>
            <div class="form-status"></div>
          </form>
          <div class="footer__subscribe-text">
            <div class="footer__subscribe-title">Subscribe to our updates</div>
            <p>By entering your email address, you agree to receive our monthly newsletter with platform updates.</p>
          </div>
        </div>
      </div>
    </div>

    <div class="footer__copyright">
      <div class="footer__copyright-body container">
        <p class="footer__copyright-text">© 2026 All rights reserved.</p>
        <div class="footer__copyright-socials">
          <a href="#" class="footer__copyright-social" aria-label="Youtube"><img src="img/socials/youtube.svg" width="20" height="20" alt="Youtube" /></a>
          <a href="#" class="footer__copyright-social" aria-label="telegram"><img src="img/socials/telegram.svg" width="20" height="20" alt="Telegram" /></a>
          <a href="#" class="footer__copyright-social" aria-label="X"><img src="img/socials/x.svg" width="20" height="20" alt="X" /></a>
          <a href="#" class="footer__copyright-social" aria-label="linkedin"><img src="img/socials/linkedin.svg" width="20" height="20" alt="LinkedIn" /></a>
          <a href="#" class="footer__copyright-social" aria-label="instagram"><img src="img/socials/instagram.svg" width="20" height="20" alt="Instagram" /></a>
        </div>
      </div>
    </div>
  </footer>
</div>
```

---

## 2. Archetype 2 — AI Chat & Tools Workspace (`app.html`)

*(Omit `.app__main-with-chat` and `.chat` messages for the empty centered-composer state with `<div class="app__main-control-title">How can i help you?</div>`.)*

```html
<main>
  <div class="app">
    <div class="app__container">
      <!-- Left 150px Model Rail (collapses <= 767px to 60px top bar + 190px drawer) -->
      <aside class="app__aside">
        <div class="app__aside-head">
          <a href="index.html" class="app__aside-logo">
            <img src="img/logo-icon.svg" width="24" height="24" alt="logo" />
          </a>
          <!-- Mobile-only header clone (shown <= 767px) -->
          <button type="button" class="app__main-upgrade">
            Upgrade PRO
            <img src="img/icons/lighthing.svg" width="10" height="16" alt="lightning" />
          </button>
          <button type="button" class="app__aside-toggle" aria-label="Toggle sidebar">
            <img src="img/icons/list.svg" width="14" height="14" alt="Menu" />
          </button>
        </div>

        <div class="app__aside-body">
          <div class="app__aside-body-logo">
            <img src="img/logo-icon.svg" width="28" height="28" alt="logo" />
          </div>
          <button type="button" class="app__aside-body-close" aria-label="Close sidebar">
            <img src="img/icons/x.svg" width="22" height="22" alt="Close" />
          </button>

          <div class="app__aside-ai">
            <ul class="app__aside-ai-list">
              <li>
                <a href="" class="app__aside-ai-link active">
                  <img src="img/ai-logos/ChatGPT.svg" width="20" height="20" alt="ChatGPT logo" />
                  <span>ChatGPT</span>
                </a>
              </li>
              <li>
                <a href="" class="app__aside-ai-link open-popup" data-popup="unlock-popup">
                  <img src="img/ai-logos/claude.svg" width="20" height="20" alt="Claude logo" />
                  <span>Claude</span>
                </a>
              </li>
              <li>
                <a href="" class="app__aside-ai-link open-popup" data-popup="unlock-popup">
                  <img src="img/ai-logos/Gemini.svg" width="20" height="20" alt="Gemini logo" />
                  <span>Gemini</span>
                </a>
              </li>
              <li>
                <a href="" class="app__aside-ai-link open-popup" data-popup="unlock-popup">
                  <img src="img/ai-logos/Meta.svg" width="20" height="20" alt="LLaMA logo" />
                  <span>LLaMA</span>
                </a>
              </li>
              <li>
                <a href="" class="app__aside-ai-link open-popup" data-popup="unlock-popup">
                  <img src="img/ai-logos/ChatGPT.svg" width="20" height="20" alt="DALL·E logo" />
                  <span>DALL·E</span>
                </a>
              </li>
              <li>
                <a href="" class="app__aside-ai-link open-popup" data-popup="unlock-popup">
                  <img src="img/ai-logos/DeepSeek.svg" width="20" height="20" alt="DeepSeek logo" />
                  <span>DeepSeek</span>
                </a>
              </li>
              <li>
                <a href="" class="app__aside-ai-link open-popup" data-popup="unlock-popup">
                  <img src="img/ai-logos/Midjourney.svg" width="20" height="20" alt="Midjourney logo" />
                  <span>Midjourney</span>
                </a>
              </li>
            </ul>
          </div>

          <div class="app__aside-footer">
            <button type="button" class="app__aside-user open-popup" data-popup="login-popup">
              <div class="app__aside-user-icon"><img src="img/icons/user.svg" width="18" height="18" alt="user icon" /></div>
              <div class="app__aside-user-name">Account</div>
            </button>
            <button type="button" class="app__aside-settings">
              <div class="app__aside-settings-icon"><img src="img/icons/settings.svg" width="18" height="18" alt="settings icon" /></div>
              <div class="app__aside-settings-name">Settings</div>
            </button>
          </div>

          <div class="app__aside-body-blur"></div>
        </div>
      </aside>

      <!-- Main Chat Area (NO full topbar, NO chat history drawer) -->
      <div class="app__main app__main-with-chat">
        <div class="app__main-chat chat">
          <div class="chat__container">
            <div class="chat__client-message">
              <div class="chat__client-message-text">Test message from user</div>
            </div>

            <div class="chat__ai-message">
              <p>This is a test response from the AI system. It is used to demonstrate how a standard message will look inside the chat container.</p>
              <p>You can replace this content later with dynamic data from your AI or backend service.</p>
            </div>
          </div>

          <button type="button" class="chat__scroller" aria-label="Scroll to bottom">
            <img src="img/icons/chevron.svg" width="12" height="12" alt="" />
          </button>
        </div>

        <!-- 588px Fixed Bottom Composer (centered bottom: 40% when empty) -->
        <div class="app__main-control">
          <!-- Shown only when .app__main-with-chat is absent -->
          <div class="app__main-control-title">How can i help you?</div>

          <form class="app__main-chat-form" data-success="Message sent successfully!">
            <div class="app__main-control-panel">
              <textarea id="autoResize" name="question" rows="1" placeholder="Ask anything..."></textarea>
              <div class="app__main-control-elements">
                <div class="app__main-control-files with-tips">
                  <label>
                    <img src="img/icons/plus.svg" width="20" height="20" alt="add file" />
                  </label>
                </div>
                <button type="submit" class="app__main-control-send" style="display: none;" aria-label="Send">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 16 16">
                    <path fill-rule="evenodd" d="M8 12a.5.5 0 0 0 .5-.5V5.707l2.146 2.147a.5.5 0 0 0 .708-.708l-3-3a.5.5 0 0 0-.708 0l-3 3a.5.5 0 1 0 .708.708L7.5 5.707V11.5a.5.5 0 0 0 .5.5" />
                  </svg>
                </button>
                <div class="app__main-control-speach with-tips">
                  <button type="button" disabled>
                    <img src="img/icons/microphone.svg" width="20" height="20" alt="Speech" />
                  </button>
                </div>
              </div>
            </div>
            <div class="form__loading"></div>
            <div class="form-status"></div>
          </form>
        </div>

        <!-- Corner Floating Badges (NO full topbar) -->
        <button type="button" class="app__main-upgrade">
          Upgrade PRO
          <img src="img/icons/lighthing.svg" width="10" height="16" alt="lighthing" />
        </button>
        <div class="app__main-version">ChatGPT 4.1</div>
        <div class="app__main-blur"></div>
      </div>
    </div>
  </div>
</main>
```

---

## 3. Interactive Modals (`.popup`) & Mobile Slide Drawer State

```html
<!-- 1. Login Modal (385px) -->
<div class="popup login-popup" data-popup="login-popup">
  <div class="popup__body login-popup__body">
    <div class="login-popup__icon">
      <img src="img/icons/enter.svg" width="18" height="18" alt="Enter icon" />
    </div>
    <div class="popup__body-title">Sign in</div>
    <div class="popup__body-subtitle">Log in to your personal account with access to the demo platform</div>

    <form class="popup__body-form" data-success="You have successfully logged in!">
      <div class="popup__body-form-area">
        <input type="email" name="email" autocomplete="email" placeholder="E-mail *" required />
      </div>
      <div class="popup__body-form-area">
        <input type="password" name="password" minlength="8" class="password-input" autocomplete="current-password" placeholder="Password *" required />
        <div class="password-eye">
          <span class="password-eye-open">
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 16 16">
              <path d="M16 8s-3-5.5-8-5.5S0 8 0 8s3 5.5 8 5.5S16 8 16 8M1.173 8a13 13 0 0 1 1.66-2.043C4.12 4.668 5.88 3.5 8 3.5s3.879 1.168 5.168 2.457A13 13 0 0 1 14.828 8q-.086.13-.195.288c-.335.48-.83 1.12-1.465 1.755C11.879 11.332 10.119 12.5 8 12.5s-3.879-1.168-5.168-2.457A13 13 0 0 1 1.172 8z" />
              <path d="M8 5.5a2.5 2.5 0 1 0 0 5 2.5 2.5 0 0 0 0-5M4.5 8a3.5 3.5 0 1 1 7 0 3.5 3.5 0 0 1-7 0" />
            </svg>
          </span>
          <span class="password-eye-close"><!-- closed eye SVG --></span>
        </div>
      </div>
      <div class="popup__body-form-help">
        <label><input type="checkbox" /><span></span>Remember me</label>
        <a href="javascript:void(0)">Forget password?</a>
      </div>
      <button type="submit" class="btn-gradient">Get started</button>
      <div class="form__loading"></div>
      <div class="form-status"></div>
    </form>

    <p class="popup__body-att">By continuing, you agree to our Privacy Policy.</p>
    <div class="popup__body-close popup-close"><img src="img/icons/x.svg" width="24" height="24" alt="Close icon" /></div>
    <div class="popup__blur"></div>
  </div>
</div>

<!-- 2. Registration Split Modal (700px: 40% aside / 60% form) -->
<div class="popup registration-popup" data-popup="registration-popup">
  <div class="popup__body registration-popup__body">
    <div class="popup__aside">
      <div class="popup__aside-title title">Create your Account</div>
      <div class="popup__aside-subtitle subtitle">Everything you need is already here.</div>
      <div class="popup__aside-image">
        <picture>
          <source srcset="img/popup-img.webp" type="image/webp" />
          <img src="img/popup-img.png" width="271" height="430" alt="background image" />
        </picture>
      </div>
    </div>

    <div class="popup__main">
      <div class="popup__body-title">Sign up</div>
      <form class="popup__body-form" data-success="You have successfully registered!">
        <div class="popup__body-form-area"><input type="text" name="first_name" autocomplete="given-name" placeholder="First name *" required /></div>
        <div class="popup__body-form-area"><input type="text" name="last_name" autocomplete="family-name" placeholder="Last name *" required /></div>
        <div class="popup__body-form-area"><input type="email" name="email" autocomplete="email" placeholder="E-mail *" required /></div>
        <div class="popup__body-form-area"><input type="text" name="telegram" placeholder="Telegram" /></div>
        <div class="popup__body-form-area">
          <input type="password" name="password" minlength="8" class="password-input" autocomplete="new-password" placeholder="Password *" aria-describedby="passwordHint" required />
          <div class="password-eye"><!-- .password-eye-open / .password-eye-close --></div>
        </div>
        <div id="passwordHint" class="popup__body-password-att">(min. 8 characters: A–Z, a–z, 0–9, symbols (!@#$%))</div>
        <button type="submit" class="btn-gradient">Get started</button>
        <div class="form__loading"></div>
        <div class="form-status"></div>
      </form>
      <p class="popup__body-att">By continuing, you agree to our Privacy Policy.</p>
      <div class="popup__blur"></div>
    </div>

    <div class="popup__body-close popup-close"><img src="img/icons/x.svg" width="24" height="24" alt="Close icon" /></div>
  </div>
</div>

<!-- 3. Unlock PRO Paywall Modal (765px Aurora Gradient Card) -->
<div class="popup unlock-popup" data-popup="unlock-popup">
  <div class="popup__body unlock-popup__body">
    <div class="unlock-popup__title">
      Unlock <span>PRO <img src="img/icons/vector.svg" width="14" height="22" alt="icon" /></span>
      features and content
    </div>

    <div class="unlock-popup__advantages">
      <div class="unlock-popup__advantage">
        <div class="unlock-popup__advantage-icon"><img src="img/icons/stars.svg" width="14" height="14" alt="" /></div>
        <div class="unlock-popup__advantage-text">All tools are unlimited</div>
      </div>
      <div class="unlock-popup__advantage">
        <div class="unlock-popup__advantage-icon"><img src="img/icons/clock.svg" width="14" height="14" alt="" /></div>
        <div class="unlock-popup__advantage-text">Priority in the queue</div>
      </div>
      <div class="unlock-popup__advantage">
        <div class="unlock-popup__advantage-icon"><img src="img/icons/download.svg" width="14" height="14" alt="" /></div>
        <div class="unlock-popup__advantage-text">Unlimited downloads</div>
      </div>
      <div class="unlock-popup__advantage">
        <div class="unlock-popup__advantage-icon"><img src="img/icons/window.svg" width="14" height="14" alt="" /></div>
        <div class="unlock-popup__advantage-text">All in one window</div>
      </div>
    </div>

    <div class="unlock-popup__price">
      <div class="unlock-popup__price-old"><s>$ 2500</s></div>
      <div class="unlock-popup__price-actual"><span>$ 89</span>/year</div>
    </div>

    <div class="unlock-popup__buttons">
      <a href="app.html" class="btn-grey">Get PRO</a>
      <button type="button" class="popup-close">Maybe later</button>
    </div>
  </div>
</div>
```

### Mobile Slide Drawer Activation State (`<= 980px`)
- Clicking `.menu__icon` toggles `.menu__icon.active`, `.menu__body.active`, and `body.no-scroll` (`html:has(body.no-scroll)` locks scroll and stops Lenis).
- `.menu__body` detaches from the desktop `50px` pill into a `position: fixed; width: 90%; height: 100%; border-radius: 0 20px 20px 0; box-shadow: none; padding: 40px` (`30px 20px` `<= 600px`) frosted slide-in panel revealing `.menu__body-panel` and `.menu__body-plan`.
