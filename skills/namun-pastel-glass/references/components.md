# Namun Reference Components

## 1. Fixed 45° Pastel Backdrop & Floating 72px Glass Navbar

```css
.namun-backdrop {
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

.namun-glass {
  background-color: rgba(255, 255, 255, 0.34);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid #ffffff;
  border-radius: 8px;
  box-shadow: none;
}

.namun-navbar {
  min-height: 72px;
  padding: 0 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
```

## 2. Diagonal Shimmer Primary Button & Pastel Category Badge

```css
.namun-btn {
  position: relative;
  overflow: hidden;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 9px 22px;
  border-radius: 5px;
  border: 0;
  background-color: #c5a4f8;
  color: #ffffff;
  font-family: "Jost", sans-serif;
  font-size: 14px;
  font-weight: 400;
  cursor: pointer;
}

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

.namun-btn:hover::before,
.namun-badge:hover::before {
  transform: translate3d(100%, 0, 0);
}
```

## 3. Section Heading Underline & Title Hover Sweep

```css
.namun-section-heading {
  position: relative;
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 22px;
  font-weight: 600;
  color: #333333;
  padding-bottom: 14px;
}

.namun-section-heading::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: 0;
  width: 30px;
  height: 1.5px;
  background-color: #c5a4f8;
}

.namun-link-sweep {
  background-image: linear-gradient(transparent calc(100% - 1px), currentColor 1px);
  background-repeat: no-repeat;
  background-size: 0 100%;
  transition: background-size 0.3s ease-in-out;
}

.namun-card:hover .namun-link-sweep {
  background-size: 100% 100%;
}
```
