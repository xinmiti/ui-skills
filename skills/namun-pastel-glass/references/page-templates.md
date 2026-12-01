# Namun Multi-Page HTML Skeletons (`v0.2.0` · 4 Page Archetypes)

Complete structural DOM blueprints covering all 15 verified Namun templates (`1164px` `.container-xl` shell).

---

## 0. Shared Global Shell (Header, Sticky Clone, Mobile Drawer, Search Popup, Footer)

```html
<header class="header-default mt-30">
  <div class="container-xl">
    <nav class="navbar navbar-expand-lg d-flex bg-blur-white border border-white px-20 py-0 rounded-3">
      <a class="navbar-brand" href="index.html">
        <img src="images/logo-default.svg" class="logo-default" alt="Namun" />
        <img src="images/logo-light.svg" class="logo-light" alt="Namun" />
      </a>
      <ul class="navbar-nav mx-auto">
        <li class="nav-item dropdown active">
          <a class="nav-link dropdown-toggle" href="index.html">Home</a>
          <ul class="dropdown-menu">
            <li><a class="dropdown-item" href="index.html">Magazine</a></li>
            <li><a class="dropdown-item" href="personal.html">Personal</a></li>
            <li><a class="dropdown-item" href="freebies.html">Freebies</a></li>
          </ul>
        </li>
        <li class="nav-item dropdown">
          <a class="nav-link dropdown-toggle" href="#">Features</a>
          <ul class="dropdown-menu">
            <li class="dropdown">
              <a class="dropdown-item" href="#">Post Layouts</a>
              <ul class="dropdown-menu">
                <li><a class="dropdown-item" href="post-classic.html">Classic</a></li>
                <li><a class="dropdown-item" href="post-wide.html">Wide Cover</a></li>
                <li><a class="dropdown-item" href="post-full.html">Full Width</a></li>
              </ul>
            </li>
            <li class="dropdown">
              <a class="dropdown-item" href="#">Post Formats</a>
              <ul class="dropdown-menu">
                <li><a class="dropdown-item" href="post-classic.html">Standard</a></li>
                <li><a class="dropdown-item" href="post-gallery.html">Gallery</a></li>
                <li><a class="dropdown-item" href="post-video.html">Video</a></li>
                <li><a class="dropdown-item" href="post-audio.html">Audio</a></li>
              </ul>
            </li>
            <li><a class="dropdown-item" href="author.html">Author Page</a></li>
            <li><a class="dropdown-item" href="category.html">Category Page</a></li>
            <li><a class="dropdown-item" href="contact.html">Contact Page</a></li>
            <li><a class="dropdown-item" href="style-guide.html">Style Guide</a></li>
            <li><a class="dropdown-item" href="404.html">404 Page</a></li>
          </ul>
        </li>
        <li class="nav-item dropdown">
          <a class="nav-link dropdown-toggle" href="category.html">Categories</a>
          <ul class="dropdown-menu">
            <li><a class="dropdown-item" href="category.html">Articles</a></li>
            <li><a class="dropdown-item" href="category.html">Podcast</a></li>
            <li><a class="dropdown-item" href="category.html">Interview</a></li>
            <li><a class="dropdown-item" href="category.html">Lifestyle</a></li>
          </ul>
        </li>
        <li class="nav-item"><a class="nav-link" href="category.html">Podcast</a></li>
        <li class="nav-item"><a class="nav-link" href="contact.html">Contact</a></li>
      </ul>
      <div class="d-flex align-items-center">
        <button class="style-switcher-light icon-button" type="button"><i class="gg-moon"></i></button>
        <button class="style-switcher-dark icon-button" type="button"><i class="gg-sun"></i></button>
        <button class="search-button icon-button ms-2" type="button"><i class="gg-search"></i></button>
        <button id="subscribe" class="btn btn-primary d-none d-lg-block ms-4" type="button">Subscribe</button>
        <button class="menu-toggle d-lg-none ms-2" type="button"><span></span><span></span><span></span></button>
      </div>
    </nav>
  </div>
</header>

<!-- Search Overlay (.visible) & Mobile Drawer (.open) -->
<div class="search-popup position-fixed h-100 w-100 top-0 start-0">
  <button type="button" class="btn-close position-absolute" style="top: 25px; right: 25px;" aria-label="Close"></button>
  <div class="search-content position-absolute top-50 start-50 translate-middle">
    <h3 class="mb-20">Press ESC to close</h3>
    <form class="d-flex search-form">
      <input class="form-control me-2" type="search" placeholder="Search anything ..." />
      <button class="btn btn-primary" type="submit"><i class="gg-search"></i></button>
    </form>
  </div>
</div>

<div class="mobile-navbar">
  <button type="button" class="btn-close" aria-label="Close"></button>
  <nav class="w-100">
    <ul class="vertical-menu list-unstyled mb-0">
      <li class="active">
        <a href="index.html">Home</a><i class="gg-chevron-down-o switch"></i>
        <ul class="submenu list-unstyled">
          <li><a href="index.html">Magazine</a></li>
          <li><a href="personal.html">Personal</a></li>
          <li><a href="freebies.html">Freebies</a></li>
        </ul>
      </li>
    </ul>
  </nav>
</div>

<!-- 3-Column Footer -->
<footer class="mt-40">
  <div class="container-xl">
    <div class="footer-inner bg-blur-white border border-white py-30 rounded-3">
      <div class="footer-widgets">
        <div class="row g-0">
          <div class="col-md-4 widget px-30"><!-- Most Recent .post-sm list --></div>
          <div class="col-md-4 widget px-30"><!-- Lifestyle .post-sm list --></div>
          <div class="col-md-4 widget px-30"><!-- Quick Links ul.styled-list --></div>
        </div>
      </div>
      <div class="footer-bottom d-flex justify-content-between align-items-center px-30 pt-20">
        <span class="footer-copyright">© Copyright Namun.</span>
        <ul class="social-icons-simple list-inline mb-0">...</ul>
      </div>
    </div>
  </div>
</footer>
```

