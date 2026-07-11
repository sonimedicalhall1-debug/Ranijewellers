# Rani Jewellers — Website

A premium, production-ready static website for **Rani Jewellers**, a jewellery showroom in Sitapur, Chhattisgarh.

> *"Crafting Elegance, Celebrating You"*

## What's inside

```
rani-jewellers/
├── index.html          Homepage — hero, collections, featured carousel, why-us, testimonials, gallery, map
├── about.html           Brand story, values, team
├── collections.html     Overview of every category (gold, silver, diamond, bridal, temple, daily, kids, men's, custom)
├── gold.html             22K/18K gold product grid with filters
├── silver.html           925 silver product grid with filters
├── diamond.html          Certified diamond product grid with filters
├── bridal.html            Bridal sets product grid with filters
├── gallery.html          Showroom + Instagram-style masonry gallery with lightbox
├── contact.html          Contact form, showroom details, embedded map
├── css/style.css         Full design system (tokens, components, responsive rules)
├── js/script.js          Preloader, nav, mega menu, carousels, testimonials, FAQ, lightbox, quick view, forms
├── images/               Logo, favicons, and a custom gold line-art icon set (images/icons/)
├── robots.txt
├── sitemap.xml
├── site.webmanifest
└── README.md
```

## Design system

| Token | Value |
|---|---|
| Background | `#FFFFFF` |
| Primary Gold | `#C8A24C` |
| Dark Gold | `#A57C1B` |
| Text | `#111111` |
| Secondary Text | `#666666` |
| Border | `#ECECEC` |
| Accent | `#F7F3EA` |
| Headings | Cormorant Garamond |
| Body / UI | Poppins |

All colors and spacing are defined as CSS custom properties at the top of `css/style.css`, so re-theming is a matter of editing one block.

### Product imagery
Since no licensed studio photography was supplied, product and category imagery uses a **custom-drawn, gold-gradient line-art icon set** (`images/icons/*.svg`) — rings, necklaces, bangles, earrings, diamonds, mangalsutra and bridal sets — echoing the crown-and-diamond motif in the Rani Jewellers logo. Swap any `<img src="images/icons/....svg">` for real product photography at any time; the layout, aspect ratios and hover effects are already built for it.

## Features implemented

- Sticky glassmorphism navbar with mega menu, scroll state, mobile drawer, and search overlay
- Cinematic dark hero with animated gold motif, animated counters, and scroll indicator
- Auto-scrolling brand marquee
- Category grid, featured product carousel (drag/scroll + buttons), latest arrivals grid
- "Why Choose Us" section with animated stat counters
- Testimonial slider with dots + auto-rotate
- Instagram-style gallery grid and full masonry gallery page, both with lightbox
- FAQ accordion
- WhatsApp floating button + WhatsApp CTA banner
- Newsletter and contact forms with front-end validation (no backend — wire up to your form handler / Formspree / Google Sheets of choice)
- Embedded Google Map
- Back-to-top button
- Quick View product modal
- Full SEO: meta tags, Open Graph, Twitter Cards, JSON-LD `JewelryStore` schema, canonical URLs, `robots.txt`, `sitemap.xml`
- Mobile-first, responsive down to small phones; keyboard-focus states; `prefers-reduced-motion` respected

## Before you publish

1. **Replace placeholder URLs.** All canonical/OG URLs use `https://ranijewellers.example.com/` — replace with your real domain everywhere (search-and-replace across all `.html` files).
2. **Swap in real photography** for the SVG line-art placeholders once you have studio shots — this will lift the site from "premium placeholder" to fully production-grade.
3. **Connect the forms.** The contact and newsletter forms currently validate client-side only. Point them at Formspree, Google Sheets, or your own backend endpoint.
4. **Update the embedded map** with your exact Google Maps place link for pinpoint accuracy.
5. **Social links** (Instagram/Facebook) currently point to generic domains — update with your real handles.

## Deploying

This site is plain HTML/CSS/JS with no build step — deploy as-is to **GitHub Pages** or **Cloudflare Pages**:

**GitHub Pages**
```bash
git init
git add .
git commit -m "Rani Jewellers website"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
# Then enable Pages in repo Settings → Pages → Deploy from branch → main
```

**Cloudflare Pages**
- Connect your repo, or drag-and-drop this folder into the Cloudflare Pages dashboard.
- Build command: *none*. Output directory: `/` (root).

## Browser support

Modern evergreen browsers (Chrome, Edge, Safari, Firefox — last 2 versions). Uses CSS Grid, Flexbox, `backdrop-filter`, and `IntersectionObserver` (all widely supported; the JS degrades gracefully if `IntersectionObserver` is unavailable).
