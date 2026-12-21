# volleva.com

Landing page for Volleva early access: tennis and padel sessions turned into personal highlights and shot-by-shot insights.

Static site served by GitHub Pages at https://volleva.com (see `CNAME`).

- `index.html` – the whole page (English and Hebrew). Settings are at the top of its script:
  `FORM_URL` (Tally sign-up forms, per language), `BRAND` (hero photo or video), `MEDIA` (section images), `DEMO`.
- `media/` – images used by the page.

Visitors can add a source tag to links (e.g. `https://volleva.com/#ig-bio`) or utm parameters; both are passed on to the sign-up form.

Short links for social bios (they show cleanly in apps that display the URL):
`/ig` → source `ig-bio`, `/story` → source `ig-story`. To add another, copy `ig/index.html`
into a new folder and change the tag in its two `?s=` lines. Visitors opening the bare
domain inside Instagram's app are counted as `instagram`.