---

## 1. Archetype 1 — Home Variants (`index.html`, `personal.html`, `freebies.html`)

### `index.html` (Magazine: `8:4` Hero → `3-Col` Grid → `8:4` `.post-list` + Sidebar)

```html
<!-- 1. Asymmetric 8:4 Hero Split -->
<section class="mt-30">
  <div class="container-xl">
    <div class="row g-3">
      <div class="col-lg-8">
        <div class="bg-blur-white border border-white p-20 rounded-3 position-relative">
          <div class="post-featured-lg-slider">
            <article class="post post-featured-lg position-relative overflow-hidden rounded-3 border border-white">
              <img src="..." class="w-100 h-100 object-fit-cover" alt="..." />
              <div class="post-details p-20">
                <a class="category-badge purple mb-2" href="category.html">Lifestyle</a>
                <h2 class="post-title"><a href="post-classic.html">...</a></h2>
                <div class="post-author d-flex align-items-center"><!-- 40x40 avatar + meta --></div>
              </div>
            </article>
          </div>
          <div class="slick-arrows-absolute d-flex gap-2">
            <button class="slick-prev-inline" type="button"></button>
            <button class="slick-next-inline" type="button"></button>
          </div>
        </div>
      </div>
      <div class="col-lg-4">
        <div class="bg-blur-white border border-white p-20 rounded-3 h-100">
          <h4 class="section-title mb-20">Trending</h4>
          <!-- Plain .post.post-sm items (75x75px .thumb, NO .counter badge) -->
        </div>
      </div>
    </div>
  </div>
</section>

<!-- 2. 3-Column Editorial Gallery -->
<section class="mt-40">
  <div class="container-xl">
    <div class="d-flex justify-content-between align-items-end mb-20">
      <h4 class="section-title mb-0">Editor's Pick</h4>
      <div class="d-flex align-items-center gap-2"><!-- filter links + inline arrows --></div>
    </div>
    <div class="row g-3">
      <div class="col-sm-6 col-md-4"><!-- .post.post-grid --></div>
    </div>
  </div>
</section>

<!-- 3. 8:4 Horizontal Media Feed + Sticky Sidebar -->
<section class="mt-40">
  <div class="container-xl">
    <div class="row g-3">
      <div class="col-lg-8">
        <div class="post-list-wrap">
          <article class="post post-list d-sm-flex bg-blur-white border border-white p-20 rounded-3">
            <div class="thumb rounded-3 border border-white position-relative">
              <a class="category-badge blue position-absolute" style="top: 15px; left: 15px;" href="category.html">Articles</a>
              <img src="..." class="w-100 h-100 object-fit-cover" alt="..." />
            </div>
            <div class="details ms-sm-3 ms-0 mt-sm-0 mt-3">
              <div class="post-author inline d-flex align-items-center mb-2">
                <a class="author-thumb rounded-circle border border-white overflow-hidden" href="author.html"><img src="..." alt="..." /></a>
                <a class="name d-inline ms-2" href="author.html">Emily Smith</a>
                <span class="text-small text-gray">1 day ago</span>
              </div>
              <h4 class="post-title mb-20"><a href="post-classic.html">...</a></h4>
              <p class="excerpt">...</p>
              <ul class="post-meta list-inline mb-0">...</ul>
            </div>
          </article>
        </div>
      </div>
      <div class="col-lg-4"><!-- .sticky-sidebar (see Archetype 3) --></div>
    </div>
  </div>
</section>
```

