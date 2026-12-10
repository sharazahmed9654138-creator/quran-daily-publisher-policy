# Quran Daily Publisher policy pages

This folder contains static HTML policy pages for the current local-only Quran Daily Publisher workflow. Facebook and Instagram connection and publishing are planned; they are not implemented.

## Complete the marked details first

Before publishing, replace the bracketed placeholders with details you have verified:

- `privacy.html`: effective date, developer/operator name, privacy contact email or postal address.
- `terms.html`: effective date, developer/operator name, governing jurisdiction if applicable after review, and developer contact email or postal address.

Do not publish the pages with placeholders still in them. Review the statements against your actual practices. In particular, the Privacy Policy says user information is not sold.

## Publish with GitHub Pages

The simplest setup is a dedicated **public** GitHub repository containing only these three files. GitHub Pages is available for public repositories on GitHub Free. A Pages site is publicly accessible, so do not upload application files or private information to this repository.

1. Create a public repository on GitHub. For example, name it `quran-daily-publisher-policies`.
2. Upload the **contents of this folder** to the repository root so the root contains:

   ```text
   README.md
   privacy.html
   terms.html
   ```

3. Commit the files to the `main` branch.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main**, choose folder **/(root)**, then click **Save**.
7. Wait for the Pages deployment to complete. The site URL appears in **Settings → Pages**. Open it and confirm both pages load over HTTPS.

The policy page URLs will be the site URL followed by `/privacy.html` and `/terms.html`. For a repository named `quran-daily-publisher-policies`, they will typically look like:

```text
https://<OWNER>.github.io/quran-daily-publisher-policies/privacy.html
https://<OWNER>.github.io/quran-daily-publisher-policies/terms.html
```

Use the actual URL shown in GitHub Pages settings. Add those final HTTPS URLs to the app's `QDP_PRIVACY_POLICY_URL` and `QDP_TERMS_URL` environment variables when configuring generation. The application independently checks that each URL resolves publicly and serves over HTTPS; a local file or localhost URL does not satisfy that check.

For the current GitHub interface and publishing-source options, see [GitHub's documentation for configuring a Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
