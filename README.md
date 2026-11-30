# RealmWeave

**Procedural Bird's-Eye Fantasy Map Generator & Cartographer's Desk**

RealmWeave is a zero-dependency, 100% client-side web application for generating photorealistic satellite-style fantasy maps and decorating them with terrain-aware roads, top-down settlements, kingdom borders, and curved cartographic typography.

![LOGO](./realmWeave.webp)

> *To capture the screenshot above for your repository: open `realmweave.html`, click **Export High-Res PNG** on the default **Kingdom of Valen** map (Seed `77419`), and save the file to `screenshots/kingdom-of-valen.png`.*

---

## Key Features

### 1. Procedural Satellite Terrain Engine (No AI Required)
* **Three Map Scales:**
  * **World:** Multi-continent tectonic plates, latitude-driven climate bands, and polar ice caps.
  * **Continent:** Dramatic primary landmass with bays, peninsulas, inland seas, and offshore archipelagos.
  * **Kingdom:** Regional valley-and-alpine scale proportioned for roads, ports, castles, and local landmarks.
* **Hydraulic Droplet Erosion:** Simulates thousands of water droplets eroding peaks and depositing sediment to carve natural dendritic gullies, ridges, and alluvial plains.
* **Climate & Rain-Shadow Biomes:** Computes temperature (latitude + altitude lapse rate) and moisture (west-to-east prevailing winds + mountain rain shadows) to blend glacial snowpeaks, alpine tundra, dense forest canopies, grasslands, arid deserts, coastal beaches, and depth-tinted ocean bathymetry.
* **Real-Time Raymarched Shadows:** Interactive brass **Sun Azimuth** dial and elevation controls cast directional shadows across valleys and cliffs in real time.

### 2. Post-Generation Sculpting & Biome Painting
* **Terrain Brushes:** *Raise Land*, *Lower / Sea*, *Mountain Ridge*, *Smooth*, and *Carve River Channel* with adjustable brush radius and strength.
* **Biome Pigments:** Paint *Forest*, *Arid Desert*, *Glacial Tundra*, *Volcanic Ash*, *Lush Plains*, or restore *Natural Auto* climate biomes directly onto the map.
* **Multi-Step Undo (`Ctrl+Z`):** Reverts terrain sculpts, biome painting, and cartographic placements.

### 3. Smart Roads, Top-Down Structures & Typography
* **A\* Terrain-Aware Smart Roads:** Click a start and end point on land to automatically pathfind around steep mountain peaks, hug valleys, and cross rivers at narrow fords—smoothed with Catmull-Rom splines in *Dirt Track* or *Stone Highway* styles.
* **Top-Down Realistic Architecture:** Stamp *Walled Castles*, *Villages*, *Coastal Ports*, *Watchtowers*, *Ancient Ruins*, and *Stone Bridges* with ground-blending pads and sun-matched drop shadows.
* **Kingdom Borders:** Trace custom polygon realm boundaries with translucent heraldic fills and calligraphic dashed borders.
* **Curved & Hierarchical Labels:** Place curved arc or rotated labels scaled by hierarchy (*Continent*, *Kingdom*, *Region*, *City*, *Village*).

### 4. Cartographer's Desk Interface & Exports
* **Medieval & Magic Desk Aesthetic:** Aged parchment drawers, walnut and leather toolbars, brushed brass sliders, and crimson wax-seal action buttons.
* **Master Panel Toggle:** Keep ~90% of the viewport open for the map, collapse individual drawers, or use **Collapse / Expand All Panels** in the top bar.
* **Local Persistence & Exports:** Export crisp **2x High-Resolution PNG** images (with toggleable layers for clean terrain-only exports) and save/load full editable map states locally as `.json` files.

---

![Kingdom of Valen — Example Map](./realmWeaveExampleValen.webp)

---

## Getting Started

RealmWeave runs completely in the browser with no build step, server, or API keys required:

1. Clone or download this repository.
2. Open `realmweave.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Use the **World Forge** drawer to pick a scale (`World`, `Continent`, or `Kingdom`), enter or roll a seed, and click **Forge Realm**.

---

## Controls & Shortcuts

| Action | Control |
| :--- | :--- |
| **Pan Map** | Drag with mouse (in *Pan / Inspect* mode) or hold `Space` + Drag in any mode |
| **Zoom In / Out** | Mouse scroll wheel or `+` / `−` buttons in the top bar |
| **Inspect / Move / Edit** | Click any structure, label, road, or border in *Pan / Inspect* mode |
| **Close Kingdom Border** | Double-click final vertex or click **Close Territory** |
| **Undo Last Edit** | `Ctrl + Z` / `Cmd + Z` or click **Undo** in the top bar |

---

## Project Structure

```text
├── realmweave.html                 # Complete self-contained application (UI, Terrain Engine, Cartography & Shaders)
├── README.md                       # Project documentation
└── screenshots/
    └── kingdom-of-valen.png        # High-resolution showcase export (Seed 77419)
```

---

## License

MIT License — free to use, modify, and share for your tabletop campaigns, worldbuilding projects, and games.
```