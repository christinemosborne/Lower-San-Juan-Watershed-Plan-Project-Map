# Lower San Juan Watershed — Water Quality Project Map

Interactive public-facing map for tracking water quality projects and priority areas across the Lower San Juan Watershed.

**Built with:** Leaflet.js · GitHub Pages · plain JSON data files

---

## Deployment (GitHub Pages)

1. Push this entire folder to a GitHub repository (or add it to your existing UDWQ repo).
2. Go to **Settings → Pages → Source → main branch / root folder**.
3. Your map will be live at `https://<your-org>.github.io/<repo-name>/`.

> **Note:** The map requires a real web server to fetch the JSON data files. It will NOT work when opened directly as a local file (`file://`). To test locally, use VS Code Live Server, Python's `http.server`, or any local dev server.

---

## Adding or editing projects

Open **`data/projects.json`** and add a new object to the array. Each project has these fields:

```json
{
  "id": "proj-009",              ← unique ID (no spaces, no duplicates)
  "name": "Project display name",
  "type": "erosion",             ← see Type values below
  "lat": 37.350,                 ← decimal degrees latitude
  "lng": -109.600,               ← decimal degrees longitude
  "status": "complete",          ← "complete" | "ongoing" | "planned"
  "year": 2024,
  "description": "Full description shown in the detail panel.",
  "partners": ["Partner A", "Partner B"],
  "funding": "319 Nonpoint Source Grant",
  "cost": 120000,                ← total project cost in dollars (integer)
  "contact": "Name, Agency (email)"
}
```

### Type values

| Value | Layer color | Used for |
|---|---|---|
| `erosion` | Red | Streambank stabilization, gully treatment, sediment reduction |
| `bacteriological` | Purple | Livestock exclusion, WWTP assessment, MST studies |
| `heavy_metals` | Dark orange | Mine drainage, metals remediation |
| `radiological` | Orange | Uranium monitoring, legacy mine sites |
| `habitat` | Green | Riparian restoration, tamarisk removal, fish passage |

### Marker appearance by status

- **complete** — solid filled circle
- **ongoing** — dashed ring
- **planned** — dotted ring

---

## Adding or editing priority areas

Open **`data/priority-areas.json`** and add a new GeoJSON Feature inside the `"features"` array.

```json
{
  "type": "Feature",
  "properties": {
    "type": "erosion",                     ← same type values as projects
    "name": "Priority zone name",
    "description": "Why this area is a priority.",
    "priority": "high"                     ← "high" or "medium"
  },
  "geometry": {
    "type": "Polygon",
    "coordinates": [[
      [-109.52, 37.65],
      [-109.38, 37.65],
      [-109.38, 37.55],
      [-109.52, 37.55],
      [-109.52, 37.65]   ← first and last point must match to close the polygon
    ]]
  }
}
```

**Tips for getting polygon coordinates:**
- Draw your polygon in [geojson.io](https://geojson.io) and copy the coordinate array.
- Export from ArcGIS Pro/Online as GeoJSON and paste the geometry block.
- Use Google Earth to trace an area, export as KML, then convert at [mygeotools.com](https://mygeotools.com).

Priority styling:
- `"high"` → darker fill (18% opacity), solid border
- `"medium"` → lighter fill (10% opacity), dashed border

---

## File structure

```
wq-map/
├── index.html          ← the map (edit header text, colors here)
├── README.md
└── data/
    ├── projects.json       ← all project points
    └── priority-areas.json ← all priority area polygons
```

---

## Customization notes

**Change the map center/zoom:** In `index.html`, find:
```javascript
map = L.map('map').setView([37.35, -109.55], 9);
```
Adjust the coordinates and zoom level (9 = county scale, 11 = city scale).

**Change the basemap:** The map uses CartoDB Light by default. To switch to USGS Topo imagery, replace the tileLayer URL with:
```
https://basemap.nationalmap.gov/arcgis/rest/services/USGSTopo/MapServer/tile/{z}/{y}/{x}
```

**Add a new layer type:** Add a new color to `TYPE_COLORS` and `TYPE_LABELS` in the script, then add a corresponding toggle row in the sidebar HTML.
