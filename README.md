# GPLX 600 marketing website

Vietnamese landing page for https://trungnguyen1208.github.io/.

## Preview

Run `python3 -m http.server 8765 --directory website` from the app repository, then open http://localhost:8765. There is no build step, JavaScript, external font, analytics script, or runtime API dependency.

## Publish

This folder is the editable source copy. The live site is hosted separately at https://github.com/TrungNguyen1208/TrungNguyen1208.github.io, using GitHub Pages from `main` at `/`. Copy this folder's contents, including `.nojekyll`, into that repository root, review the diff, commit and push. Updating this folder in the iOS repository does not deploy the website.

Preserve `app-ads.txt` and `robots.txt` exactly. After publishing, verify the homepage, stylesheet, images, existing App Store URL, and seller file over HTTPS.

## Design and assets

Adapted from the user's selected MIT-licensed [iOS App Website](https://github.com/cameronshemilt/ios-app-website) template by Cameron Shemilt, revision `87ee9e16d28a6b706b2fcdd9c0bf4c8a7e859a0d`. The split hero, pill App Store action and restrained footer follow its components; the App Store SVG comes from its `public/app-store.svg`. See `THIRD-PARTY-NOTICES.txt` for the license. This site uses plain HTML/CSS so the existing GitHub Pages publishing setup keeps working.

The icon and screenshots come from this app's existing local assets in `CarDrivingTest/Resources/Assets.xcassets/Commons/logo.imageset/` and `screenshots/studio/public/screenshots/apple/iphone/vi/`. Screenshots are resized to WebP for web delivery without changing app content. Progress shown in screenshots is illustrative. New screenshots should retain their real aspect ratio and have meaningful Vietnamese alt text.

Copy is based on the existing app metadata, not ratings, user counts, or performance claims. FAQ disclosures work with native HTML, including keyboard interaction. The page respects reduced motion and includes visible keyboard focus and a skip link.
