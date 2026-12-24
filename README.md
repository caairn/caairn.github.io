# Cairn website

Cairn is a free personal finance planner for Windows. This repository contains the public landing page, browser demo, download and supporting documents. It is built from the [source code](https://github.com/caairn/cairn) by `scripts/build-site.sh`.

- [Live website](https://caairn.github.io/cairn/)
- [Browser demo](https://caairn.github.io/cairn/app/) with a sample household to look around in
- [Guided demo](https://caairn.github.io/cairn/app/#demo)
- [Windows download](https://github.com/caairn/cairn/releases/latest/download/Cairn-Windows.zip)

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | Public landing page. |
| `clips/` | Short films of the app in use, at desktop and phone size, each with a still. |
| `img/`, `fonts/` | The logo, the link preview and the README pictures, and the site font. |
| `app/` | Browser version of Cairn: one HTML file with its code, plan data and font inside. |
| `Cairn-Windows.zip` | Retained package archive; the landing-page download buttons link directly to the latest GitHub Release. |
| `terms-of-use.txt` | Terms shown on the website. |
| `sources-and-limits.txt` | Sources, assumptions and limitations behind the app's figures. |
| `cairn/` | A mirrored copy of the site and app under the `/cairn/` path used by the public links above. |

The root-level files and the `cairn/` copy are kept in sync. The browser demo lives in `app/`; it runs entirely in the visitor's browser and stores any changes there.

## About the app

Cairn is educational software. Its figures are estimates for planning, not investment, tax or legal advice. See the [terms of use](terms-of-use.txt).
