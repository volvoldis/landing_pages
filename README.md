# Landing pages (2020–2021)

Eight landing pages I built in 2020–2021 while learning front-end: semantic HTML, SCSS, BEM, Gulp 4, vanilla JS.

**Live:** https://volvoldis.github.io/landing_pages/

| Project | Demo | Source |
|---|---|---|
| 23 Degree | [demo](https://volvoldis.github.io/landing_pages/23degree/) | [`23degree/src`](23degree/src) |
| Advogrand | [demo](https://volvoldis.github.io/landing_pages/advo-agency/) | [`advo-agency/src`](advo-agency/src) |
| Bouncy | [demo](https://volvoldis.github.io/landing_pages/bouncy/) | [`bouncy/src`](bouncy/src) |
| Eddie's Cars | [demo](https://volvoldis.github.io/landing_pages/eddies-cars/) | [`eddies-cars/src`](eddies-cars/src) |
| Granit | [demo](https://volvoldis.github.io/landing_pages/granit/) | [`granit/src`](granit/src) |
| Houses | [demo](https://volvoldis.github.io/landing_pages/houses/) | [`houses/src`](houses/src) |
| Seven Continents | [demo](https://volvoldis.github.io/landing_pages/seven-continent/) | [`seven-continent/src`](seven-continent/src) |
| Yoga Tours | [demo](https://volvoldis.github.io/landing_pages/yoga-tours/) | [`yoga-tours/src`](yoga-tours/src) |

## Structure

Each folder is a standalone project: `src/` (sources), `dist/` (build output), `gulpfile.js`.
On push to `main`, a GitHub Actions workflow copies every `*/dist` into one site and deploys it to GitHub Pages.

## Notes

- The original contact forms posted to a PHP script. GitHub Pages is static, so the forms run in demo mode: a small inline script answers `server.php` requests locally and shows a "form submission is disabled" notice.
- The build toolchain (Gulp 4 + `node-sass`) dates from 2020 and does not install on current Node; `dist/` is committed as built.
