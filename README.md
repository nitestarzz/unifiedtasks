# Unified Tasks website (homepage, privacy policy, terms)

Plain static HTML/CSS. No build step, no JavaScript, no third-party requests (fonts are self-hosted in `assets\`).

Files: `index.html` (homepage), `privacy.html`, `terms.html`, `assets\` (icon, favicon, fonts, `style.css`). Styled indigo to match the app redesign (2026-12-01). **Live at https://nitestarzz.github.io/unifiedtasks/** (`privacy.html`, `terms.html`). The live files were verified identical to this folder on 2026-12-01; three local files have changed since (see "Upload status").
`screenshots\` holds local test screenshots only. **Do not upload `screenshots\` or this README to the repo** (harmless if you do, but not needed).

## Upload status (2026-12-02)

| File | Changed | Live copy | Action |
|---|---|---|---|
| `privacy.html` | 2026-12-02: policy corrections P1, P3, P4, P5 from `docs\SECURITY_REVIEW.md` (Delete my data in two actions plus the marker file, attachments sync metadata only, Auto Backup off, safety backups); last updated 2 December 2026 | still the 2026-12-01 text | **PENDING: the user must re-upload it** (until then the live policy promises a Delete my data that differs from the app) |
| `privacy.html` (second change) | 2026-12-02: adds lock-screen privacy, deleted-text wiping, automatic Drive revoke on sign-out / Delete my data, account-switch choice (0.3.1 / 0.3.2 behaviour; matches `security_audit\` findings SEC-006 to SEC-009); real-account revoke / switch still untested | still the older text | **PENDING: re-upload `privacy.html` (this supersedes the first row's file; one upload covers both)** |
| `index.html`, `assets\style.css` | 2026-12-02: phone-mockup bottom navigation fixed (five items with icons) | old mockup | pending, cosmetic; re-upload both |
| `terms.html`, other `assets\` files | unchanged since 2026-12-01 | identical | none |

Status 2026-12-02 (release 0.3.5): **no upload is recorded; the live site still has the 2026-12-01 text.** `privacy.html` in this folder was refreshed for 0.3.3 and describes the 0.3.1 / 0.3.2 behaviour (lock-screen text hidden by default, deleted text blanked after all devices saw the delete or 30 days and possibly lingering in Drive log segments and older backups, Drive grant revoked on sign-out / Delete my data, account-switch choice, one device-local intro flag), so the second table row is current. The 0.3.3 / 0.3.4 UI changes (nav bar, filters, one task screen, hints, widgets) add no data flow and need no policy change. **0.3.5 adds one data item to review when uploading:** the repeat-completion history (`occurrence_log`: due, completion time and a snapshot of the task's checklist / subtask text, synced to the user's own Drive, included in backups, removed by Delete my data and by the history retention setting, default 365 days). `privacy.html` already lists "history values" among the text wiped by the deleted-text rule and says synced data goes only to the user's own Drive, so it is covered in substance, but it does not name the repeat history and the deleted-text wiping does not yet reach these snapshots (`KNOWN_ISSUES.md`); re-read the policy against the app and decide whether to name it (the page itself was not edited by this sweep). The other 0.3.5 changes (label order, automatic reminder, "New tasks open as", parser) add no data flow. **Still for the user: upload `privacy.html`, `index.html` and `assets\style.css`** (one upload each; `terms.html` is unchanged).

Never delete `googlefedae21651219dc0.html` in the root repo (see "Two repositories").

## Host it on GitHub Pages

1. Create a **public** repo named `unifiedtasks` on GitHub.
2. Upload the contents of this `site\` folder to the repo root. **Layout in the repo:** the three HTML files (`index.html`, `privacy.html`, `terms.html`) at the top level; `style.css`, the icons and the fonts inside the repo's `assets/` folder (the pages reference `assets/...`). Re-upload every changed file, then wait a minute or two for Pages to rebuild.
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

Before publishing: the effective date is 1 December 2026 (last updated 2 December 2026 after the Delete my data change; re-upload `privacy.html` for it) and the contact email is in all three pages (see any page's footer; not repeated here). Change both if needed.

## Two repositories (as set up 2026-12-01)

- `nitestarzz/unifiedtasks` holds this site (served at `https://nitestarzz.github.io/unifiedtasks/`).
- `nitestarzz/nitestarzz.github.io` is the user-site root repo. It holds Google's verification file **`googlefedae21651219dc0.html`, which must NEVER be deleted** (Search Console ownership of `https://nitestarzz.github.io/` depends on it, and the Cloud Console authorized domain relies on that). It also carries a full copy of the site; an optional tidy-up is to replace that copy with the redirect page in `site-root\index.html`.

## Known defects

- (Fixed locally 2026-12-02, re-upload pending: see "Upload status".) The phone mockup's bottom navigation on `index.html` used to be wrong.
- Branding: keep the teal logo on the Google Branding page until Google approves it, even though the site and app are now indigo.

## Search Console file for the /unifiedtasks/ property (2026-12-03)

`googlefedae21651219dc0.html` is the same verification file as at the root of the `nitestarzz.github.io` repo (it belongs to ho.alex@gmail.com). A copy goes at the top level of the `unifiedtasks` repo so the URL-prefix property `https://nitestarzz.github.io/unifiedtasks/` can be verified too (Google Auth Platform branding check). Never delete either copy.
