# Mira Foods

Website for Mira Foods, a UK supplier of natural, plant-rich food and drink brands from the USA, India, Taiwan and the UK.

## Pages

| Page | File |
| --- | --- |
| Home | `index.html` |
| Our Brands | `brands.html` |
| ChaiCo and hyCane | `chaico.html` |
| Little India | `little-india.html` |
| Greenish Ora | `greenish-ora.html` |
| Where to Buy (with trade enquiries) | `where-to-buy.html` |
| About | `about.html` |
| Contact | `contact.html` |
| Privacy | `privacy.html` |
| Cookies | `cookies.html` |

Plain HTML, CSS (`css/styles.css`) and a little JavaScript (`js/main.js`). No frameworks and no build step: open `index.html` in a browser, or upload the folder to any static host.

The header, brand bar and footer are repeated in each page, so a change to the menu or footer needs making in every file.

## Design

- Mira Foods colours from the brand guidelines: Deep Forest Green `#2D4030` and Warm Sand `#CBB292`.
- Each brand page takes its own accent colour from a class on `<body>`: `theme-chaico`, `theme-little-india`, `theme-ora`.
- To add a brand (for example from Taiwan), copy a brand page, add a `.theme-*` block in `styles.css`, and add the page to the brand bar, footer and `brands.html`.

## Still to confirm before launch

The site no longer shows on-page placeholder notes. These details are still outstanding and should be added when available:

- Retail prices (RRPs) for every product. Price lines were removed until prices are agreed.
- Contact details: email addresses, phone number and business address (the contact page currently offers the form only), and connecting the contact form to a form service.
- Company details for the footer and privacy policy: full legal name, company number, registered office and ICO registration number.
- Social media links, an og:image and canonical URL, and the official Mira Foods logo files.
- Photos: founder or team, products on a shelf, warehouse or delivery, a cup of Greenish Ora tea, a hyCane lifestyle shot, and pack photos for Little India rice and Greenish Ora teas.
- Stockists, supermarket listings and online shop links for Where to Buy, plus trade case sizes and storage for ChaiCo, hyCane and Greenish Ora, the samples policy, minimum order and delivery terms.
- Taiwan brands and partners.
- Label checks: ChaiCo and hyCane ingredients, allergens and per-100 ml values; nutrition and allergens for the coming-soon chais; caffeine figures for hyCane Energy; Greenish Ora brewing times; GB novel food conditions for chia.
- Certificates: number, holder, scope and expiry for every certification shown, and official Little India logos (the current badges are plain text).
- Permissions: distribution agreements and trademark wording with each brand owner, and permission to use the ChaiCo and hyCane catalogue pack images.

See [COMPLIANCE.md](COMPLIANCE.md) for the UK rules behind the wording.

## Images

- `images/brands/`: logos supplied for ChaiCo, Little India and Greenish Ora.
- `images/products/`: ChaiCo and hyCane can images cut from the Asal-Karak catalogue (swap for official pack shots when available), and Little India quinoa, chia and flax pack photos (800 px, resized from the originals in `Websitessets`).
- `images/certifications/`: certification logos. Each needs its certificate checked before launch (see COMPLIANCE.md).
- `images/mira-mark.svg`: placeholder Mira Foods mark. Replace with the official logo.
- Photos: to add one, put an `<img>` inside a `<div class="photo">`. Suggested size 1600 px wide, WebP or JPEG, under 300 KB.

## Preview on localhost

Double-click `start-server.bat`. It opens http://localhost:8000 in your browser; close the black window to stop it. No installs are needed (it uses Windows PowerShell). To use another port: `powershell -ExecutionPolicy Bypass -File serve.ps1 -Port 8080`.
