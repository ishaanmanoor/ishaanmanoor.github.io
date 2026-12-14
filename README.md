# Portfolio

Personal portfolio for Ishaan Manoor. It is a single static page with no build step.

## Files

`index.html` holds all the content, including a TradingView ticker tape under the hero. `style.css` handles the light green theme, the two column hero with a photo slot, and the experience and work layouts, which collapse to one column on phones. `script.js` fades each section in as it scrolls into view.

## Editing

Jobs are `<article class="job">` blocks. Open source projects are `.lg-row` blocks in the table under `#work`. Set `data-repo` to the GitHub `owner/name` and the script refreshes the star count and last commit date from the GitHub API when the page loads. The numbers written in the HTML are the fallback if that request fails. Visitors can sort the table by name, stars, or last commit. Education entries are `<article class="edu-card">` blocks, and skills are `<li>` chips inside each `.skill-group`. Copy one and change the text to add a new entry. The portrait is `portrait.webp`. The page width is set by `--max` in `style.css`, and the nav lines up with it. After changing `style.css` or `script.js`, bump the `?v=` number on their tags in `index.html` so browsers fetch the new file instead of a cached one.

## Running locally

Open `index.html` in a browser, or serve the folder with any static server such as `python3 -m http.server`.

Docs: [TradingView ticker tape widget](https://www.tradingview.com/widget-docs/widgets/tickers/ticker-tape/), [Python http.server](https://docs.python.org/3/library/http.server.html)

## Linting and formatting

Run `npm install` once, then `npm run check` to run everything CI runs. `npm run format` rewrites files with Prettier. `npm run lint` runs ESLint on the scripts, Stylelint on `style.css`, and html-validate on `index.html`.

## The portrait

`portrait.webp` is deliberately a 44 by 52 pixel version of the photo, scaled up with `image-rendering: pixelated`, so the repo and the live site never contain a recognizable picture. Keep the original outside the repo.

## Deployment

Every push to `main` runs `.github/workflows/pages.yml`. It runs `npm run check` first and, if that passes, publishes the site files (not the tooling) to GitHub Pages. Pull requests run the check only. In the repo settings under Pages, the source has to be set to GitHub Actions once. The site lives at https://ishaanmanoor.github.io/.

Docs: [Publishing with a custom GitHub Actions workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
