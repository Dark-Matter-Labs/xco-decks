# xco-decks

Static, view-only releases of ×CO decks, published with GitHub Pages.
Site: https://dark-matter-labs.github.io/xco-decks/

## Structure

- `master/<YYYY-MM-DD>/` one release of the master deck. Never edit a release after it is shared. Make a new dated folder instead.
- `expanding-civilizational-optionality/` is the clean address to share. It shows the newest release: when you add one, change its `<base href>` line to the new dated folder.
- `master/latest/` redirects to the newest release. Update its two links when you add a release.
- `<spin-off>/<YYYY-MM-DD>/` the same pattern for audience-specific decks, e.g. `qcf/2027-01-15/`.
- Each release holds `index.html` (viewer), `slides/NN.webp`, `og.jpg` (link preview) and the PDF.

## Rules

- The editable source is the Claude Slides master deck. This repo holds snapshots only.
- Send externals the dated link. Use `latest` inside the team.
- Every release gets a row in Notion > xCO OS > Shared documents, with the dated link as the canonical link.
- PDF copies also go to the xCO shared drive.
- Pages are public to anyone with the link and marked noindex. Do not publish anything confidential here.
