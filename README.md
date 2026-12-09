# Aravind Goud · DevOps portfolio

A static portfolio built with HTML and CSS. No account, API, package install, or build command is needed. The case studies describe work without exposing internal URLs, infrastructure identifiers, private repositories, or personal phone/email details.

## Preview

Open `index.html` directly, or run `python -m http.server 8000` from this directory and open http://localhost:8000.

## Publish on GitHub Pages

1. Create a repository (use a public repo if you’re on GitHub Free).
2. Unzip the download and add **the files inside** the ZIP to the repository root on `main`. Keep the `assets` folder. `.nojekyll` is included to skip the Jekyll build; if your upload picker hides dotfiles, you can add the empty file on GitHub.
3. In the repo, go to **Settings → Pages**. Under Source, choose **Deploy from a branch**, then **main** and **/(root)**. Save. If the repo uses a different default branch, select it instead.
4. Once deployment completes, use **Visit site** on the Pages settings screen to open the published URL.

[GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Edit your details

- Edit `index.html` to update copy, projects, or the LinkedIn contact link. If you want a GitHub button, add your verified profile URL alongside the existing contact link.
- Edit the color variables at the top of `assets/style.css` to change the palette.
- Review all public copy before publishing. Add only public project links, and remove details or metrics your employer does not allow you to share.
- If you decide to offer a résumé download, make a public-safe copy first. An application résumé is not bundled.
