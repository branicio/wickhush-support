# Wickhush — Support Site

Support, privacy policy, terms of use, and legal notice for **Wickhush – Virtual Candle** on iPhone, iPad, and Android — a quiet, secular virtual candle with a gravity-following flame, tap and optional microphone blow controls, custom colors, silent sleep timers with optional melting wax, and offline **Together** gatherings. Free core features with an optional one-time **Wickhush Premium** purchase; no ads, no accounts, and no subscription.

Plain static HTML and CSS with no build step, no JavaScript, no cookies, and no external subresources. Served by **GitHub Pages** from the `main` branch root (`source: main /`):

**https://branicio.github.io/wickhush-support/**

This directory (`wickhush-support/` in the private `branicio/wickhush` repository) is the canonical source mirrored to the public `branicio/wickhush-support` repository. Keep private app source code, signing material, and store credentials strictly out of this repository, and always fetch and verify the live pages after publishing.

---

## Live URLs

Every page is published in **eight languages**: **English** (root), **Português do Brasil** (`/pt-br/`), **Español** (`/es/`), **Français** (`/fr/`), **Deutsch** (`/de/`), **Italiano** (`/it/`), **Polski** (`/pl/`), and **Ελληνικά** (`/el/`) — **32 static HTML pages** in total. Preserve the six store-registered Support and Privacy URLs (`/` and `privacy.html` in `en`, `/pt-br/`, and `/es/`).

| Locale | Support & FAQ | Privacy Policy | Terms of Use | Legal notice / Impressum |
| --- | --- | --- | --- | --- |
| **English** (`en`) | https://branicio.github.io/wickhush-support/ | https://branicio.github.io/wickhush-support/privacy.html | https://branicio.github.io/wickhush-support/terms.html | https://branicio.github.io/wickhush-support/impressum.html |
| **Português do Brasil** (`pt-BR`) | https://branicio.github.io/wickhush-support/pt-br/ | https://branicio.github.io/wickhush-support/pt-br/privacy.html | https://branicio.github.io/wickhush-support/pt-br/terms.html | https://branicio.github.io/wickhush-support/pt-br/impressum.html |
| **Español** (`es`) | https://branicio.github.io/wickhush-support/es/ | https://branicio.github.io/wickhush-support/es/privacy.html | https://branicio.github.io/wickhush-support/es/terms.html | https://branicio.github.io/wickhush-support/es/impressum.html |
| **Français** (`fr`) | https://branicio.github.io/wickhush-support/fr/ | https://branicio.github.io/wickhush-support/fr/privacy.html | https://branicio.github.io/wickhush-support/fr/terms.html | https://branicio.github.io/wickhush-support/fr/impressum.html |
| **Deutsch** (`de`) | https://branicio.github.io/wickhush-support/de/ | https://branicio.github.io/wickhush-support/de/privacy.html | https://branicio.github.io/wickhush-support/de/terms.html | https://branicio.github.io/wickhush-support/de/impressum.html |
| **Italiano** (`it`) | https://branicio.github.io/wickhush-support/it/ | https://branicio.github.io/wickhush-support/it/privacy.html | https://branicio.github.io/wickhush-support/it/terms.html | https://branicio.github.io/wickhush-support/it/impressum.html |
| **Polski** (`pl`) | https://branicio.github.io/wickhush-support/pl/ | https://branicio.github.io/wickhush-support/pl/privacy.html | https://branicio.github.io/wickhush-support/pl/terms.html | https://branicio.github.io/wickhush-support/pl/impressum.html |
| **Ελληνικά** (`el`) | https://branicio.github.io/wickhush-support/el/ | https://branicio.github.io/wickhush-support/el/privacy.html | https://branicio.github.io/wickhush-support/el/terms.html | https://branicio.github.io/wickhush-support/el/impressum.html |

- **German legal notice (§ 5 DDG):** https://branicio.github.io/wickhush-support/de/impressum.html (also preserved at https://branicio.github.io/wickhush-support/impressum.html#de)

---

## Files

| Path | Purpose |
| --- | --- |
| `index.html`, `<locale>/index.html` | Support and overview pages: features, Free vs. Premium comparison, getting started guide, 11-item FAQ (listing all 8 supported languages), and support contact |
| `privacy.html`, `<locale>/privacy.html` | Privacy Policy covering local storage, optional microphone/camera/motion permissions, Together invitations, Apple/Google billing, store rating prompts and app sharing, deletion, children’s privacy, and GDPR/UK GDPR/Swiss FADP rights |
| `terms.html`, `<locale>/terms.html` | Terms of Use covering app license, free features, one-time Wickhush Premium purchase (US $4.99, no subscription), Together gatherings, display/timer safety, Apple/Google store terms, governing law, and EU/EEA/UK/Swiss consumer rights |
| `impressum.html`, `<locale>/impressum.html` | Legal notice / Impressum (provider details, contact email and phone, GitHub Pages hosting, consumer dispute resolution; root `impressum.html#de` and `de/impressum.html` contain the full German `§ 5 DDG` notice) |
| `site.css` | Single shared stylesheet for all 32 pages using system serif/sans font stacks (zero remote fonts) and responsive dark candlelit styling with a dedicated 8-language pill bar |
| `app-icon.png` | 256 × 256 PNG copy of the Wickhush app icon used as favicon and header brand emblem |
| `assets/taper.webp` | Lit ivory taper artwork rendered by Wickhush, used in the support page hero |
| `README.md` | This documentation file |

