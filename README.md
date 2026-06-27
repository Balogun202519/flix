# Fluxa Landing Page

A responsive landing page for **Fluxa** — a universal financial card combining crypto wallets, local bank accounts, and payment cards into one seamless experience.

---

## 📁 File Structure

```
fluxa/
├── fluxa-split.html   # Main HTML file (markup only)
├── fluxa.css          # All styles
├── fluxa.js           # All JavaScript (carousel, FAQ, scroll reveal)
└── README.md          # This file
```

> Keep all four files in the **same folder** so the HTML can correctly load the CSS and JS.

---

## 🖥️ Sections

| Section | Description |
|---|---|
| **Nav** | Fixed top bar with logo, links, CTA button, hamburger on mobile |
| **Hero** | Sky-blue gradient, metallic hand holding fanned cards, CTA buttons |
| **Partners** | Horizontally scrolling partner logos (Coinbase, Visa, Phantom…) |
| **Two Financial Systems** | Dark section with morphing sculpture and "Join Waitlist" CTA |
| **How It Works** | Auto-sliding carousel with 4 steps |
| **One Card** | Balance widget, linked accounts chip, hand visual + text box |
| **Built For** | Large typographic list of target audiences + animated security tags |
| **Secure by Design** | Security infrastructure overview |
| **Manage All In One Place** | Dark card display + App Store / Google Play buttons |
| **Future of Finance** | Bold text section with Fluxa badge |
| **Built For the Future of Money** | Phone mockup with live app UI + Watch Demo button |
| **FAQ** | Accordion with open/close animation |
| **Footer** | Logo, tagline, social icons, 4-column links grid |

---

## ✨ Features

- **Mobile-first** responsive design matching Figma specs for both mobile and desktop
- **Auto-sliding carousel** (How It Works) — advances every 3s, pauses on hover, supports drag/swipe and keyboard arrows
- **Scroll reveal** animations on all major elements
- **Animated security tags** — two rows scrolling in opposite directions
- **Morphing sculpture** — CSS `border-radius` animation
- **FAQ accordion** — click to open/close, only one open at a time
- **Floating widgets** — balance card and linked accounts chip with subtle float animation

---

## 🚀 Usage

1. Download all four files into the same folder.
2. Open `fluxa-split.html` in any modern browser — no build step or server required.
3. For live editing, use VS Code with the **Live Server** extension.

---

## 🎨 Design Tokens

| Token | Value |
|---|---|
| Primary green | `#b8ff45` |
| Black | `#0a0a0a` |
| Sky blue (hero) | `#5bc8f5` |
| Blue accent | `#3b82f6` |
| Body font | Inter (Google Fonts) |

---

## 🛠️ Customisation Tips

- **Colors** — change `--green`, `--blue` etc. in the `:root` block at the top of `fluxa.css`
- **Carousel speed** — change `AUTO_DELAY` (ms) in `fluxa.js`
- **Card numbers** — search for `2346 8734 9001 5241` in the HTML and replace
- **Partner logos** — update the `.partners` section in the HTML with real SVG logos

---

## 🖼️ Image Assets

The following image assets are included in the project and should be kept in the **same folder** as the HTML file.

---

### `fluxa.png` — Fluxa Logo / Card Icon
![fluxa](fluxa.png)

The Fluxa brand icon showing stacked green and light-blue cards at an angle. Used as the logo mark in the nav, footer, and any branded contexts.

**Usage:**
```html
<img src="fluxa.png" alt="Fluxa" width="80" />
```

---

### `footer-art.png` — Footer Art (Large, High-res)
![footer-art](footer-art.png)

A large high-resolution stipple/dot-art illustration of fanned payment cards rendered in a pointillist style. Ideal for use as a decorative background element in the footer or hero on desktop.

**Usage:**
```html
<img src="footer-art.png" alt="" aria-hidden="true" class="footer-illustration" />
```

---

### `footer-art1.png` — Footer Art (Medium)
![footer-art1](footer-art1.png)

A medium-resolution version of the same stipple card illustration. Best suited for tablet breakpoints or secondary decorative placements where a lighter file size is preferred.

**Usage:**
```html
<img src="footer-art1.png" alt="" aria-hidden="true" class="footer-illustration" />
```

---

### `footer-art2.png` — Footer Art (Small / Compact)
![footer-art2](footer-art2.png)

A compact version of the stipple card illustration with a tighter crop. Ideal for mobile breakpoints or smaller decorative spots.

**Usage:**
```html
<img src="footer-art2.png" alt="" aria-hidden="true" class="footer-illustration" />
```

---

### Responsive Asset Swap (recommended)

Use `<picture>` to serve the right size at each breakpoint:

```html
<picture>
  <source media="(min-width: 1024px)" srcset="footer-art.png" />
  <source media="(min-width: 640px)"  srcset="footer-art1.png" />
  <img src="footer-art2.png" alt="" aria-hidden="true" />
</picture>
```

---

## 🌐 Browser Support

Works in all modern browsers: Chrome, Firefox, Safari, Edge.  
Requires no external libraries — only Google Fonts loaded via CDN.
