# Wickhush — Support Site

Support, privacy policy, terms of use, and legal notice for **Wickhush – Virtual Candle** on iPhone, iPad, and Android — a quiet, secular virtual candle with a gravity-following flame, tap and optional microphone blow controls, custom colors, silent sleep timers with optional melting wax, and offline **Together** gatherings. Free core features with an optional one-time **Wickhush Premium** purchase; no ads, no accounts, and no subscription.

Plain static HTML and CSS with no build step, no JavaScript, no cookies, and no external subresources. Served by **GitHub Pages** from the `main` branch root (`source: main /`):

**https://branicio.github.io/wickhush-support/**

This directory (`wickhush-support/` in the private `branicio/wickhush` repository) is the canonical source mirrored to the public `branicio/wickhush-support` repository. Keep private app source code, signing material, and store credentials strictly out of this repository, and always fetch and verify the live pages after publishing.

---

## Live URLs

Every page is published in **English** (root), **Português do Brasil** (`/pt-br/`), and **Español** (`/es/`). The six Support and Privacy URLs are registered in App Store Connect and Google Play — preserve their exact paths.

| Page | English (`en`) | Português do Brasil (`pt-BR`) | Español (`es`) |
| --- | --- | --- | --- |
| **Support & FAQ** *(store Support / Website URL)* | https://branicio.github.io/wickhush-support/ | https://branicio.github.io/wickhush-support/pt-br/ | https://branicio.github.io/wickhush-support/es/ |
| **Privacy Policy** *(store Privacy Policy URL)* | https://branicio.github.io/wickhush-support/privacy.html | https://branicio.github.io/wickhush-support/pt-br/privacy.html | https://branicio.github.io/wickhush-support/es/privacy.html |
| **Terms of Use** | https://branicio.github.io/wickhush-support/terms.html | https://branicio.github.io/wickhush-support/pt-br/terms.html | https://branicio.github.io/wickhush-support/es/terms.html |
| **Legal notice / Impressum** | https://branicio.github.io/wickhush-support/impressum.html | https://branicio.github.io/wickhush-support/pt-br/impressum.html | https://branicio.github.io/wickhush-support/es/impressum.html |

- **German legal notice (§ 5 DDG):** https://branicio.github.io/wickhush-support/impressum.html#de

---

## Files

| Path | Purpose |
| --- | --- |
| `index.html`, `pt-br/index.html`, `es/index.html` | Support and overview pages: features, Free vs. Premium comparison, getting started guide, FAQ, and support contact |
| `privacy.html`, `pt-br/privacy.html`, `es/privacy.html` | Privacy Policy covering local storage, optional microphone/camera/motion permissions, Together invitations, Apple/Google billing, deletion, children’s privacy, and GDPR/UK GDPR/Swiss FADP rights |
| `terms.html`, `pt-br/terms.html`, `es/terms.html` | Terms of Use covering app license, free features, one-time Wickhush Premium purchase (US $4.99, no subscription), Together gatherings, display/timer safety, Apple/Google store terms, governing law, and EU/EEA/UK/Swiss consumer rights |
| `impressum.html`, `pt-br/impressum.html`, `es/impressum.html` | Legal notice / Impressum (provider details, contact email and phone, GitHub Pages hosting, consumer dispute resolution; root `impressum.html` also includes the German `§ 5 DDG` notice at `#de`) |
| `site.css` | Single shared stylesheet for all 12 pages using system serif/sans font stacks (zero remote fonts) and responsive dark candlelit styling |
| `app-icon.png` | 256 × 256 PNG copy of the Wickhush app icon used as favicon and header brand emblem |
| `assets/taper.webp` | Lit ivory taper artwork rendered by Wickhush, used in the support page hero |
| `README.md` | This documentation file |

---

## Design, languages, and privacy

- **Zero third-party subresources:** The site loads no external fonts, scripts, stylesheets, trackers, or analytics. All CSS and images are served directly from this repository.
- **No cookies or browser storage:** Because each language has its own static path (`/`, `/pt-br/`, `/es/`), language switching works with plain hyperlinks — no JavaScript, no cookies, and no `localStorage`.
- **Relative links & SEO metadata:** Internal navigation and asset references use relative paths so the site renders identically in local previews and on GitHub Pages. Every page sets `<link rel="canonical">` and `hreflang` alternates (`en`, `pt-BR`, `es`, `x-default`).
- **Localized registers:** English uses *you*, Brazilian Portuguese uses *você*, and Spanish uses informal *tú* consistently to match the iOS and Android app strings.

---

## Legal and EU compliance

- **Privacy Policy (`privacy.html`):** Accurately reflects the shipping iOS (`PrivacyInfo.xcprivacy`: no tracking, no collected data types, UserDefaults `CA92.1`) and Android (no camera or advertising ID permissions; system camera intent for QR capture; Play Billing) builds, and covers GDPR, UK GDPR, and Swiss FADP rights for email and GitHub Pages hosting without naming or referencing a provider (provider name, postal address, and telephone number appear solely in `impressum.html`).
- **Terms of Use (`terms.html`):** Tailored to Wickhush’s one-time non-consumable purchase (`com.branicio.wickhush.lifetime`, US $4.99, no subscription), includes Apple’s standard EULA and Google Play Terms of Service links, and includes mandatory protections for consumers residing in the EU, EEA, UK, and Switzerland.
- **Impressum (`impressum.html`):** Lists provider identity, postal address, email, telephone, GitHub Pages hosting, and consumer dispute resolution notice, plus the German `Angaben gemäß § 5 DDG` section on the root Impressum page (`#de`).
- Whenever legal text changes, update the effective-date line in all three languages on the affected legal pages.

---

## Store badges (after public release)

App Store and Google Play download badges are intentionally omitted while version 1.0.0 is awaiting App Review on Apple (`id6849570695`) and in closed testing on Google Play (`com.branicio.wickhush`), so visitors and reviewers never hit unavailable store pages.

Once both store listings are publicly live, vendored official Apple and Google badge artwork can be added under `badges/` (one pair per language: `en-us`, `pt-br`, `es-mx` / `es`, downloaded unchanged from Apple Marketing Tools and Google Play Badges — never alter official badge files) linking to:

- **App Store:** `https://apps.apple.com/app/apple-store/id6849570695?pt=121837520&ct=support-site&mt=8`
- **Google Play:** `https://play.google.com/store/apps/details?id=com.branicio.wickhush&referrer=utm_source%3Dsupport-site`

---

## Local preview and verification

Preview the site locally from this directory:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/` (and `/pt-br/`, `/es/`, `privacy.html`, `terms.html`, `impressum.html`).

Before publishing changes:

1. Verify all 12 HTML pages are well-formed and every relative internal link and image resolves.
2. Confirm no external font or tracker references exist (`fonts.googleapis`, `fonts.gstatic`, analytics scripts).
3. Confirm the developer’s name, postal address, telephone number, and any provider-name reference appear **only** on the `impressum.html` pages — never on `index.html`, `privacy.html`, `terms.html`, or page footers.
4. Keep `wickhush-support/` in `branicio/wickhush` byte-for-byte identical to `branicio/wickhush-support`.
5. After pushing to `branicio/wickhush-support`, wait for GitHub Pages to deploy and verify HTTP 200 on all 12 live URLs.

---

## Contact

Questions, bug reports, or feedback: **braniapps@gmail.com**
