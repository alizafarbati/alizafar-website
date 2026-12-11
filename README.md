# Ali Zafar — AI Strategist & Digital Product Creator

[![Live Site](https://img.shields.io/badge/Live-alizafarbati.github.io%2Falizafar--website-d4a853?style=flat&logo=github)](https://alizafarbati.github.io/alizafar-website/)
[![GitHub](https://img.shields.io/badge/GitHub-alizafarbati-181717?style=flat&logo=github)](https://github.com/alizafarbati)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat)](#license)
[![No Build](https://img.shields.io/badge/build-none%20required-brightgreen?style=flat)](#quick-start)

> **Personal portfolio and brand website** — A responsive, single-page site showcasing AI strategy services, digital products, consulting, and educational content. Custom dark theme, glass-morphism UI, and scroll-driven animations. No framework, no build step.

---

## Live Demo

**→ [alizafarbati.github.io/alizafar-website](https://alizafarbati.github.io/alizafar-website/)**

---

## Features

- **Dark theme with gold/amber accents** — Premium, eye-friendly design with CSS custom properties for easy theming
- **Glass-morphism UI** — Frosted glass navigation, cards with backdrop blur, subtle border glows
- **Fully responsive** — Mobile-first layout adapts from 360px to 1920px+ screens
- **Smooth scroll animations** — Fade-in, slide-up, and staggered reveal effects on scroll
- **Live counter animations** — Stats and numbers animate into view when scrolled to
- **Custom cursor** — A trailing dot that enlarges over interactive elements (desktop only)
- **Mobile hamburger menu** — Animated slide-in menu with smooth transitions
- **Working contact + subscribe forms** — Client-side validation, then an auto-composed `mailto:` message. Works on static hosting with no backend or third-party form service
- **SEO optimized** — Open Graph, Twitter Cards, canonical URL, JSON-LD structured data, semantic HTML
- **Social preview card** — Committed 1200×630 `assets/og-image.png` so link previews render properly
- **Accessibility** — ARIA labels, roles, semantic landmarks, keyboard-navigable, `prefers-reduced-motion` support
- **Zero dependencies to install** — only Font Awesome and Google Fonts from CDN

---

## Tech Stack

| Technology | Purpose |
|:-----------|:--------|
| **HTML5** | Semantic markup, accessibility, JSON-LD structured data |
| **CSS3** | Custom properties, flexbox, grid, animations, glass-morphism, responsive design |
| **JavaScript (ES6+)** | DOM manipulation, Intersection Observer, event delegation, animation frames, `mailto:` form composition |
| **Font Awesome 6** | Social media and UI icons |
| **Google Fonts** | Cormorant Garamond (headings), DM Sans (body), DM Mono (labels) |
| **GitHub Pages** | Hosting and deployment |

---

## Project Structure

```
alizafar-website/
├── index.html          # Main HTML file (single-page portfolio)
├── style.css           # All styles — variables, layout, components, responsive
├── script.js           # All JS — menu, animations, counters, forms, cursor
├── assets/
│   └── og-image.png    # 1200×630 social preview card
├── README.md           # This file
├── LICENSE             # MIT License
├── SECURITY.md         # Security policy
└── .github/            # GitHub metadata (CODEOWNERS, CONTRIBUTING, SECURITY, workflows)
```

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/alizafarbati/alizafar-website.git
cd alizafar-website
```

### 2. Open in browser

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

No build step, no dependencies, no server required. For a local server (needed if you want `fetch`/CORS behaviour to match production):

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

### 3. Make changes

- Edit `index.html` to update content, services, products, testimonials
- Edit `style.css` to customize colors, spacing, typography
- Edit `script.js` to modify animations, form behavior, interactivity

---

## Form Behaviour

The site is fully static, so there is no backend to POST to. Instead, each form validates on the client and then composes a `mailto:` URL and opens the visitor's mail client with a pre-filled message — a real submission path with no server and no third-party form service.

| Form | Destination | Subject line |
|:-----|:------------|:-------------|
| Contact (`#contactForm`) | `alizafarbati@gmail.com` | `Website enquiry — <service>` |
| Free chapter (`.free-form`) | `alizafarbati@gmail.com` | `Free chapter request — Prompt Engineering Guide` |
| Newsletter (`.newsletter-form`) | `alizafarbati@gmail.com` | `Newsletter subscribe` |

To switch to a real form backend later, replace `openMailto(...)` in `script.js` with a `fetch()` POST and keep the existing validation block. The destination address lives in the single `CONTACT_EMAIL` constant at the top of section 6 in `script.js`.

---

## Customization Guide

### Theme Colors

All colors are defined as CSS custom properties in `:root`. Change the accent color by updating these variables:

```css
:root {
  --accent-gold: #d4a853;        /* Main accent */
  --accent-gold-light: #e8c47a;  /* Hover states */
  --accent-gold-dark: #b88930;   /* Active states */
  --bg-primary: #0b0b0f;         /* Page background */
  --text-primary: #f0eee6;       /* Main text */
}
```

### Content Updates

1. **Services** — Edit the `.service-card` blocks in `#services`
2. **Products** — Edit `.product-card` blocks in `#products` (update prices, descriptions, badge classes)
3. **Testimonials** — Edit `.testimonial-card` blocks
4. **Pricing** — Edit `.pricing-tier` blocks
5. **Blog** — Edit `.article-card` blocks; swap the `Coming soon` span for a real `<a href="...">` once posts exist

### Adding a Real Image

Replace the `.profile-placeholder` with an actual image:

```html
<div class="profile-circle">
  <img src="assets/ali-zafar.jpg" alt="Ali Zafar" style="width:100%;height:100%;object-fit:cover;border-radius:50%;">
</div>
```

### Regenerating the Social Preview Card

`assets/og-image.png` is 1200×630 (1.91:1). Keep that aspect ratio — platforms crop outside it. If you change the file, update `og:image` and `twitter:image` in `index.html` in the same commit.

---

## Deployment

### GitHub Pages

This site is published as a GitHub Pages **project site**:

| Setting | Value |
|:--------|:------|
| Source | Deploy from a branch |
| Branch | `main` |
| Folder | `/ (root)` |
| URL | `https://alizafarbati.github.io/alizafar-website/` |

1. Push to `main` on `alizafarbati/alizafar-website`
2. **Settings → Pages** → Deploy from branch: `main`, folder `/ (root)`
3. Site is live at the URL above within a minute or two

> Because the repository is not named `<username>.github.io`, Pages serves it from a `/<repo>/` subpath. All metadata in `index.html` already uses the full subpath URL, so canonical links and previews stay correct.

### Custom Domain

1. Add a `CNAME` file containing only your domain (e.g. `alizafar.com`)
2. Configure DNS `A` records to GitHub Pages IPs (`185.199.108.153`, `.109.153`, `.110.153`, `.111.153`) or a `CNAME` record to `alizafarbati.github.io`
3. Enable **Enforce HTTPS** in **Settings → Pages**

---

## Browser Support

| Browser | Support |
|:--------|:--------|
| Chrome 80+ | Full |
| Firefox 75+ | Full |
| Safari 13+ | Full |
| Edge 80+ | Full |
| Opera 67+ | Full |
| iOS Safari 13+ | Full (touch cursor hidden) |
| Android Chrome 80+ | Full (touch cursor hidden) |

---

## Accessibility

- Semantic HTML5 landmarks (`<nav>`, `<section>`, `<footer>`)
- ARIA roles and labels on interactive elements
- Keyboard-navigable navigation
- Form validation with clear error states
- `prefers-reduced-motion` media query
- High contrast text on dark backgrounds
- Focus visible styles on form elements

---

## Performance Optimizations

- Deferred JavaScript loading (`DOMContentLoaded`)
- Debounced/resource-efficient scroll handlers
- Intersection Observer for animations (avoids layout thrashing)
- CSS animations over JS where possible
- No external dependencies except Font Awesome and Google Fonts

---

## License

This project is open source under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## Connect

- **GitHub**: [@alizafarbati](https://github.com/alizafarbati)
- **LinkedIn**: [Ali Zafar](https://linkedin.com/in/alizafar)
- **Instagram**: [@frames.by.alizafar](https://instagram.com/frames.by.alizafar)
- **YouTube**: [@alizafar780](https://youtube.com/@alizafar780)
- **Email**: [alizafarbati@gmail.com](mailto:alizafarbati@gmail.com)

---

<p align="center">
  <sub>Built with AI tools · Islamabad, Pakistan 🇵🇰</sub>
</p>
