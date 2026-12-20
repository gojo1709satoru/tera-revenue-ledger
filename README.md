# Tera — revenue ledger + hire page

Single-file landing pages.

- Tera demo: https://gojo1709satoru.github.io/tera-revenue-ledger/
- Hire page: https://gojo1709satoru.github.io/tera-revenue-ledger/hire.html

## Deploy

GitHub Pages serves the `main` branch root of
`gojo1709satoru/tera-revenue-ledger`. To publish a change:

```
git add . && git commit -m "..." && git push
```

Pages rebuilds within a minute.

## Files

- `index.html` — Tera, the fictional revenue-ledger demo (honesty note in the footer and FAQ).
- `hire.html` — Saadhana's real offer: hand-coded one-page sites, from $199, live in 48 hours.
- `og.png`, `hire-og.png` — 1200×630 social share cards.
- `OUTREACH.md` — launch posts, cold outreach, follow-ups, week-one playbook.
- `.nojekyll` — tells Pages to serve files raw.

## Email capture

Both forms post to Web3Forms (`https://api.web3forms.com/submit`) with
`fetch`, so they work on static hosting. Submissions are emailed to the
Web3Forms account that owns the access key; the key is public by design and
lives in the hidden `access_key` input in each HTML file.

The key is configured (Web3Forms form "Tera access requests"). Subjects:
"Tera access request" (demo page) and "Landing page inquiry" (hire page).
Free tier: 250 submissions/month. A hidden `botcheck` checkbox acts as a
honeypot.

To rotate the key, create a new form at https://web3forms.com, replace the
`access_key` input value in both files, and push.

## Editing the offer

Price and turnaround live in `hire.html` (hero panel, pricing card, FAQ,
meta tags). Name and email appear in the header, footer, contact section,
and `mailto:` links. If you change them, update both the visible copy and
the `og:` / `twitter:` meta tags.
