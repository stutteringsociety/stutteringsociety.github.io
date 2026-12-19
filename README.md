# Stuttering Society website

Static website in English, Portuguese (BR) and French: 33 pages × 3 languages.
No build step: upload the files as they are.

## Pages
- `index.html` (EN), `index-pt.html`, `index-fr.html` = home pages
- Every page has a `-pt` and a `-fr` version, e.g. `about.html`, `about-pt.html`, `about-fr.html`
- `assets/` = all images, `runtime/` = the small script files the pages need

## Publish on GitHub Pages
1. Put all files in the repository root (keep the folder structure, and keep `.nojekyll`).
2. Settings > Pages > Deploy from a branch > `main` / root.
3. For stutteringsociety.com: add the domain under Settings > Pages > Custom domain, and set the DNS records GitHub shows.

## Test locally
`python3 -m http.server` in this folder, then open http://localhost:8000
(opening the files by double-click may not work).

## Before going live
- Forms send to SubmitKit. In SubmitKit, add the allowed domains `stutteringsociety.com,www.stutteringsociety.com`, then test every form once on the live site.
- Recheck event dates (events page) and the homepage "Next event" tile.
- Native-speaker review of the PT and FR text; lawyer review of the legal pages.
- The privacy link in the forms may need updating once the final domain is set.

## Editing text
Text is plain HTML inside each page file, so it can be edited directly.
