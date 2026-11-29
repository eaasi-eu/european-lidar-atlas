# European LiDAR Atlas · EAASI

Interactive map of national LiDAR elevation programmes in Europe, based on the *Elevations for the Nations* series (LIDAR Magazine × EAASI, 2023–2026), checked against public sources to 25 November 2026.

## Publish on GitHub Pages
1. Create a repository and upload all files in this folder to its root.
2. Settings → Pages → Source: *Deploy from a branch* → branch `main`, folder `/ (root)`.
3. The atlas is published at `https://<user>.github.io/<repo>/`.

## Files
- `index.html` – the viewer
- `data.json` – country data in English (edit this file to update profiles)
- `lang/*.json` – translations (es, pt, fr, it, de, nl): interface texts and country profiles; English is the default
- `europe.topo.json` – country boundaries (Natural Earth, simplified)
- `logo-eaasi.png`, `logo-lidarmag.png` – logos

Opening `index.html` by double-click (file://) will not load the data: serve it over http (GitHub Pages, or `python3 -m http.server`).
