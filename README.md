# smith6.io

Static landing site for Smith6 Labs. Hosts the privacy policy and terms of
service required for the Smith Personal Agent SMS notification program (US
A2P 10DLC compliance).

## Layout

- `index.html` — landing
- `privacy.html` — Privacy Policy (served at `/privacy`)
- `terms.html` — Terms & Conditions (served at `/terms`)
- `style.css` — minimal shared styling, dark-mode aware
- `vercel.json` — clean URLs + standard security headers

## Deploy

Pushed to `main` on GitHub triggers a Vercel deploy. No build step;
Vercel serves the files directly.

```bash
# Local preview
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Domain

`smith6.io` is the canonical domain. DNS is managed via GoDaddy with
records pointing at Vercel.

## Effective dates

Both policy documents carry an "Effective date." Update that date when
making material changes; communicate changes to active SMS subscribers
before they take effect.