### `personal.html` & `freebies.html` Deltas

- **`personal.html`**: Full-width `1098×520px` `.post-featured-lg` slider across `.col-12` → `8:4` split with `2-col` `.col-sm-6` `.post-grid` on left and single-author `Emily Smith` widget (`62×62px`) on right.
- **`freebies.html`**: Centered `.cta` hero (`<div class="cta-content" style="max-width:650px"><h1 class="mb-20">...</h1><p class="fs-20">...</p></div>`) → full-width `3-col` `.row.g-3 > .col-sm-6.col-md-4` (`.post-grid`), NO sidebar and NO pagination.

---

## 2. Archetype 2 — Long-Form Detail & Media Pages

*(Note: NONE of the 6 detail pages render `.breadcrumb`.)*

### `post-classic.html` (Baseline `8:4` Article + Share + Prev/Next + Bio + Comments + Form)

```html
<section class="mt-40">
  <div class="container-xl">
    <div class="row g-3">
      <div class="col-lg-8">
        <!-- Main Article Card -->
        <article class="post-single bg-blur-white border border-white p-20 rounded-3">
          <a class="category-badge purple mb-4" href="category.html">Lifestyle</a>
          <h1 class="post-title">...</h1>
          <div class="d-flex flex-wrap justify-content-between align-items-center my-3">
            <div class="post-author d-flex align-items-center"><!-- 40x40px avatar + name/date --></div>
            <ul class="post-meta list-inline mb-0"><!-- 5 min · 1.3k views · 3 comments --></ul>
          </div>
          <div class="overflow-hidden rounded-3 border border-white">
            <img src="..." class="w-100" alt="..." />
          </div>
          <div class="content mt-4">
            <p>...</p>
            <h2>...</h2>
            <blockquote class="blockquote"><p>...</p><cite>...</cite></blockquote>
            <figure class="figure"><img src="..." class="figure-img img-fluid rounded-3" alt="..." /><figcaption class="figure-caption text-center">...</figcaption></figure>
            <hr class="white" />
            <table class="table table-striped">...</table>
          </div>
          <div class="post-tags mt-20">
            <a class="tags" href="category.html">#Design</a>
          </div>
        </article>

        <!-- Share & Permalink Copy Bar -->
        <div class="bg-blur-white border border-white p-20 mt-20 rounded-3 d-flex flex-wrap justify-content-between align-items-center gap-3">
          <ul class="social-icons-square lg list-inline mb-0">...</ul>
          <div class="d-flex align-items-center">
            <input class="form-control form-control-sm me-1 permalink-input user-select-all" type="text" value="https://..." disabled readonly />
            <button class="btn btn-icon copy-button" type="button"><i class="gg-path-trim"></i></button>
          </div>
        </div>

        <!-- Prev / Next Cards -->
        <div class="row g-3 mt-20">
          <div class="col-sm-6">
            <div class="bg-blur-white border border-white p-20 rounded-3">
              <div class="post post-sm d-flex align-items-center">
                <div class="thumb me-3"><img src="..." class="w-100 h-100 object-fit-cover" alt="..." /></div>
                <div class="post-details"><span class="text-small">Previous Post</span><h4 class="post-title mb-0"><a href="#">...</a></h4></div>
              </div>
            </div>
          </div>
          <div class="col-sm-6">
            <div class="bg-blur-white border border-white p-20 rounded-3">
              <div class="post post-sm d-flex align-items-center justify-content-end">
                <div class="post-details text-end pr-10"><span class="text-small">Next Post</span><h4 class="post-title mb-0"><a href="#">...</a></h4></div>
                <div class="thumb ms-3"><img src="..." class="w-100 h-100 object-fit-cover" alt="..." /></div>
              </div>
            </div>
          </div>
        </div>

        <!-- Author Bio Card -->
        <div class="bg-blur-white border border-white p-20 rounded-3 mt-20">
          <div class="row align-items-center">
            <div class="col-sm-2"><img src="images/author-100.png" class="rounded-circle border border-white w-100" alt="Author" /></div>
            <div class="col-sm-10">
              <h4 class="fs-18 mb-1">Emily Smith</h4>
              <span class="fs-14 text-gray d-block">Author &amp; Editor</span>
              <p class="mt-10 mb-0">...</p>
              <ul class="social-icons-text list-inline mt-10 mb-0 p-0">...</ul>
            </div>
          </div>
        </div>

        <!-- Nested Comments -->
        <div class="mt-40">
          <h4 class="section-title mb-20">Comments (3)</h4>
          <div class="bg-blur-white border border-white p-20 rounded-3">
            <ul class="comments list-unstyled mb-0">
              <li class="comment">
                <div class="d-flex">
                  <div class="thumb mr-20"><img src="..." class="rounded-circle border border-white" width="64" height="62" alt="..." /></div>
                  <div class="details">
                    <h6 class="name mb-1">...</h6>
                    <span class="text-gray text-small">...</span>
                    <p class="my-10">...</p>
                    <a class="btn btn-primary btn-sm" href="#comment-form">Reply</a>
                  </div>
                </div>
                <ul class="children list-unstyled">
                  <li class="comment"><!-- Nested reply indented padding-left: 80px --></li>
                </ul>
              </li>
            </ul>
          </div>
        </div>

        <!-- Leave a Reply -->
        <div class="mt-40">
          <h4 class="section-title mb-20">Leave a Reply</h4>
          <div class="bg-blur-white border border-white p-20 rounded-3">
            <form id="comment-form" class="comment-form">
              <div class="row g-3">
                <div class="col-md-12"><textarea class="form-control" rows="4" placeholder="Your comment here..."></textarea></div>
                <div class="col-md-6"><input class="form-control" type="email" placeholder="Email address" /></div>
                <div class="col-md-6"><input class="form-control" type="url" placeholder="Website" /></div>
                <div class="col-md-12"><input class="form-control" type="text" placeholder="Your name" /></div>
                <div class="col-md-12"><button id="submit" class="btn btn-primary" type="submit">Submit</button></div>
              </div>
            </form>
          </div>
        </div>
      </div>

      <div class="col-lg-4"><!-- .sticky-sidebar --></div>
    </div>
  </div>
</section>
```

