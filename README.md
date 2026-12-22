# Phalgun Lolur | Professional website

Astro site for https://phalgunlolur.github.io

## Updating through the GitHub website

1. Keep the existing `public/PL_Headshot.jpg` in your repository. It is not included in this package.
2. Upload the contents of this package to the **repository root** on the `main` branch. Do not upload the ZIP as a single file.
3. Replace existing files when prompted, preserving the folder paths.
4. Ensure `.github/workflows/deploy.yml` exists. If GitHub's browser upload omits this hidden folder, retain your existing working deployment workflow.
5. Commit changes to `main` and inspect the **Deploy website** workflow under Actions.
6. Open https://phalgunlolur.github.io and hard-refresh the page.

For browser-only maintenance, edit `src/data/content.js` to add publication links and engagements. The biography and sections are in `src/pages/`, and the stylesheet is `src/styles/global.css`.

## Local build (optional)

```sh
npm install
npm run build
npm run dev
```

## Editorial checks before broad promotion

- Check final titles, authors, DOIs, publication dates and statuses for the 2026 research entries.
- Add verified dates and source links for talks and media.
- Review wording about current roles and public-facing project descriptions.
- Add only photographs and client details cleared for public use.
- Consider Google Search Console and Bing Webmaster Tools once content is final.

Internal promotion evidence and commercially sensitive proposal figures have deliberately not been published.
