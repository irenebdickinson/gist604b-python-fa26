# Python for GIS: Tabular, Vector, and Raster Data Analysis

**Student:** Irene Dickinson
**Course:** GIST 604B – Open Source GIS
**Module:** [Module 3 – Python GIS & Containerization]
**University of Arizona**

## Project Description
This project uses Python's open source geospatial stack to work with the three core types of GIS data: tabular, vector, and raster. Using sample weather station, temperature, and neighborhood datasets, I explored the data in Jupyter notebooks and then wrote the final functions as reusable Python modules, checked by automated tests.

## Tools and Technologies
- **Python**: core programming language
- **pandas**: tabular data analysis
- **GeoPandas**: vector spatial data
- **Rasterio**: raster data
- **Jupyter Notebooks**: exploration and prototyping
- **pytest**: automated testing
- **uv**: dependency and environment management
- **Dev Containers / GitHub Codespaces**: a reproducible development environment

## What I Did
- Loaded, cleaned, and analyzed tabular weather station and temperature data with **pandas**
- Read and analyzed neighborhood vector data (GeoJSON) with **GeoPandas**
- Worked with raster data in **Rasterio**, entirely in Jupyter notebooks
- Moved the final pandas and GeoPandas code from notebooks into reusable modules in `src/`
- Wrote **pytest** tests to check the pandas and GeoPandas functions
- Wrote a script (`download_real_data.py`) to download real-world data

## How to View / Run

**Option 1: GitHub Codespaces (easiest)**
1. Click the green **Code** button → **Codespaces** → **Create codespace on main**.
2. The dev container sets up the environment automatically.

**Option 2: Run locally**
1. Clone the repository:
   ```bash
   git clone https://github.com/irenebdickinson/gist604b-python-fa26.git
   cd gist604b-python-fa26
   ```
2. Install dependencies with [uv](https://docs.astral.sh/uv/):
   ```bash
   uv sync
   ```
3. Run the tests:
   ```bash
   uv run pytest
   ```
4. Open the notebooks in the `notebooks/` folder in VS Code or Jupyter.

## Repository Structure
```
.
├── .devcontainer/          # Dev container config (Dockerfile, devcontainer.json)
├── data/                   # Sample datasets
│   ├── neighborhood_samples.geojson
│   ├── temperature_readings.csv
│   └── weather_stations.csv
├── notebooks/              # Exploration and learning
│   ├── pandas/
│   ├── geopandas/
│   └── rasterio/
├── src/                    # Final implementations
│   ├── pandas_basics.py
│   ├── geopandas_basics.py
│   └── download_real_data.py
├── tests/                  # Automated tests
│   ├── test_pandas_basics.py
│   └── test_geopandas_basics.py
├── pyproject.toml          # Project dependencies
└── uv.lock                 # Locked dependency versions
