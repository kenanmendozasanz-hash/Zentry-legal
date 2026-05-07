# Zentry — public legal pages

Three static HTML pages for hosting Zentry's privacy policy and terms of service publicly. Apple App Review requires the privacy policy URL to be reachable from any browser, so put these somewhere public before submitting.

## Files

- `index.html` — landing page linking to the two docs
- `privacy.html` — privacy policy (mirror of in-app content)
- `terms.html` — terms of service (mirror of in-app content)

When you change the in-app text in `Zentry/Views/LegalView.swift`, also update these files (and bump the "Last updated" date in both places).

## Hosting on GitHub Pages (free, ~5 minutes)

1. Create a new public GitHub repo, e.g. `zentry-legal`
2. Copy the three HTML files into it (and an empty `.nojekyll` file so GitHub Pages doesn't try to process them as Jekyll)
3. Push to GitHub
4. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → main / root → Save**
5. Wait ~30 seconds, then your URL is `https://YOUR_USERNAME.github.io/zentry-legal/privacy.html`
6. Use that URL when filling out App Store Connect → App Privacy → Privacy Policy URL

## Alternative hosts

Anything that serves static files works:
- **Vercel / Netlify** — drag-and-drop deploy, free tier, custom domains
- **Cloudflare Pages** — same idea
- **Your own site** — drop into `/legal` on whatever you already host
- **Squarespace / Wix** — paste the HTML into a new page if you have a paid site

## Custom domain (optional)

If you have one, point it at the host above. App Store reviewers see a polished URL like `zentry.app/privacy` instead of `*.github.io`. Not required.

## Before launch — placeholders to fix

- "your state of residence" in `terms.html` (governing law) — replace with the actual US state you live in
- "Last updated: May 6, 2026" in both files — bump whenever you make material changes
- Have an attorney review both docs at least once before public launch
