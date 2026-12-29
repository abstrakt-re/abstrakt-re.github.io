# abstrakt-re.github.io

The home page of https://abstraktre.com/, served by GitHub Pages from `main`. Plain HTML, with nothing to build.

Each project is its own repository under `abstrakt-re`, served at `abstraktre.com/<repository>/`:

| Project | Site | Repository |
| --- | --- | --- |
| Wave Log | https://abstraktre.com/wave-log/ | [abstrakt-re/wave-log](https://github.com/abstrakt-re/wave-log) |

`index.html` reads Wave Log's latest brief from `/wave-log/data/today.json` in the browser, so the home page doesn't need rebuilding when Wave Log publishes.

`about/index.html` is the About me page, at https://abstraktre.com/about/. It carries its own copy of the styles it shares with the home page.

`robots.txt` points search engines to Wave Log's sitemap.
