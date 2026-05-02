# Bankroll — Support + Privacy site

Two static HTML pages required by App Store Connect submission.

## Required URLs

App Store Connect requires both of these to be live and return HTTP 200 before submission:

- **Support URL** → `index.html`
- **Privacy Policy URL** → `privacy.html`

## Deploy: GitHub Pages

The fastest path to a free, durable URL:

```bash
# From this directory:
gh repo create bankroll-support --public --source=. --push
gh api -X POST repos/{owner}/bankroll-support/pages \
  -f source.branch=main -f source.path=/
```

After ~1 minute the pages will be live at:

- `https://<your-gh-username>.github.io/bankroll-support/`
- `https://<your-gh-username>.github.io/bankroll-support/privacy.html`

Paste those into App Store Connect → App Information → Support URL / Privacy Policy URL.

## Deploy: custom domain (optional)

If you own `bankroll.app` (or similar):

1. Add a `CNAME` file to this directory with the domain (e.g. `bankroll.app`).
2. Configure your DNS A/AAAA records to point to GitHub Pages.
3. Update App Store Connect URLs.
