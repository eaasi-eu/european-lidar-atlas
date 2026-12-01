# European LiDAR Atlas · EAASI

Interactive map of national LiDAR elevation programmes in Europe, based on the *Elevations for the Nations* series (LIDAR Magazine × EAASI, 2023–2026), checked against public sources to 25 November 2026.

**Live atlas: https://lidar-atlas.eaasi.eu**

## Publishing
- GitHub Pages: Settings → Pages → *Deploy from a branch* → `main`, `/ (root)`.
- Custom domain `lidar-atlas.eaasi.eu`: set in Settings → Pages (stored in the `CNAME` file — do not delete it), with a DNS CNAME record `lidar-atlas` → `eaasi-eu.github.io` in the eaasi.eu DNS (Wix). The `eaasi.eu` domain is verified for the eaasi-eu organisation.

## Files
- `index.html` – the viewer
- `data.json` – country data in English (edit this file to update profiles)
- `lang/*.json` – translations (es, pt, fr, it, de, nl): interface texts and country profiles. The atlas always opens in English; link to another language with `?lang=es` (pt, fr, it, de, nl), e.g. `https://lidar-atlas.eaasi.eu/?lang=es`
- `europe.topo.json` – country boundaries (Natural Earth, simplified)
- `logo-eaasi.png`, `logo-lidarmag.png` – logos

Opening `index.html` by double-click (file://) will not load the data: serve it over http (GitHub Pages, or `python3 -m http.server`).
