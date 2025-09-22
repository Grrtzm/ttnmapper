# ttnmapper
Visualize TTN Mapper links with Line-of-Sight vs ducting using SRTM (srtm.py+rasterio) and Folium—includes per-gateway LoS radius.

# Setup & Usage

This notebook builds LoS/ducting visuals for TTN Mapper data and renders an interactive Folium map. It uses a **pure-Python DEM** pipeline (SRTM3 ≈ 90 m) via `srtm.py + rasterio` — no `make` needed. Works on **Windows** and **Linux** (Anaconda/conda-forge recommended).

---

## 1) Quick start (Anaconda / conda-forge)

```bash
# Create & activate an environment (Python 3.10+ or 3.11)
conda create -n ttnmapper python=3.11 -y
conda activate ttnmapper

# Install dependencies from conda-forge (pulls GDAL/PROJ properly)
conda install -c conda-forge rasterio "srtm.py" folium ipywidgets pillow pandas numpy -y
```

> Windows tip: run these in **Anaconda Prompt** (not PowerShell).  
> JupyterLab 3+ ships widget support; if you use classic Notebook, enable widgets once:
> 
> ```bash
> jupyter nbextension enable --py widgetsnbextension
> ```

Start Jupyter:

```bash
jupyter lab
# or: jupyter notebook
```

* * *

2) Python/pip alternative (Linux/Colab/venv)
--------------------------------------------

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install rasterio srtm.py folium ipywidgets pillow pandas numpy
```

* * *

3) Google Colab
---------------

Run this one-time install cell first:

```python
%pip install -q rasterio srtm.py folium ipywidgets pillow pandas numpy
from google.colab import output
output.enable_custom_widget_manager()
```

[Open this notebook directly in Colab](https://colab.research.google.com/github/Grrtztm/ttnmapper/blob/main/ttnmapper.ipynb)

* * *

4) What gets installed (why)
----------------------------

* **rasterio** – fast mosaic/clip/resample of SRTM tiles (brings GDAL/PROJ on conda).
    
* **srtm.py** – downloads SRTM3 tiles (1°×1°) to a local cache; pure Python.
    
* **folium** – interactive map rendering (+ layer checkboxes).
    
* **ipywidgets** – slider for Node AGL and other UI elements.
    
* **pillow** – quick DEM PNG normalization for the overlay.
    
* **pandas / numpy** – data handling and math.
    

* * *

5) Usage
--------

1. Place your **CSV** (TTN Mapper export) in the project folder or configure an API URL if supported.
    
2. Open the notebook and run **Restart & Run All** once.
    
3. Use the **Node AGL (m)** slider to recompute the LoS radius; the map re-renders and overwrites the HTML output.
    
4. Toggle layers (LoS lines, Non-LoS, Device points, Gateways, **LoS radius**) via the map legend checkboxes.
    

Output:

* An interactive map saved to `OUT_HTML` (path defined in settings).
    
* A cached DEM in `.srtm_cache/` (reused across runs).
    

* * *

6) Troubleshooting
------------------

* **Missing tiles / oceans:** warnings like `tile N52E002.hgt not found` are normal over sea; mosaic still works.
    
* **Large area / slow:** reduce `buffer_km` or increase `step_arcsec` to `6` or `9` for faster/lighter DEMs.
    
* **Windows GDAL issues:** prefer the conda-forge install (it bundles compatible GDAL/PROJ).
    
* **Widgets not interactive:** in classic Notebook, ensure `widgetsnbextension` is enabled (see above); in Colab, call `output.enable_custom_widget_manager()`.
    

* * *

7) Optional (Advanced)
----------------------

If you really need **SRTM1 (~30 m)** with the `elevation` package, be aware it shells out to `make` on Windows. Use:

```bash
conda install -c conda-forge make gdal
pip install elevation
```

…and keep your bbox small to avoid “Too many tiles”. This notebook defaults to the **pure-Python SRTM3** route.  