### Detail Layout & Media Deltas

- **`post-wide.html`**: Hoists header + cover image into full-width top `.post-single.bg-blur-white.border.border-white.p-20.rounded-3.mb-20` above `.row.g-3`; cover image sits beneath `.overlay-post` + `.post-wide-meta`.
- **`post-full.html`**: Drops `.row.g-3` and `.col-lg-4`; wraps full `1140px` `.post-single` inside `.post-full`, centering header, media, and prose inside `.content-wrapper` (`max-width: 715px`).
- **`post-gallery.html`**: Replaces static cover with Slick slider inside `.overflow-hidden.rounded-3.border.border-white` (`30×30px` `#c5a4f8` arrows + `10×10px` dots).
- **`post-video.html`**: Replaces static cover with `<div class="videoWrapper mb-4"><iframe ...></iframe></div>`.
- **`post-audio.html`**: Replaces static cover with `<div class="audioWrapper mb-4"><iframe height="232" ...></iframe></div>`.

---

## 3. Archetype 3 — Archive, Author Profile & 7-Widget Sidebar

```html
<!-- Category Page Header (transparent, NO .bg-blur-white box, NO post count badge) -->
<section class="mt-30 page-header">
  <div class="container-xl">
    <h1 class="section-title mb-20">Podcast</h1>
    <nav style="--bs-breadcrumb-divider: '—';" aria-label="breadcrumb">
      <ol class="breadcrumb">
        <li class="breadcrumb-item"><a href="index.html">Home</a></li>
        <li class="breadcrumb-item active" aria-current="page">Podcast</li>
      </ol>
    </nav>
  </div>
</section>

<!-- Main 8:4 Archive Section -->
<section class="mt-30">
  <div class="container-xl">
    <div class="row g-3">
      <div class="col-lg-8">
        <!-- author.html ONLY: omits .page-header above and opens with Author Profile Card -->
        <!--
        <div class="bg-blur-white border border-white p-20 rounded-3 mb-20">
          <div class="row">
            <div class="col-sm-2"><img src="images/author-100.png" class="rounded-circle border border-white" width="99" height="99" alt="Emily Smith" /></div>
            <div class="col-sm-10">
              <h4 class="fs-18 mb-1 mt-3 mt-sm-0">Emily Smith</h4>
              <span class="fs-14 text-gray d-block">Author &amp; Editor</span>
              <p class="mt-10 mb-0">...</p>
              <ul class="social-icons-text list-inline mt-10 mb-0 p-0">...</ul>
            </div>
          </div>
        </div>
        -->

        <!-- 2-Column Equal-Height Post Grid (no masonry) -->
        <div class="row g-3">
          <div class="col-sm-6">
            <article class="post post-grid bg-blur-white border border-white p-20 rounded-3">
              <div class="post-header d-flex align-items-center mb-20"><!-- 40x40 avatar + name + date --></div>
              <div class="thumb rounded-3 border border-white position-relative overflow-hidden">
                <a class="category-badge purple position-absolute" style="top: 15px; left: 15px;" href="category.html">Podcast</a>
                <img src="..." class="w-100" alt="..." />
                <!-- Video/audio cards add .play-button + .play-time -->
              </div>
              <h4 class="post-title mt-20"><a href="post-classic.html">...</a></h4>
              <ul class="post-meta text-small text-gray list-inline mt-20 mb-0">...</ul>
            </article>
          </div>
        </div>

        <!-- Pagination (35x35px frosted squares) -->
        <nav class="mt-40" aria-label="Page navigation">
          <ul class="pagination justify-content-center">
            <li class="page-item"><a class="page-link bg-blur-white border border-white rounded-1" href="#"><i class="gg-chevron-left"></i></a></li>
            <li class="page-item active"><a class="page-link bg-blur-white border border-white rounded-1" href="#">1</a></li>
            <li class="page-item"><a class="page-link bg-blur-white border border-white rounded-1" href="#">2</a></li>
            <li class="page-item"><a class="page-link bg-blur-white border border-white rounded-1" href="#"><i class="gg-chevron-right"></i></a></li>
          </ul>
        </nav>
      </div>

      <!-- Complete 7-Widget Sticky Sidebar -->
      <div class="col-lg-4">
        <div class="sticky-sidebar">
          <!-- 1. Search -->
          <div class="widget bg-blur-white border border-white p-20 rounded-3">
            <form class="search-form">
              <div class="input-group">
                <input class="form-control" type="search" placeholder="Search anything ..." />
                <button class="btn btn-primary" type="submit">Search</button>
              </div>
            </form>
          </div>
          <!-- 2. Single Author Bio (62x62px) OR About Us (4 overlapping avatars with margin-left: -15px) -->
          <div class="widget bg-blur-white border border-white p-20 rounded-3">
            <h5 class="widget-title mb-20">About Us</h5>
            <div class="about-author-thumbs mb-20">
              <a class="d-inline-block position-relative z-3" href="author.html"><img class="rounded-circle border border-white" src="images/author-md-1.png" alt="" /></a>
              <a class="d-inline-block position-relative z-2" href="author.html"><img class="rounded-circle border border-white" src="images/author-md-2.png" alt="" /></a>
              <a class="d-inline-block position-relative z-1" href="author.html"><img class="rounded-circle border border-white" src="images/author-md-3.png" alt="" /></a>
              <a class="d-inline-block position-relative z-0" href="author.html"><img class="rounded-circle border border-white" src="images/author-md-4.png" alt="" /></a>
            </div>
            <p class="mb-20">...</p>
            <ul class="social-icons-text list-inline m-0 p-0">...</ul>
          </div>
          <!-- 3. Most Popular (3x .post.post-sm.counter -> 1, 2, 3) -->
          <div class="widget bg-blur-white border border-white p-20 rounded-3">
            <h5 class="widget-title mb-20">Most Popular</h5>
            <article class="post post-sm counter d-flex align-items-center mb-20">
              <div class="thumb me-3"><img src="..." class="w-100 h-100 object-fit-cover" alt="..." /></div>
              <div class="post-details"><h4 class="post-title"><a href="post-classic.html">...</a></h4><span class="text-small text-gray">1 day ago</span></div>
            </article>
          </div>
          <!-- 4. Sponsored Ad (plain .widget, NO glass/border) -->
          <div class="widget">
            <a href="#"><img src="images/ads-widget.png" class="rounded-3 w-100" alt="Sponsored" /></a>
          </div>
          <!-- 5. Topics (ul.styled-list with 17x17px #c5a4f8 circles + right count) -->
          <div class="widget bg-blur-white border border-white p-20 rounded-3">
            <h5 class="widget-title mb-20">Topics</h5>
            <ul class="styled-list list-unstyled mb-0">
              <li><a href="category.html">Articles</a><span class="text-small text-gray position-absolute top-0 end-0 mt-1">(5)</span></li>
            </ul>
          </div>
          <!-- 6. Meet Authors (Slick 1-slide carousel + 10x10px dots) -->
          <div class="widget bg-blur-white border border-white p-20 rounded-3">
            <h5 class="widget-title mb-20">Meet Authors</h5>
            <div class="widget-authors-wrap"><!-- .widget-author slides --></div>
          </div>
          <!-- 7. Tag Clouds -->
          <div class="widget bg-blur-white border border-white p-20 rounded-3">
            <h5 class="widget-title mb-20">Tag Clouds</h5>
            <a class="tags" href="category.html">Design</a>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
```

