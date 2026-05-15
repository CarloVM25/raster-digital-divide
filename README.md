# Brecha Digital Territorial — Cusco, Perú

Geospatial raster analysis of the territorial digital divide in the Cusco region using NASA VIIRS nighttime lights and mobile coverage data.

---

## Research Question

> **Where does economic activity outpace digital connectivity in Cusco, and which territories face the highest risk of double exclusion — neither electrified nor connected?**

The analysis cross-references two independent proxy layers — satellite-derived nighttime luminosity (a proxy for electrification and economic activity) and mobile network coverage kernel density — to map structural gaps in digital access across urban and rural territories of the Cusco region.

---

## Project Structure

```
raster-digital-divide/
├── data/
│   ├── VNL_cusco_2025.tif            # NASA VIIRS Nighttime Lights (EPSG:4326)
│   └── kernel_cobmovil2019_50m.tif   # Mobile coverage kernel density (EPSG:32719)
├── notebooks/
│   └── digital_divide_cusco.ipynb    # Main analysis notebook (Steps 0–10)
├── output/                           # Generated rasters and figures
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| rasterio | 1.3.10 | GeoTIFF I/O, reprojection, export |
| numpy | 1.26.4 | Array operations and normalization |
| matplotlib | 3.9.2 | Maps and dashboard figures |
| scipy | 1.13.1 | Gaussian filter, Pearson r, Welch t-test |
| seaborn | 0.13.2 | KDE distribution plots |
| pandas | 2.2.2 | Classification statistics table |
| jupyter | 1.1.1 | Notebook runtime |

---

## Installation

### Option A — conda (recommended on Windows)

Conda resolves the GDAL/rasterio native bindings automatically:

```bash
conda create -n brecha python=3.10
conda activate brecha
conda install -c conda-forge rasterio=1.3.10 numpy=1.26.4 matplotlib=3.9.2 \
    scipy=1.13.1 seaborn=0.13.2 pandas=2.2.2 jupyter=1.1.1
```

### Option B — pip + venv

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

> **Windows note:** rasterio wheels on PyPI bundle GDAL. If the pip wheel fails, use conda-forge instead.

---

## Running the Notebook

```bash
jupyter notebook notebooks/digital_divide_cusco.ipynb
```

Then run all cells top-to-bottom (**Kernel → Restart & Run All**). The notebook is fully self-contained — Step 0 installs any missing packages at runtime.

Expected runtime: **2–5 minutes** depending on raster resolution and machine.

All outputs are written to `output/` automatically.

---

## Output Files

| File | Type | Description |
|------|------|-------------|
| `vnl_norm.tif` | Float32 GeoTIFF | VNL normalised to [0, 1] via 2nd–98th percentile stretch |
| `conn_norm.tif` | Float32 GeoTIFF | Connectivity normalised to [0, 1], reprojected to VNL grid |
| `ibd_brecha_digital.tif` | Float32 GeoTIFF | Index of Digital Divide: `VNL_norm − Conn_norm` ∈ [−1, 1] |
| `clasificacion_brecha.tif` | UInt8 GeoTIFF | 2×2 classification: 1=Urban Connected, 2=Urban Divide, 3=Rural Connected, 4=Critical Divide |
| `dashboard_brecha_digital.png` | PNG 150 dpi | Six-panel composite map of all main indicators |
| `fig_vnl_raw_vs_norm.png` | PNG 150 dpi | Raw vs normalised VNL comparison |
| `fig_ibd_edt.png` | PNG 150 dpi | IBD and EDT index maps |
| `fig_priority.png` | PNG 150 dpi | Three-level intervention priority map |
| `fig_risk.png` | PNG 150 dpi | Raw and Gaussian-smoothed risk surface |
| `fig_clasificacion.png` | PNG 150 dpi | 2×2 urban/rural × connected/divide classification |
| `fig_kde.png` | PNG 150 dpi | KDE distributions of VNL and connectivity per class |

---

## Analysis Steps

| Step | Description |
|------|-------------|
| 0 | Environment setup — install and import libraries, print versions |
| 1 | Load both rasters; print CRS, shape, NoData, resolution, pixel count, value range |
| 2 | Reproject connectivity layer (EPSG:32719 → EPSG:4326) via bilinear resampling onto VNL grid |
| 3 | Percentile normalization [2nd–98th] to [0, 1] for both layers |
| 4 | Side-by-side raw vs normalised VNL maps (inferno colormap) |
| 5 | Compute IBD (digital divide index) and EDT (digital exclusion index) |
| 6 | Three-level priority classification: P3 Critical / P2 High / P1 Medium |
| 7 | Risk surface `EDT × (1 − VNL)`, normalised and Gaussian-smoothed (σ=5) |
| 8 | 2×2 classification into Urban Connected / Urban Divide / Rural Connected / Critical Divide |
| 9 | Descriptive stats, Pearson correlation, KDE plots, Welch t-test with Cohen's d |
| 10 | Export all GeoTIFFs and the six-panel dashboard PNG |

---

## Key Findings

The Cusco metropolitan valley concentrates the highest nighttime luminosity and the best mobile coverage, placing it firmly in the **Urban Connected** class; however, IBD values in peri-urban fringes reveal a coverage deficit where economic activity is not matched by connectivity infrastructure. The vast majority of the region's territory — particularly the high-altitude altiplano south of the city and the remote valleys to the north — falls into the **Critical Divide** class, with both VNL and connectivity near zero, indicating structural double exclusion from the digital economy. The Welch t-test and Cohen's d confirm a statistically large separation between the Urban Connected and Critical Divide classes on both dimensions, validating the spatial polarization identified visually in the dashboard.

---

## Data Sources

| Layer | Source | Year |
|-------|--------|------|
| VIIRS Nighttime Lights | [NASA Black Marble VNL V2.1](https://blackmarble.gsfc.nasa.gov/) | 2025 |
| Mobile coverage kernel | MTC Peru / OSIPTEL — processed at 50 m resolution | 2019 |

---

## License

This project is for academic and policy research purposes.
