# Contributing

This is my personal portfolio, so the content (experience, projects, photo, resume) is mine and not open to change. Bug reports and fixes to the site itself are welcome.

## Good contributions

- Typos, broken links, or wrong facts
- Layout, accessibility, or performance problems, ideally with a browser, a screen size and a screenshot
- Fixes to the tooling or the workflow

Open an [issue](../../issues/new/choose) first if the change is more than a small fix.

## Setup

There is no build step. You need Node 22 or newer for the checks.

```sh
npm install
python3 -m http.server --directory site
```

## Before opening a pull request

```sh
npm run check
```

That runs Prettier, ESLint, Stylelint and html-validate, the same as CI. A pull request cannot be merged until the `check` job passes. `npm run format` fixes formatting for you.

Keep the change small and focused. If you change the CSS, JS, images or icons under `site/assets/`, bump the `?v=` number on their tags in `site/index.html` so browsers fetch the new file.

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md). Contributions to the code are covered by the [MIT license](../LICENSE). My photo, resume and written content are not open to reuse; see [LICENSE-CONTENT.md](../LICENSE-CONTENT.md).
