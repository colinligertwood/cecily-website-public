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

- Every page shares `style.css`. The wordmark and the objects are inline SVG. The app icons, used on the news page, are images in `icons/`.
- Pages are built like the icons: a tile of flat colour, one large object on it, and one pale detail. Each app has three colours, `--t` (tile), `--o` (object) and `--p` (pale), set by the class `budget`, `cards` or `tasks`. Everything else is white, ink and one light grey.
- Headings and app names use Archivo Black, everything else Archivo, both in `fonts/`. The sizes of type are at the top of `style.css`, from `--small` to `--display`, and grow with the window. Lines of text stop at `--measure`, about 70 characters.
- The front page is short: the headline, a square tile for each app (`.tile`) that says what it's for and where it runs, and what Cecily never asks of a household (`.trust`). The apps are always in the same order: Tasks, Budget, Cards.
- Each app's page tells one story, in four numbered steps (`.steps`), each with a drawing. On wide pages they're two by two, each under its drawing. On narrow pages they're a strip to swipe. What the story leaves out is in the list at the foot of the page.
- The drawings (`.drawing`) are inline SVG, 1600 by 1000, in the app's three colours and white. Each page's are made from its object: houses and money for Budget, cards and receipts for Cards, a pencil and slips of paper for Tasks. Words in them are at least 54 units high, so they can be read on a phone. When a drawing is pointed at, its `.from` parts move into place and its `.fade` parts appear, in the order of their `--i`; on touch screens, and with reduced motion, they're still.
- Under the story is the app itself (`.window`). Cecily Cards and Cecily Tasks show a Mac's window and an iPhone's screen side by side, at the same height. Cecily Budget, for Mac only, shows its window alone, cropped at its foot until it's clicked: it's a checkbox's label. On narrow pages they're swiped across: Cards' and Tasks' whole, and Budget's with its title bar and sidebar cut off, so its flow of money is large enough to read. Those cuts are measured in `style.css` against the picture, so check them when it's replaced. These pictures, in `pictures/`, are AVIF, of a made-up household.
- In browsers that support view transitions between pages, pages fade into each other and an app's object slides in. Elsewhere, and for visitors who ask their system for reduced motion, the page changes as usual.
- Below 720 pixels everything stacks into one column.

## Rights

The site's words, pages and artwork, and the Cecily name, wordmark and icons, belong to Colin Ligertwood, with all rights reserved: see `NOTICE`. Archivo and Archivo Black are under the SIL Open Font License: see `fonts/Archivo-OFL.txt` and `fonts/ArchivoBlack-OFL.txt`.
