# ParaView Atmospheric Scientific Visualization

Python scripting for scientific visualization using ParaView, applied to 
atmospheric and geophysical netCDF data.

## 📌 About

This repository provides Python routines for visualizing scientific data 
in ParaView, with a focus on atmospheric and ocean model output. It supports:

- **Linear and logarithmic coordinate axes**
- **Spherical and Cartesian geometry**
- **Time-evolving netCDF datasets**
- **Custom grid lines, labels, and axes**
- **Polar projections** (North/South pole)

## 🛠️ Tools & Technologies

- [ParaView](https://www.paraview.org/) — open-source scientific visualization
- Python (`paraview.simple`)
- netCDF (CF Conventions)

## 📂 Folder Structure
```
/basic/         → Load, transform, and project netCDF data
/grids/         → Add axes, grid lines, labels, and shells
/examples/      → Sample scripts with atmospheric & ocean datasets
/data/          → Example netCDF files (wind, ocean, reanalysis)
```

## ⚙️ Installation
```bash
pip install pv_atmos
```

Or manually inside ParaView's Python Shell:
```
Tools → Python Shell → Run Script → basic.py / grids.py
```

## 🚀 Quick Start
```python
from pv_atmos.basic import *
from pv_atmos.grids import *

# Load netCDF data
LoadData('your_file.nc')

# Transform to spherical geometry
Cart2Spherical()

# Add grid and labels
AddGrid()
```

## 📊 Example Datasets Included

| File | Description |
|---|---|
| `uv_daily.nc` | 3D zonal & meridional wind (3 time steps) |
| `ocean_depth.nc` | Ocean topography from GFDL CM2.1 |
| `ECMWF_19790223.nc` | Geopotential height from ERA-Interim |
| `ocean_o2.nc` | Ocean oxygen from GFDL ESM2M |

## 📜 License

MIT License — open for educational and research use.
