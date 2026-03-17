# 3D Mine Lab

A high-performance **3D mining command center** built with Next.js and React Three Fiber. Visualizes mining terrain, orthomosaic imagery, and slice plan grids in an interactive 3D environment — enabling forecasting, cut analysis, and block model exploration directly in the browser.

## Screenshots

<!-- Add screenshots to the /screenshots folder to display them here -->
![3D Terrain Visualization](screenshots/terrain_3d.png)
![Slice Plan Grid Overlay](screenshots/sliceplan_grid.png)
![Block Model Visualization](screenshots/block_model.png)
![Mining Cut Analysis](screenshots/cut_analysis.png)

> _Place your `.png` screenshots in the `screenshots/` folder and update the filenames above._

---

## Features

- **DEM-based 3D terrain mesh** — Downsampled digital elevation model rendered as a textured 3D surface
- **Orthomosaic texture mapping** — Aerial survey imagery draped over terrain, aligned to UTM geobounds
- **Slice plan grid rendering** — Interactive elevation-level slice plans with analytics overlay
- **Block model visualization** — GPU-instanced rendering for large-scale block model data
- **Forecasting / cut operations** — Apply virtual mining cuts to the DEM and preview excavation volumes
- **Exploratory analysis** — Clip plane and cut-surface rendering for section-level analysis
- **Admin upload panel** — Upload DEM, orthomosaic, and slice plan data without redeployment

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 13+ |
| 3D Rendering | React Three Fiber + Three.js |
| Styling | Tailwind CSS |
| Backend API | Next.js API routes |
| Spatial Data | GeoTIFF (UTM), Shapefile ZIP, CSV |

---

## Getting Started

### Prerequisites
- Node.js 18+
- npm 9+ (or pnpm / yarn)
- GPU-capable browser (Chrome / Edge / Firefox)

### Install & Run

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### Production Build

```bash
npm run build
npm start
```

### Useful Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build production bundle |
| `npm start` | Run production server |
| `npm run generate-sliceplans` | Generate slice plans from source data |
| `npm run clean` | Clean temporary generated outputs |

---

## Data Inputs

Upload data via the **Admin panel** at `/admin/upload`:

- **DEM GeoTIFF** — Elevation raster in UTM meters (e.g., EPSG:32644)
- **Orthomosaic GeoTIFF/JPG/PNG** — Aerial imagery in the same UTM CRS
- **Slice plan CSV or Shapefile ZIP** — Mining block data in UTM meters

The backend stores files and exposes them through API routes under `/api/files/*` and `/api/sliceplans/*`.

---

## Project Structure

```
3D-Mine-Lab/
├── pages/          # Next.js routes & API handlers
├── components/     # UI and 3D scene components
│   ├── 3d/         # Three.js / R3F scene components
│   └── minePlanning/
├── utils/          # Data loaders, parsers, geometry utilities
├── scripts/        # Offline helpers (slice plan generation, cleanup)
├── config/         # World units and settings
├── context/        # React context providers
├── styles/         # Global CSS
├── screenshots/    # Project screenshots (portfolio)
└── README.md
```

---

## Troubleshooting

- **Large datasets slow to load** — Watch the browser console for downsampling progress; this is expected for high-res DEMs.
- **Ortho / DEM misalignment** — Ensure both files are reprojected to the same UTM EPSG code before upload.

---

## License

Internal project — InstaDigIN / UTCL. See your organization policy.

---

> **Note:** This repository is a portfolio showcase. Source code is proprietary (InstaDigIN / UTCL internal project). For inquiries, reach out via [planwithdata.github.io](https://planwithdata.github.io).
