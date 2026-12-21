# clj-aus.github.io

The website for clj-aus, Australia's Clojure meetup, live at
[clj-aus.github.io](https://clj-aus.github.io).

It's one static page with no build step. GitHub Pages serves `main` as it is,
so a push to `main` is a deploy. To preview a change, open `index.html` in a
browser, since every path in it is relative.

| File | What it is |
|---|---|
| `index.html` | The whole page, styles included |
| `photos/<date>/` | Photos from each session, in a folder named after its date, like `photos/2026-12-17/` |
| `favicon.png`, `apple-touch-icon.png`, `icon.png` | Browser and home-screen icons |
| `social-card.png` | Preview image when the link is shared |

## After each session

Two blocks on the page change every month. "Next session" gets the date, the
venue and the Meetup link once they're set. "Last session" gets the recap, a
photo, and links to the code and to the session's folder in
[`meetings`](https://github.com/clj-aus/meetings). Photos go in
`photos/<date>/`, like `photos/2026-12-17/session.jpg`, about 1600px wide so the
page stays light. Check them for anything private on a shared screen first.

Each photo is a linked `<img>` inside the `photos` block in "Last session". One
photo fills the width, and two or more line up as a grid.

The org profile in [`.github`](https://github.com/clj-aus/.github) has its own
"Next session" section, so update it at the same time.

## Repositories

| Repo | What's in it |
|---|---|
| [`clj-aus.github.io`](https://github.com/clj-aus/clj-aus.github.io) | The website |
| [`meetings`](https://github.com/clj-aus/meetings) | Session notes, slides and recordings |
| [`brand`](https://github.com/clj-aus/brand) | Logos and media |
| [`.github`](https://github.com/clj-aus/.github) | Org profile and code of conduct |

Want to give a talk? Open an issue on
[`meetings`](https://github.com/clj-aus/meetings). Lightning talks are 5 to 10
minutes and first-time speakers get priority.

## Code of Conduct

[Contributor Covenant v2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
