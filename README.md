# Fourth National Climate Assessment redesign

A design project by Samad Arouna. It presents the key messages from three chapters of the *Fourth National Climate Assessment, Volume II* (U.S. Global Change Research Program, 2018): **Water, Forests and Human Health.** It was first built in 2019 for an introductory web design course and was redesigned in 2026.

> This is a design project, not an official website. It is not affiliated with or endorsed by the U.S. Global Change Research Program. The report text is quoted from NCA4 Volume II.

## Design

- **A sober, report-like voice.** Spectral, a serif drawn for reading on screens, carries both headlines and text. Karla is used only for navigation and small labels.
- **The report's own structure.** Each chapter of NCA4 opens with numbered key messages, so the numbers are set large and light as the one bold element on the page.
- **Nature palette.** Mist, deep water, canopy green and ochre, taken from the chapters' own subjects.
- **Light pages.** Plain HTML and CSS, no JavaScript. Photos are WebP in two sizes (800 and 1600 px) and load lazily.

## Files

| Path | What it holds |
| --- | --- |
| `index.html` | Home: about the report and the three chapters |
| `water.html`, `forests.html`, `human-health.html` | One page per chapter with its key messages |
| `assets/css/site.css` | All styles |
| `assets/img/` | Photos |
| `vercel.json` | Hosting settings (clean URLs, image caching) |

Deployed on Vercel. Open `index.html` in a browser to view it locally.
