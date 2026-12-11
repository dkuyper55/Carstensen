# Carstensen 2026 Project Reel

Branded photo slideshow of twelve Carstensen Contracting water and sewer projects (2,094 captioned field photos), split into two parts.

- `index.html` – landing page linking both parts
- `part1/` – Red River Valley 6A, 6B, 6C, 7A · Valentine Interceptor Sewer · Southwest Pipeline
- `part2/` – Beaver Water · TMBC Highway 3 · R&T Water · Cherry Creek · Basin Electric · Private Service Work

Photos are stored in `b/*.json` bundles and loaded on demand, so the pages must be served over HTTP (for example GitHub Pages), not opened straight from disk.

Controls: Space play/pause · ← → step · P project menu · F full screen. Add `#slug` to a part's URL to open a project directly (e.g. `part2/index.html#beaver`).
