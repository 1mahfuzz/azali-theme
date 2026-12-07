# Azali · Rooted in Ihsan

Static storefront site for **Azali**, a modest-wear / abaya brand. Plain HTML + CSS + vanilla JS
(no build step) with locally hosted imagery.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home / storefront — hero, collection grid, product cards, lookbook |
| `about.html` | Brand story |
| `shipping-returns.html` | Shipping and returns policy |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms of service |
| `contact.html` | Contact page |

## Structure

```
.
├── index.html
├── about.html
├── contact.html
├── privacy.html
├── shipping-returns.html
├── terms.html
└── images/            # product, colourway, banner and logo assets
```

## Running locally

No tooling required — open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Design tokens

Defined as CSS custom properties in each page's `<style>` block:

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#FBF8F1` | Page background |
| `--card` | `#FFFDF8` | Card surfaces |
| `--ink` | `#111111` | Text and primary buttons |
| `--muted` | `#4A4A46` | Secondary text |
| `--line` | `#1111111f` | Hairline borders |
| `--display` | `Marcellus`, Georgia, serif | Headings |
| `--body` | `Figtree`, system-ui, sans-serif | Body copy |

## Deployment

The site is fully static, so it can be published as-is on GitHub Pages, Netlify,
Vercel, or any static host. For GitHub Pages: **Settings → Pages → Deploy from branch →
`main` / root**.