---

## 4. Archetype 4 — Utility Pages (`contact.html`, `404.html`, `style-guide.html`, `privacy-policy.html`)

### `contact.html` (`8:4` Contact Form + About Us Card)

```html
<!-- Preceded by .mt-30.page-header ("Contact") -->
<section class="mt-40">
  <div class="container-xl">
    <div class="row g-3">
      <div class="col-lg-8">
        <div class="bg-blur-white border border-white p-20 rounded-3">
          <h5 class="mb-4">Talk with Us</h5>
          <p>...</p>
          <form id="contact-form" class="contact-form">
            <div class="row">
              <div class="col-md-6 mb-20"><input class="form-control" type="text" placeholder="Your name" /></div>
              <div class="col-md-6 mb-20"><input class="form-control" type="email" placeholder="Email address" /></div>
              <div class="col-md-12 mb-20"><input class="form-control" type="text" placeholder="Subject" /></div>
              <div class="col-md-12 mb-20"><textarea id="InputMessage" class="form-control" rows="4" placeholder="Your message here..."></textarea></div>
              <div class="col-md-12"><button id="submit" class="btn btn-primary w-100" type="submit">Send Message</button></div>
            </div>
          </form>
        </div>
      </div>
      <div class="col-lg-4">
        <div class="widget bg-blur-white p-20 border border-white rounded-3 mb-0"><!-- About Us overlapping avatars --></div>
      </div>
    </div>
  </div>
</section>
```

### `404.html` (No `.page-header`)

```html
<section class="mt-30">
  <div class="container-xl">
    <div class="not-found text-center bg-blur-white border border-white py-100 px-20 rounded-3">
      <h1 class="mb-20 fs-60">Oops!</h1>
      <p>The page you are looking for was moved, removed, or does not exist.</p>
      <form class="d-flex search-form-404 mx-auto mb-20" style="max-width: 404px;">
        <input class="form-control me-2" type="search" placeholder="Search anything ..." />
        <button class="btn btn-primary" type="submit"><i class="gg-search"></i></button>
      </form>
      <a class="btn btn-primary" href="index.html">Return to Home</a>
    </div>
  </div>
</section>
```

### `style-guide.html` & `privacy-policy.html` (`1140px` Single Frosted Card)

```html
<!-- Preceded by .mt-30.page-header -->
<section class="mt-30">
  <div class="container-xl">
    <div class="bg-blur-white border border-white p-20 rounded-3">
      <!-- style-guide.html: h1-h6 (36/28/24/20/18/16px), Bootstrap grid columns, .table, .accordion -->
      <!-- privacy-policy.html: p, h4.mb-20.mt-40, strong (#333), ul (list-style-type: circle) -->
    </div>
  </div>
</section>
```
