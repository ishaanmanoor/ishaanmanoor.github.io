# Ishaan Manoor | Portfolio

[![Deploy](https://github.com/ishaanmanoor/ishaanmanoor.github.io/actions/workflows/pages.yml/badge.svg)](https://github.com/ishaanmanoor/ishaanmanoor.github.io/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**Live site: https://ishaanmanoor.github.io/**

[![Portfolio home page](og-image.png)](https://ishaanmanoor.github.io/)

My personal portfolio: experience timeline, open source work, education and skills. It is a single static page with no build step and no framework.

## What is on the page

- A Gantt-style experience timeline. Click a role to open its details.
- A sortable open source table whose star counts and last commit dates come live from the GitHub API, with the numbers in the HTML as the fallback.
- A live TradingView ticker tape, a resume menu, and page translation into French and Kannada.
- A layout that collapses to one column on phones.

## Project layout

| File                                    | Purpose                                                                       |
| --------------------------------------- | ----------------------------------------------------------------------------- |
| `index.html`                            | All the content, plus the link preview tags                                   |
| `style.css`                             | The light green theme and every layout                                        |
| `script.js`                             | Scroll reveals, the timeline, the project table and the resume menu           |
| `i18n.js`                               | Translation through the Google Translate widget                               |
| `404.html`, `robots.txt`, `sitemap.xml` | Not found page and search engine files                                        |
| `portrait.webp`, `og-image.png`         | The hero photo and the social preview image                                   |
| `package.json`, config files            | Prettier, ESLint, Stylelint and html-validate. Nothing here ships to the site |

## Editing

- Jobs are `<article class="job">` blocks, listed under the timeline.
- Open source projects are `.lg-row` blocks in the table under `#work`. Set `data-repo` to the GitHub `owner/name`.
- Education entries are `<article class="edu-card">` blocks. Skills are `<li>` chips inside each `.skill-group`.
- Copy an existing block and change the text to add a new entry.
- The page width is set by `--max` in `style.css`, and the nav lines up with it.
- After changing `style.css` or `script.js`, bump the `?v=` number on their tags in `index.html` so browsers fetch the new file.

## Running locally

There is no build. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

## Linting and formatting

Run `npm install` once, then:

```sh
npm run check    # everything CI runs
npm run format   # rewrite files with Prettier
npm run lint     # ESLint, Stylelint and html-validate
```

## Deployment

Every push to `main` runs [`.github/workflows/pages.yml`](.github/workflows/pages.yml). It runs `npm run check` first and, if that passes, publishes only the site files to GitHub Pages. Pull requests run the check but do not deploy. Pages must be set to the GitHub Actions source in the repo settings.

`main` is protected by a repository ruleset: no deletion, no force pushes, and changes from anyone but the owner go through a pull request that passes the `check` job. Dependabot opens a monthly pull request for dependency and Action updates.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md), the [Code of Conduct](CODE_OF_CONDUCT.md) and the [security policy](SECURITY.md).

## License

The code is available under the [MIT License](LICENSE). The written content, resume, photo and logos are © Ishaan Manoor, all rights reserved, and are not covered by that license.
