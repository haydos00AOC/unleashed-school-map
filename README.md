# Olympics Unleashed — National School Map

Interactive Leaflet map of every Olympics Unleashed school visit across Australia, built in the same style as the LA28 venue map. Organised by **State → School**, with real suburb-level locations.

**Data as of 2026-06-19:** 2,714 schools · 4,328 completed visits · 631,091 students reached · 85 upcoming visits.

## Features

- **Real basemap** (CARTO Light / Dark + OpenStreetMap Street) — toggle top-right
- **Marker clustering** — 2,653 geocoded schools cluster at low zoom and split apart as you zoom in
- **Click any school** → popup + detail panel (sector, suburb, region, visits, students)
- **Sidebar list** synced with the map — search, filter by state/sector, click to fly to a school
- **Favourites (★)** — starred schools persist in your browser; "show favourites only" toggle
- **Layers panel** — School clusters · Density heatmap · Upcoming visits (📍)
- **Colour coding** by sector: Government (blue) · Catholic (purple) · Independent (green)
- Live **stat counters** that update with your filters

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app (Leaflet via CDN) |
| `data.js` | `window.SCHOOLS` (2,714) + `window.UPCOMING` (85) — regenerate from the visit reports |

## Deploy to GitHub Pages

```bash
# from this folder
git init
git add .
git commit -m "Olympics Unleashed national school map"
git branch -M main
git remote add origin https://github.com/haydenlgbushell-source/unleashed-school-map.git
git push -u origin main
```

Then in the repo: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
Live at `https://haydenlgbushell-source.github.io/unleashed-school-map/`.

## Notes

- Geocoding is **suburb-level** (matched against the public Australian locality gazetteer): every school sits on its suburb centroid; coincident schools get a tiny offset so they don't stack.
- **2,653 of 2,714** schools are mapped; the 61 without a matched suburb still appear in the sidebar list (greyed) but aren't plotted.
- Requires internet at runtime for the basemap tiles and the Leaflet CDN scripts — fine on GitHub Pages.
