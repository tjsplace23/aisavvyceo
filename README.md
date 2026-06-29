# AI Savvy CEO — Website

Source code for **[aisavvyceo.io](https://aisavvyceo.io)** — a content + conversion site for AI Savvy CEO, a brand that teaches experienced professionals how to build a profitable, faceless YouTube channel using AI.

Designed and built by **Tim George** ([github.com/tjsplace23](https://github.com/tjsplace23)).

---

## What this project is

A complete, hand-built marketing site: a homepage, a set of conversion landing pages, a 20-post SEO blog, and the supporting legal pages — all custom-coded (no page-builder templates) and deployed live on WordPress/Hostinger.

This repository is the clean source for the custom front-end work. It does **not** include the WordPress core, plugins, or any configuration/credentials — only the pages that were designed and written for this brand.

## Highlights

- **Custom design system** — a single set of CSS custom properties (color tokens, type scale, spacing) drives every page for a consistent look. See `:root` in any HTML file or the full [brand guide](brand/asc-brand-guide.html).
- **Performance-conscious** — async/deferred Google Fonts loading with a `<noscript>` fallback, inlined critical CSS, and an SVG noise texture as a data-URI (no extra image request).
- **SEO done properly** — every page carries canonical URLs, Open Graph + Twitter Card meta, and the blog posts ship **JSON-LD structured data** (`Article` + `BreadcrumbList`) for rich results.
- **Conversion-focused** — landing pages map to a real funnel (lead magnets, an email-capture integration, and checkout hand-offs).
- **Responsive** — mobile-first layouts with CSS Grid/Flexbox and media-query breakpoints throughout.

## Structure

```
.
├── index.html                       # Homepage
├── pages/                           # Landing + legal pages
│   ├── ai-channel-blueprint.html    # Flagship offer / sales page
│   ├── ai-tools.html                # Curated AI tools (affiliate)
│   ├── loan-officer-blueprint.html  # Niche landing page (lead magnet)
│   ├── loan-officer-blueprint-guide.html
│   ├── affiliate-disclosure.html
│   ├── cookie-policy.html
│   ├── privacy-policy.html
│   └── terms.html
├── blog/                            # 20 SEO articles, each self-contained with its hero image
│   ├── index.html                   # Blog index
│   └── <slug>/index.html
└── brand/
    └── asc-brand-guide.html         # The site's design system / brand guide
```

## Tech

Hand-written **HTML5 + CSS3** (no framework), vanilla **JavaScript** for interactions, **JSON-LD** structured data, and **Google Analytics**. Deployed on **WordPress / Hostinger**; pages are authored as standalone HTML and integrated into the live site.

## Live site

👉 **[aisavvyceo.io](https://aisavvyceo.io)**

---

*Part of a larger portfolio of custom-built sites. See [my other repositories](https://github.com/tjsplace23?tab=repositories).*
