# The Missing Ten Days

In October 1582 people went to bed on the 4th and woke up on the 15th. Pick a country and find the hole in its calendar.

**Live site:** https://vadym-rogynskyi.github.io/the-missing-ten-days/

![Screenshot of The Missing Ten Days](cover.jpg)

## What it does

- Tear-off calendar that skips days country by country
- Drift machine showing why Easter was sliding
- Convert any date between old and new style
- The year with a 30 February
- One famous riot that probably never happened

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
