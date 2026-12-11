# Landing pages (2020–2021)

Eight commissioned landing pages I built as a freelance front-end developer in 2020–2021, from client designs: responsive layout, SCSS/BEM, Gulp builds, vanilla JS and jQuery.

In chronological order:

| # | Project | Demo | Source |
|---|---|---|---|
| 1 | Bouncy | [demo](https://volvoldis.github.io/landing_pages/bouncy/) | [`bouncy/src`](bouncy/src) |
| 2 | Granit | [demo](https://volvoldis.github.io/landing_pages/granit/) | [`granit/src`](granit/src) |
| 3 | Eddie's Car | [demo](https://volvoldis.github.io/landing_pages/eddies-cars/) | [`eddies-cars/src`](eddies-cars/src) |
| 4 | Houses | [demo](https://volvoldis.github.io/landing_pages/houses/) | [`houses/src`](houses/src) |
| 5 | 23 Degree | [demo](https://volvoldis.github.io/landing_pages/23degree/) | [`23degree/src`](23degree/src) |
| 6 | Advogrand | [demo](https://volvoldis.github.io/landing_pages/advo-agency/) | [`advo-agency/src`](advo-agency/src) |
| 7 | Seven Continents | [demo](https://volvoldis.github.io/landing_pages/seven-continent/) | [`seven-continent/src`](seven-continent/src) |
| 8 | Yoga Tours | [demo](https://volvoldis.github.io/landing_pages/yoga-tours/) | [`yoga-tours/src`](yoga-tours/src) |

## Structure

Each folder is a standalone project: `src/` (sources), `dist/` (build output), `gulpfile.js`.
On push to `main`, a GitHub Actions workflow copies every `*/dist` into one site and deploys it to GitHub Pages; each landing is served at `/landing_pages/<folder>/`.

## Notes

- The original contact forms posted to a PHP script. GitHub Pages is static, so the forms run in demo mode: a small inline script answers `server.php` requests locally and shows a "form submission is disabled" notice.
- The build toolchain (Gulp 4 + `node-sass`) dates from 2020 and does not install on current Node; `dist/` is committed as built.
