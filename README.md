# Amare Mulatie Dehnaw · Academic website

This repository contains the editable Jekyll source for a faculty website built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template.

## Publish on GitHub Pages

1. Create a public GitHub repository named `YOUR-USERNAME.github.io` using your actual GitHub username.
2. Extract the ZIP and put its contents in the repository root, including the hidden `.github` directory. Use Git or GitHub Desktop so the deployment workflow is included.
3. In the repository, open **Settings → Pages**, then choose **GitHub Actions** as the source.
4. In **Actions**, open **Deploy Academic Pages template site to Pages** and select **Run workflow** if the site has not deployed automatically. The workflow runs on pushes to `main` and `master`.
5. When deployment succeeds, open **Settings → Pages → Visit site**.

## Edit the website

| Content | File |
| --- | --- |
| Name, photo, affiliation, profile links | `_config.yml` |
| Homepage and biography | `_pages/about.md` |
| Research | `_pages/research.md` |
| Journal and conference publications | `_pages/publications.md` |
| Teaching | `_pages/teaching.md` |
| Talks and workshops | `_pages/talks.md` |
| HTML CV | `_pages/cv.md` |
| Top menu | `_data/navigation.yml` |

The site uses your browser's saved theme choice after you click the sun/moon icon. Before publication, review the public profile and affiliation. The homepage describes the NTPU appointment as incoming until February 1, 2027.

## Local Jekyll preview

With Ruby, Bundler, and Node.js installed, run:

```sh
bundle install
npx --yes uglify-js assets/js/plugins/jquery.greedy-navigation.js assets/js/_main.js assets/js/theme.js -c -m -o assets/js/main.min.js
bundle exec jekyll serve
```

Open http://localhost:4000.
