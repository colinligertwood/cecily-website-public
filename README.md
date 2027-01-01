# Cecily website

The website for the Cecily apps, Cecily Budget, Cecily Cards and Cecily Tasks, served at [cecily.app](https://cecily.app). The apps' code is on GitHub: [Budget](https://github.com/colinligertwood/cecily-budget-public), [Cards](https://github.com/colinligertwood/cecily-cards-public), [Tasks](https://github.com/colinligertwood/cecily-tasks-public) and [CecilyKit](https://github.com/colinligertwood/cecily-kit-public), the package they share.

| Page | File |
| --- | --- |
| Front page | `index.html` |
| Cecily Budget | `budget.html` |
| Cecily Cards | `cards.html` |
| Cecily Tasks | `tasks.html` |
| News and releases | `news.html` |
| Privacy | `privacy.html` |

## How it's built

Plain HTML and CSS, with no build step and no scripts. Open `index.html` in a browser to see it.

- Every page shares `style.css`. The wordmark, the objects and the pictures of the apps are inline SVG. The app icons, used on the news page, are images in `icons/`.
- Pages are built like the icons: a tile of flat colour, one large object on it, and one pale detail. Each app has three colours, `--t` (tile), `--o` (object) and `--p` (pale), set by the class `budget`, `cards` or `tasks`. Everything else is white, ink and one light grey.
- Headings and app names use Archivo Black, everything else Archivo, both in `fonts/`.
- In browsers that support view transitions between pages, pages fade into each other and an app's object slides in. Elsewhere, and for visitors who ask their system for reduced motion, the page changes as usual.
- Below 720 pixels everything stacks into one column.

## Rights

The site's words, pages and artwork, and the Cecily name, wordmark and icons, belong to Colin Ligertwood, with all rights reserved: see `NOTICE`. Archivo and Archivo Black are under the SIL Open Font License: see `fonts/Archivo-OFL.txt` and `fonts/ArchivoBlack-OFL.txt`.
