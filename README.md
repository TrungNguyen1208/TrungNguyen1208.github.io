# GetSimpleLife Studio website

Vietnamese developer website for https://trungnguyen1208.github.io/, hosted via GitHub Pages from `main` at `/`.

## Pages

- `/` (`index.html`) — GetSimpleLife Studio hub showcasing all iOS apps.
- `/gplx-600/` (`gplx-600/index.html`) — Dedicated landing page for **GPLX 600** (App Store ID `6760829134`).
- `/thi-dau-thau/` (`thi-dau-thau/index.html`) — Dedicated landing page for **Ôn Thi Chứng Chỉ Đấu Thầu 430** (App Store ID `6847024777`).

## Preview

Run `python3 -m http.server 8765` from this repository root, then open http://localhost:8765. There is no build step, JavaScript, external font, analytics script, or runtime API dependency.

## Publishing notes

Preserve `app-ads.txt`, `robots.txt`, and `.nojekyll` at the repository root. After pushing to `main`, verify `/`, `/gplx-600/`, `/thi-dau-thau/`, `styles.css`, images, App Store links, and `app-ads.txt` over HTTPS.

## Design and assets

Adapted from the MIT-licensed [iOS App Website](https://github.com/cameronshemilt/ios-app-website) template by Cameron Shemilt, revision `87ee9e16d28a6b706b2fcdd9c0bf4c8a7e859a0d`. See `THIRD-PARTY-NOTICES.txt` for the license.

- GPLX 600 assets live in `assets/`.
- Ôn Thi Chứng Chỉ Đấu Thầu 430 assets live in `assets/thi-dau-thau/` (converted to WebP from real iPhone screenshots while preserving aspect ratio).
