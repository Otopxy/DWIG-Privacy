# DWIG Privacy Policy — Vercel-ready static site

## Before deployment

Open both `index.html` and `privacy-policy/index.html` and replace:

- `[INSERT PRIVACY EMAIL]`
- `[INSERT WEBSITE OR PRIVACY PAGE URL]`
- `[OPTIONAL BUSINESS MAILING ADDRESS]`

The two HTML files contain the same policy so both of these routes work:

- `/`
- `/privacy-policy`

## Deploy with Vercel Dashboard

1. Upload/import this entire folder, not only one HTML file.
2. Framework Preset: `Other`
3. Build Command: leave empty
4. Output Directory: leave empty
5. Deploy

## Deploy with Vercel CLI

```bash
npm install -g vercel
cd dwig-privacy-policy-vercel
vercel
vercel --prod
```

Use the final HTTPS URL ending in `/privacy-policy` in App Store Connect.
