# Carbon Compass — public site

This repository holds **only the published static site** for the Carbon Compass capstone project.
It is generated from the `web/` folder of the private source repository
(`basandaev-afk/VROD-pre-analysis`) and is served by GitHub Pages at:

**https://basandaev-afk.github.io/carbon-compass/**

The site is plain static HTML + JSON + Plotly (via CDN). No build step runs here — the `web/`
folder is uploaded as-is by `.github/workflows/pages.yml` on every push to `main`.

Do not edit files here by hand. Regenerate them in the source repo, then copy `web/` here:

```bash
python3 mvp/build_data.py && python3 mvp/build_site.py   # in VROD-pre-analysis
```

Source: UC Berkeley **VROD v2026-08** (Verra, Gold Standard, ACR, CAR, ART, ISO). Figures are
scenarios, not forecasts; nothing here is financial advice.
