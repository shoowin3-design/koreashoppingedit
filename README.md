# Korea Shopping Edit — Korean Retail, Daiso, Duty-Free & Everyday Finds

An independent English-language editorial magazine about shopping in Korea: Daiso and value retail, duty-free and tax refunds, souvenirs, fashion and home goods. Static HTML, CSS and vanilla JS — no build step, no framework, no backend. Ready for GitHub Pages, Cloudflare Pages or any static host.

**Status: local preview only (pre-launch).** The site is deliberately **not indexed**: every HTML page carries `<meta name="robots" content="noindex, nofollow">` and `robots.txt` is `Disallow: /`. Nothing has been pushed to GitHub, no repository has been created, and no domain is attached; there is no `CNAME` file. It is the sixth English property, following the same noindex staging pattern as `sites/kbeauty-local-edit` (2호기, Seoul Skin Edit) and `sites/korean-cafe-edit` (5호기, Korea Café Edit).

---

## Structure

```
korea-shopping-edit/
├── index.html                     Homepage — editorial hero, filter tabs, article cards, Editor's pick, the four moves, Topic Explorer
├── about.html                     About + editorial policy + disclaimers
├── contact.html                   Contact form (composes an email via mailto) + work-with-us
├── privacy.html                   Privacy policy incl. Google AdSense / cookies disclosure (#cookies)
├── terms.html                     Terms of use (informational only, not legal/tax/customs advice)
├── 404.html                       Not-found page
├── articles/
│   ├── daiso-korea-guide.html                (Daiso & Value, ~3,500 words prose)
│   └── korea-duty-free-tax-refund-guide.html (Duty-Free & Tax, ~3,800 words prose)
├── assets/
│   ├── style.css                  Design system (deep teal #0F4C5C / ivory #FAF8F3 / terracotta #C25B38 + amber; Fraunces + Manrope)
│   ├── main.js                    SITE_ARTICLES data → search, topic counts, latest list, auto related articles; filters, menu, TOC, share, contact form, Seoul clock
│   └── favicon.svg                Teal shopping-bag monogram
├── images/                        30 real photos (WebP, long edge 1600 px; portrait 1200 px) + SOURCES.md pointer
├── ASSET_CREDITS.md               Full credit table: photographer, source page, licence, dimensions (Wikimedia Commons CC0 + CC BY / CC BY-SA)
├── robots.txt                     Disallow: / (pre-launch)
├── ads.txt                        Placeholder — see "Before you publish"
├── sitemap.xml                    Dormant until launch
└── README.md
```

## Run locally

```bash
cd sites/korea-shopping-edit
python3 -m http.server 8000
# open http://localhost:8000
```

No build step. Editing HTML/CSS/JS is enough.

---

## Pre-launch noindex setup (KEEP UNTIL DOMAIN IS ATTACHED)

The site must stay invisible to search engines while it is only a local/staging build:

1. **Every HTML page** (`index.html`, `about.html`, `contact.html`, `privacy.html`, `terms.html`, `404.html`, both files in `articles/`) has this tag right after the viewport meta:
   ```html
   <meta name="robots" content="noindex, nofollow">
   ```
