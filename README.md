# Ishaan Manoor | Portfolio

[![Deploy](https://github.com/ishaanmanoor/ishaanmanoor.github.io/actions/workflows/pages.yml/badge.svg)](https://github.com/ishaanmanoor/ishaanmanoor.github.io/actions/workflows/pages.yml)
[![Code: MIT](https://img.shields.io/badge/code-MIT-green.svg)](LICENSE)
[![Content: all rights reserved](https://img.shields.io/badge/content-all%20rights%20reserved-lightgrey.svg)](LICENSE-CONTENT.md)

**Live site: https://ishaanmanoor.github.io/**

[![Portfolio home page](site/assets/images/og-image.png)](https://ishaanmanoor.github.io/)

My personal portfolio: experience timeline, open source work, education and skills. It is a single static page with no build step and no framework.

## What is on the page

- A Gantt-style experience timeline. Click a role to open its details.
- A sortable open source table whose star counts and last commit dates come live from the GitHub API, with the numbers in the HTML as the fallback.
- A live TradingView ticker tape, a resume menu, and page translation into French and Kannada.
- A layout that collapses to one column on phones.

## Project layout

Only `site/` is published. Everything else is tooling and docs.

| Path                             | Purpose                                                                      |
| -------------------------------- | ---------------------------------------------------------------------------- |
| `site/index.html`                | All the content, plus the link preview tags                                  |
| `site/404.html`                  | Not found page                                                               |
| `site/robots.txt`, `sitemap.xml` | Search engine files                                                          |
| `site/favicon.ico`               | Stays at the site root because browsers request it there                     |
| `site/assets/css/`               | `style.css`: the light green theme and every layout                          |
| `site/assets/js/`                | `script.js` (timeline, project table, resume menu), `i18n.js` (translation)  |
| `site/assets/images/`            | The hero portrait and the social preview image                               |
| `site/assets/icons/`             | App icons, small favicons and the web manifest                               |
| `site/assets/resume/`            | `Ishaan_Manoor_Resume.pdf`, linked from the Resume menu                      |
| `.github/`                       | Workflow, issue and PR templates, Dependabot, contributing and security docs |
| `package.json` and dotfiles      | Prettier, ESLint, Stylelint and html-validate configuration                  |

## Editing

- Jobs are `<article class="job">` blocks, listed under the timeline.
- Open source projects are `.lg-row` blocks in the table under `#work`. Set `data-repo` to the GitHub `owner/name`.
- Education entries are `<article class="edu-card">` blocks. Skills are `<li>` chips inside each `.skill-group`.
- Copy an existing block and change the text to add a new entry.
- The page width is set by `--max` in `site/assets/css/style.css`, and the nav lines up with it.
- After changing the CSS, JS, images or icons, bump the `?v=` number on their tags in `site/index.html` so browsers fetch the new file.
- To update the resume, replace `site/assets/resume/Ishaan_Manoor_Resume.pdf` with the new file under the same name.

## Running locally

There is no build. Serve the `site` folder:

```sh
python3 -m http.server --directory site
```

## Linting and formatting

Run `npm install` once, then:

```sh
npm run check    # everything CI runs
npm run format   # rewrite files with Prettier
npm run lint     # ESLint, Stylelint and html-validate
```

## Deployment

Every push to `main` runs [`.github/workflows/pages.yml`](.github/workflows/pages.yml). It runs `npm run check` first and, if that passes, publishes the `site/` folder to GitHub Pages. Pull requests run the check but do not deploy. Pages must be set to the GitHub Actions source in the repo settings.

`main` is protected by a repository ruleset: no deletion, no force pushes, and changes from anyone but the owner go through a pull request that passes the `check` job. Dependabot opens a monthly pull request for dependency and Action updates.

## Contributing and security

See [CONTRIBUTING.md](.github/CONTRIBUTING.md), the [Code of Conduct](.github/CODE_OF_CONDUCT.md) and the [security policy](.github/SECURITY.md).

## License

- **Code:** the [MIT License](LICENSE).
- **Content:** my photo, resume, written text, name and logos are © Ishaan Manoor, all rights reserved. They may not be copied or reused without permission. See [LICENSE-CONTENT.md](LICENSE-CONTENT.md).

If you want to build your own site from this code, swap out everything listed in the content license first.
