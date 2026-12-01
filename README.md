# Unified Tasks website (homepage, privacy policy, terms)

Plain static HTML/CSS. No build step, no JavaScript, no third-party requests (fonts are self-hosted in `assets\`).

Files: `index.html` (homepage), `privacy.html`, `terms.html`, `assets\` (icon, favicon, fonts, `style.css`).
`screenshots\` holds local test screenshots only. **Do not upload `screenshots\` or this README to the repo** (harmless if you do, but not needed).

## Host it on GitHub Pages

1. Create a **public** repo named `unifiedtasks` on GitHub.
2. Upload the contents of this `site\` folder (`index.html`, `privacy.html`, `terms.html`, `assets\`) to the repo root, so `index.html` sits at the top level.
3. In the repo: Settings > Pages > Build and deployment > Source: "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. After a minute or two the site is at `https://<user>.github.io/unifiedtasks/` (replace `<user>` with your GitHub username). Open it, `.../privacy.html` and `.../terms.html` to check.
5. In Google Cloud Console > Google Auth Platform > Branding, set:
   - Application home page: `https://<user>.github.io/unifiedtasks/`
   - Application privacy policy link: `https://<user>.github.io/unifiedtasks/privacy.html`
   - Application terms of service link (optional): `https://<user>.github.io/unifiedtasks/terms.html`
   - Authorized domains: add `<user>.github.io`
6. If Google asks you to verify the domain, use Google Search Console: add the URL-prefix property `https://<user>.github.io/unifiedtasks/` and choose the "HTML tag" method. Paste the given `<meta name="google-site-verification" ...>` tag into the `<head>` of `index.html`, re-upload it, then press Verify. (Note: GitHub Pages sites under `github.io` are shared, so Google may not accept `github.io` itself as a domain you own. If so, use a custom domain. This may differ.)
7. Then Google Auth Platform > Audience > Publish app.

Menu names and wording in the Google console change over time and **may differ** from the steps above. The project notes in `docs\GOOGLE_CLOUD_SETUP.md` section 4 describe the same pages.

Before publishing: the effective date is 1 December 2026 and the contact email is in all three pages (`ho.alex@gmail.com`). Change both if needed.