2. **robots.txt** contains `User-agent: *` / `Disallow: /`.
3. **ads.txt** is a commented placeholder (no live ad serving).
4. **sitemap.xml** exists but is dormant; do not submit it to Search Console yet.
5. **Canonical / Open Graph / JSON-LD URLs** all point at the placeholder host `https://koreashoppingedit.com` (marked with `SITE_URL` comments in each file's head). They are harmless while noindexed and make the launch switch a one-line find-and-replace.
6. There is **no `CNAME`** file, no `.git` folder and no GitHub repository.

### Launch checklist — when the `.com` domain is connected

- [ ] Buy/attach the domain and configure HTTPS (GitHub Pages / Cloudflare Pages custom domain).
- [ ] **Remove `noindex`**: delete the line `<meta name="robots" content="noindex, nofollow">` from every HTML file (8 files: root × 6 + articles × 2 … plus any new article). Quick check: `grep -rl 'noindex' --include='*.html' .` must return nothing.
- [ ] **Open robots.txt**: replace the `User-agent: * / Disallow: /` block with `User-agent: *` / `Allow: /` (keep the comment).
- [ ] **Set SITE_URL**: replace every `https://koreashoppingedit.com` (and bare `koreashoppingedit.com`) with the live domain in `canonical`, `og:url`, `og:image`, `twitter:image`, `<meta property="article:...">` and all JSON-LD blocks. `grep -rl 'koreashoppingedit.com' .` lists every file.
- [ ] **AdSense**: paste the AdSense loader into `<head>` of each page; add `<meta name="google-adsense-account" content="ca-pub-…">`. Replace each `.ad-slot` placeholder span (home band + article rail) with the real `<ins class="adsbygoogle">` unit — or delete the placeholder. Add the publisher line from AdSense to `ads.txt`.
- [ ] **Consent banner** (EEA/UK readers): add a CMP before enabling personalised ads — `privacy.html#cookies` already promises this.
- [ ] **Search Console**: verify the domain, submit `sitemap.xml`, request indexing for the homepage and both guides.
- [ ] **Analytics (optional)**: add GA4 `gtag.js` to `<head>` if wanted; update the "Analytics" section of `privacy.html`.
- [ ] **Contact email**: `hello@koreashoppingedit.com` appears in `contact.html`, `about.html`, `main.js` and JSON-LD. Create the mailbox or change the address everywhere.
- [ ] **OG image**: OG tags currently use the hero/cover WebP; for best link previews add a 1200×630 JPG and point `og:image` at it.
- [ ] **Test after launch**: Settings → "Test live URL" or fetch as Google; confirm `noindex` is gone from the served HTML.

---

## Publishing a new guide (how the automatic linking works)

The issue rotates through five categories: **daiso → duty-free → souvenirs → fashion → home-living**. Guides 1–2 (daiso, duty-free) are live in this staging build; the planned rotation continues with 3 `souvenirs` → 4 `fashion` → 5 `home-living`.

1. Add `articles/<slug>.html` (copy the head/header/footer from an existing article; keep `data-root="../"`, the noindex tag and the `SITE_URL` placeholder comment).
2. Add one entry to **`SITE_ARTICLES`** at the top of `assets/main.js`:
   ```js
   {
     slug: 'new-guide.html',
     category: 'souvenirs',          // daiso | duty-free | souvenirs | fashion | home-living
     categoryLabel: 'Souvenirs',
     kicker: 'Short kicker',
     title: 'Full article title',
     shortTitle: 'Short title for lists',
     excerpt: 'One or two sentences for search and cards.',
     image: 'images/your-image.webp',
     imageAlt: 'Describe the photo',
     date: '2026-12-30T09:00:00+09:00',
     displayDate: '30 December 2026',
     readTime: '10 min read'
   }
   ```
3. Add a card to the homepage `#notesGrid` in `index.html` (with `data-category="souvenirs"` etc.) and update the hero/feature blocks if you want it there.
4. Add the image files to `images/`, credit them in `ASSET_CREDITS.md`, and update `sitemap.xml`.

What updates **automatically** without touching older articles:
- The **"Keep reading" related grid** at the foot of every article (`data-related-auto`) — same-category first, then newest, excluding the current page, up to 3.
- **Search** results, topic counts (`data-topic-count`), the Latest guides lists (`data-latest-list`) and the guide count words (`data-guide-count`).
- The homepage filter tabs work off `data-category` on `#notesGrid` cards; header/mobile menu links use `index.html?cat=<category>#notes`. An empty category shows a friendly "on the way" message. Available categories: `daiso`, `duty-free`, `souvenirs`, `fashion`, `home-living`.

There is **no newsletter form** (front-end-only subscribe forms that trick readers are deliberately omitted) and **no comment section** (spam / ad-click dilution risk).

---

## Design notes

- **Palette:** ivory `#FAF8F3`, paper `#FFFFFF`, pale teal sand `#E8EFED`, deep teal ink `#10262C`, deep teal `#0F4C5C`, terracotta `#C25B38`, amber `#D99A2B` — a bright editorial-magazine tone, deliberately different from site 1 (dark travel), site 2 (porcelain/terracotta/sage), site 3 (coast slate blue), site 4 (oatmeal/gochujang) and site 5 (espresso brown/linen cream/sepia gold).
- **Type:** Fraunces (display serif + italics) with Manrope (UI/body), Google Fonts with `display=swap` and system fallbacks — a different pairing from site 5's Lora + Inter.
- **Layout:** two-column editorial hero with an "In this issue" card, premise strip, filterable 2-up article grid, Editor's pick feature, four-step shopping-trip band, ad band (reserved), Topic Explorer; sticky article rail with TOC highlight, reserved ad slot and reading cards; mobile 390 px layout with slide-in menu and in-page TOC.
- **Performance:** WebP images 35–578 KB, lazy loading below the fold, no JS libraries, inline SVG icons, CSS-only animations.
- **Accessibility:** skip link, focus-visible outlines, aria labels, `prefers-reduced-motion`, semantic landmarks, alt text on every image.
- **SEO / AdSense readiness:** unique titles/descriptions, canonical, Open Graph/Twitter cards, Article + BreadcrumbList + FAQPage + WebSite/Organization JSON-LD, clean ad-slot whitespace, privacy/cookies, terms, about, contact, 404, ads.txt, sitemap, robots.
- **Content guardrails:** every guide says it is general consumer/travel information, not legal, tax or customs advice; no sponsored claims; footers state the site is independent and not affiliated with Daiso, any duty-free operator, retailer or brand.

## Photos

30 real photographs (no AI images), all from Wikimedia Commons: 19 **CC0** dedications plus 11 under CC BY / CC BY-SA (2.0, 2.5, 3.0, 4.0, 3.0 DE) — all credits and licence links in [`ASSET_CREDITS.md`](ASSET_CREDITS.md). Downloaded at up to 1920 px, resized to WebP (long edge 1600 px; portrait 1200 px). No watermarks, no close-up faces, no brand close-ups. Photographer credits appear in the captions and in the credit table. 16 used on the homepage and in the two articles (1 hero, 8 Daiso, 7 duty-free), 14 reserves (Daiso 8, duty-free/airport 5, street 1).

## Tested

Automated verification: `scripts/shop6_site_test.py` — **146/146 passed**.

Local render (Playwright/Chromium) at 1440×900, 1280, 1024, 768 and 390×844 / 320: all internal links, category tabs and `?cat=` deep links, search, related-articles auto-fill, latest list, topic counts, mobile menu, contact form validation, no console errors, no horizontal overflow on any page, all images `naturalWidth > 0`, `noindex` present on every page, no `CNAME`. Preview captures: `downloads/site6-home-preview.png` and `downloads/site6-article-preview.png` (plus desktop/mobile shots in `tmp/shop6/shots/`).