---

## Design, languages, and privacy

- **Zero third-party subresources:** The site loads no external fonts, scripts, stylesheets, trackers, or analytics. All CSS and images are served directly from this repository.
- **No cookies or browser storage:** Because each language has its own static path (`/`, `/pt-br/`, `/es/`, `/fr/`, `/de/`, `/it/`, `/pl/`, `/el/`), language switching works with plain hyperlinks — no JavaScript, no cookies, and no `localStorage`.
- **Relative links & SEO metadata:** Internal navigation and asset references use relative paths so the site renders identically in local previews and on GitHub Pages. Every page sets `<link rel="canonical">` and `hreflang` alternates (`en`, `pt-BR`, `es`, `fr`, `de`, `it`, `pl`, `el`, `x-default`).
- **Localized registers (matching the iOS and Android apps):** English *you*, Brazilian Portuguese *você*, Spanish informal *tú*, French polite *vous* (secular *chandelle* / *photophore*), German modern lowercase *du* (*Kerze im Glas* / *Gemeinsam*), Italian informal *tu* (*Colonna* / *Insieme*), Polish singular *ty* (*W szkle* / *świeca pamięci*), and Greek polite plural *εσείς* (*Κολόνα* / *Μαζί*).

---

## Legal and EU compliance

- **Privacy Policy (`privacy.html`):** Accurately reflects the shipping iOS (`PrivacyInfo.xcprivacy`: no tracking, no collected data types, UserDefaults `CA92.1`; launch count and rating-request dates stored locally) and Android (no camera or advertising ID permissions; system camera intent for QR capture; Play Billing; Play In-App Review) builds, and covers GDPR, UK GDPR, and Swiss FADP rights for email and GitHub Pages hosting without naming or referencing a provider (provider name, postal address, and telephone number appear solely in `impressum.html`).
- **Terms of Use (`terms.html`):** Tailored to Wickhush’s one-time non-consumable purchase (`com.branicio.wickhush.lifetime`, US $4.99, no subscription), includes Apple’s standard EULA and Google Play Terms of Service links, and includes mandatory protections for consumers residing in the EU, EEA, UK, and Switzerland.
- **Impressum (`impressum.html`):** Lists provider identity, postal address, email, telephone, GitHub Pages hosting, and consumer dispute resolution notice, plus the full German `Angaben gemäß § 5 DDG` notice at `de/impressum.html` and `impressum.html#de`.
- **Prices:** The English support page shows the US price ($4.99). The other languages show the price in the main country of that language, set to the same fixed amount in the App Store and Google Play on December 21, 2026: Brazil R$ 29.99; Spain, France, Germany, Italy, and Greece €5.99; Poland 24.99 zł. Update the pages whenever either store price changes.
- Whenever legal text changes, update the effective-date line in all eight languages on the affected legal pages.

---

## Store badges (after public release on both stores)

App Store and Google Play download badges are intentionally omitted until both public store listings are live (Google Play `com.branicio.wickhush` is currently in closed testing), so visitors never hit unavailable store pages.

Once both store listings are publicly live, vendored official Apple and Google badge artwork can be added under `badges/` linking to:

- **App Store:** `https://apps.apple.com/app/apple-store/id6849570695?pt=121837520&ct=support-site&mt=8`
- **Google Play:** `https://play.google.com/store/apps/details?id=com.branicio.wickhush&referrer=utm_source%3Dsupport-site`

---

## Local preview and verification

Preview the site locally from this directory:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/` (and `/pt-br/`, `/es/`, `/fr/`, `/de/`, `/it/`, `/pl/`, `/el/`).

Before publishing changes:

1. Verify all 32 HTML pages are well-formed and every relative internal link and image resolves.
2. Confirm no external font or tracker references exist (`fonts.googleapis`, `fonts.gstatic`, analytics scripts).
3. Confirm the developer’s name, postal address, telephone number, and any provider-name reference appear **only** on the 8 `impressum.html` pages — never on `index.html`, `privacy.html`, `terms.html`, or page footers.
4. Keep `wickhush-support/` in `branicio/wickhush` byte-for-byte identical to `branicio/wickhush-support`.
5. After pushing to `branicio/wickhush-support`, wait for GitHub Pages to deploy and verify HTTP 200 on all 32 live URLs.

---

## Contact

Questions, bug reports, or feedback: **braniapps@gmail.com**
