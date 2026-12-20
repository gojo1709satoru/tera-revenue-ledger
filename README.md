# Tera — revenue ledger

Single-file landing page.

Live: https://gojo1709satoru.github.io/tera-revenue-ledger/

## Deploy

GitHub Pages serves the `main` branch root of
`gojo1709satoru/tera-revenue-ledger`. To publish a change:

```
git add . && git commit -m "..." && git push
```

Pages rebuilds within a minute.

## Email capture

The access form posts to Web3Forms (`https://api.web3forms.com/submit`) with
`fetch`, so it works on static hosting. Submissions are emailed to the
Web3Forms account that owns the access key; the key is public by design and
lives in the hidden `access_key` input in `index.html`.

The key is configured (Web3Forms form "Tera access requests"). Free tier: 250
submissions/month. A hidden `botcheck` checkbox acts as a honeypot.

To rotate the key, create a new form at https://web3forms.com, replace the
`access_key` input value in `index.html`, and push.
