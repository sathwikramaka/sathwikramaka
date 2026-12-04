<div align="center">

## Sathwik Ramaka

**Machine learning on satellite imagery for soil, crop and land-use problems**

M.Sc. Agriculture Analytics · DAU Gandhinagar × **IIRS-ISRO Dehradun** × Anand Agricultural University

[![Open to research internships](https://img.shields.io/badge/Open_to-6--month_research_internship,_Jan–Jun_2027-2ea44f?style=flat-square)](mailto:sathvikramaka@gmail.com)
[![Email](https://img.shields.io/badge/Email-sathvikramaka@gmail.com-555?style=flat-square&logo=gmail&logoColor=white)](mailto:sathvikramaka@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sathwik_Ramaka-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sathwikramaka/)

</div>

---

### Projects

<table>
<tr>
<td width="50%"><a href="https://github.com/sathwikramaka/carbon-stock-estimation-ludhiana"><img src="assets/ludhiana.png" alt="Carbon Stock Estimation, Ludhiana"></a></td>
<td width="50%"><a href="https://github.com/sathwikramaka/solar-radiation-model-explorer"><img src="assets/solar.png" alt="Solar Radiation Model Explorer, Gujarat"></a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/sathwikramaka/agrivoltaic-site-optimizer-jodhpur"><img src="assets/agrivoltaic.png" alt="Agrivoltaic Site Optimizer, Jodhpur"></a></td>
<td width="50%"><a href="https://github.com/sathwikramaka/soil-carbon-mapping-uttarakhand"><img src="assets/soil.png" alt="Soil Organic Carbon Mapping, Uttarakhand"></a></td>
</tr>
</table>

**[Carbon Stock Estimation](https://github.com/sathwikramaka/carbon-stock-estimation-ludhiana)** — Ludhiana, Punjab · [live dashboard](https://carbon-stock-estimation-ludhiana.streamlit.app/)
Soil organic carbon stock and annual crop carbon fixation for every 250 m cell in the district (71,197 cells): **10.54 MtC** in the top 30 cm, with crop fixation of 3.34–3.89 MtC/yr reported separately as a flux, never added to the stock.
The part worth reading is the validation. Random splits were replaced with spatial block cross-validation (R² 0.45 for SOC, 0.55 for NPP), and quantile random forests give 90% prediction intervals whose coverage was checked (93% / 89%). Every predictor was tested for reconstructability from coordinates alone; four climate covariates came back above R² 0.98 from latitude and longitude, so they were treated as position proxies, not physical drivers.
Team project (SpatioFarm, four members). My role: the ML pipeline, the Flask REST API and the dashboard front end.
`Python` `scikit-learn` `Google Earth Engine` `PostGIS` `MongoDB` `Flask` `Streamlit`

**[Solar Radiation Model Explorer](https://github.com/sathwikramaka/solar-radiation-model-explorer)** — Gujarat
Comparative evaluation of 16 published temperature-based models for daily global solar radiation at Ahmedabad, Amreli and Okha (IMD data, 1985–2025), ranked by a global performance indicator across annual and four seasonal periods. The reference is a sunshine-based Ångström–Prescott estimate, not a pyranometer, and the study says so. Ships with a Streamlit dashboard that also runs the models on a user's own station file.
Group project (six members).
`Python` `pandas` `NumPy` `Streamlit` `pytest`

**[Agrivoltaic Site Suitability Optimiser](https://github.com/sathwikramaka/agrivoltaic-site-optimizer-jodhpur)** — Jodhpur, Rajasthan
Ranked land for combined solar and agricultural use across 47.6 million pixels with multi-criteria decision analysis over six weighted criteria plus K-means clustering. The raster stage ran on PyTorch tensors on CUDA, which made full-district runs fast enough to iterate on.
Team project (SpatioFarm, four members). My role: ML and spatial analysis.
`Python` `rasterio` `GeoPandas` `scikit-learn` `PyTorch/CUDA`

**[FasalAlert](https://github.com/SpatioFarm/fasalalert)** — pan-India crop stress advisory
Crop stress scoring from live weather anomalies against IMD climate normals and the ICAR crop calendar, shown as an interactive district choropleth.
Team project (SpatioFarm, four members). My role: the Streamlit dashboard (`app.py`).
`Python` `Streamlit` `GeoPandas` `Folium` `OpenWeatherMap API`

**[Soil Organic Carbon Mapping](https://github.com/sathwikramaka/soil-carbon-mapping-uttarakhand)** — Dhanolti, Uttarakhand
Topsoil SOC over mountainous terrain from 80 field samples: Random Forest and a Random Forest + SVR blend on 27 Google Earth Engine covariates (SCORPAN-E framework), with a 30 m prediction raster and an uncertainty raster.
The headline single-split R² of 0.44 did not survive checking. Over 50 repeated splits with feature selection redone inside each training set, mean R² is 0.06 for the Random Forest and 0.13 for the blend, and spatially blocked CV is negative, so the map holds inside the sampled watershed and should not be extrapolated beyond it. Written in R, co-authored with K. Yaswanthi.
`R` `randomForest` `e1071` `caret` `terra` `sf` `Google Earth Engine`

---

### Stack

Where I actually am, not where I'd like to be:

| | |
|---|---|
| **Work independently** | Python, Google Earth Engine, pandas, NumPy, scikit-learn, GeoPandas, Rasterio, QGIS, PostGIS, Flask, Streamlit, Git |
| **Working knowledge** | R, SQL, Sentinel-1/2, Landsat, MODIS, spectral indices, spatial cross-validation, leakage and proxy diagnostics |
| **Learning now** | PyTorch for network training (so far used as a GPU array backend, not for deep learning), semantic segmentation on multispectral imagery, xarray/rioxarray |

### Certifications

- NASA ARSET — Fundamentals of Remote Sensing (Jan 2026)
- NASA ARSET — Hyperspectral Data for Land and Coastal Systems (Jan 2026)
