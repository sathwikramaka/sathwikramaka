<div align="center">

<img src="assets/motion/cover.svg" width="100%" alt="Sathwik Ramaka — Data Science, Analytics, Machine Learning, Geo-AI. Cover image: soil organic carbon map of Ludhiana District, Punjab, at 250 m, from my carbon stock project.">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sathwikramaka-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sathwikramaka/)
[![Email](https://img.shields.io/badge/Email-sathvikramaka@gmail.com-0B2545?style=flat-square&logo=gmail&logoColor=white)](mailto:sathvikramaka@gmail.com)
[![Open to](https://img.shields.io/badge/Open_to-internships_from_Jan_2027-5EC962?style=flat-square)](mailto:sathvikramaka@gmail.com)

</div>

I build data products for agriculture and climate: district-scale maps from satellite and soil data, price forecasts that have to beat a naive benchmark, and dashboards people can use. M.Sc. Agriculture Analytics across DAU Gandhinagar, IIRS-ISRO Dehradun and Anand Agricultural University.

**Try them live:**
[Carbon stock dashboard](https://carbon-stock-estimation-ludhiana.streamlit.app/) ·
[Agrivoltaic site optimizer](https://sathwikramaka.github.io/agrivoltaic-site-optimizer-jodhpur/) ·
[FasalAlert crop-stress app](https://fasalalert-iirs.streamlit.app) ·
[Cotton market Power BI report](https://github.com/sathwikramaka/cotton-price-forecasting-amreli/tree/main/powerbi)

---

### Projects

<table>
<tr>
<td width="50%"><a href="https://github.com/sathwikramaka/carbon-stock-estimation-ludhiana"><img src="assets/ludhiana.png" alt="Carbon Stock Estimation, Ludhiana"></a></td>
<td width="50%"><a href="https://github.com/sathwikramaka/solar-radiation-model-explorer"><img src="assets/solar.png" alt="Solar Radiation Model Explorer, Gujarat"></a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/sathwikramaka/cotton-price-forecasting-amreli"><img src="assets/cotton.png" alt="Cotton Price Forecasting, Gujarat"></a></td>
<td width="50%"><a href="https://github.com/sathwikramaka/agrivoltaic-site-optimizer-jodhpur"><img src="assets/agrivoltaic.png" alt="Agrivoltaic Site Optimizer, Jodhpur"></a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/sathwikramaka/soil-carbon-mapping-uttarakhand"><img src="assets/soil.png" alt="Soil Organic Carbon Mapping, Uttarakhand"></a></td>
<td width="50%"><a href="https://github.com/sathwikramaka/fasalalert"><img src="assets/fasalalert.png" alt="FasalAlert, crop stress advisory"></a></td>
</tr>
</table>

<details>
<summary><b>Carbon Stock Estimation</b> — Ludhiana, Punjab</summary>

#### [Carbon Stock Estimation](https://github.com/sathwikramaka/carbon-stock-estimation-ludhiana) · Ludhiana, Punjab · [live dashboard](https://carbon-stock-estimation-ludhiana.streamlit.app/)

Soil organic carbon stock and annual crop carbon fixation for all 71,197 cells (250 m) of the district: **10.54 MtC** in the top 30 cm, with crop fixation of 3.34–3.89 MtC/yr kept separate as a flux.

- **Validation:** spatial block CV (R² 0.45 SOC, 0.55 NPP); quantile random forests give 90% prediction intervals with checked coverage (89% SOC, 93% NPP); four interpolated climate layers proved reconstructible from lat/lon alone (R² ≥ 0.98) and were left out of the models.
- **My role:** ML pipeline, Flask REST API and dashboard front end · team of four.

`Python` `scikit-learn` `Google Earth Engine` `PostGIS` `MongoDB` `Flask` `Streamlit`

</details>

<details>
<summary><b>Solar Radiation Model Explorer</b> — Gujarat</summary>

#### [Solar Radiation Model Explorer](https://github.com/sathwikramaka/solar-radiation-model-explorer) · Gujarat

16 published temperature-based models for daily global solar radiation, ranked by a Global Performance Indicator at Ahmedabad, Amreli and Okha (IMD, 1985–2025), annually and for four seasons. Includes a Streamlit dashboard that runs the models on a user's own station file.

- **Caveat stated in the study:** the reference is a sunshine-based Ångström–Prescott estimate, not a pyranometer.
- Group project · six members.

`Python` `pandas` `NumPy` `Streamlit` `pytest`

</details>

<details>
<summary><b>Cotton Price Forecasting</b> — Amreli & Rajkot, Gujarat</summary>

#### [Cotton Price Forecasting](https://github.com/sathwikramaka/cotton-price-forecasting-amreli) · Amreli & Rajkot, Gujarat

Can statistical, machine-learning or deep-learning models beat "today = yesterday" for daily cotton prices? 15 years of AGMARKNET prices, 12 forecasting models (VECM, SARIMA(X), XGBoost, MLP, GRU and others) plus GARCH-X for volatility, two test periods.

- **Result:** in the volatile period every model beats the naive forecast by 8–12%; in the calm period only XGBoost does significantly. Models are scored only on days with a real market quote, since filled days flatter every model.
- Group project · three members.

- **Power BI:** a three-page interactive report on the same data (market overview, forecast accuracy, season heat map) — [`powerbi/`](https://github.com/sathwikramaka/cotton-price-forecasting-amreli/tree/main/powerbi).

`Python` `statsmodels` `scikit-learn` `XGBoost` `TensorFlow` `Power BI`

</details>

<details>
<summary><b>Agrivoltaic Site Optimizer</b> — Jodhpur, Rajasthan</summary>

#### [Agrivoltaic Site Optimizer](https://github.com/sathwikramaka/agrivoltaic-site-optimizer-jodhpur) · Jodhpur, Rajasthan · [live dashboard](https://sathwikramaka.github.io/agrivoltaic-site-optimizer-jodhpur/)

Where solar panels and crops can share land: six-criteria suitability scoring of 17.0 million cropland cells at 30 m, ranked into five tiers and grouped into five K-means land zones. The Prime zone covers **2,891 km²**, mostly in the north-west around Phalodi; compared with all cropland it gets more sun, sits closer to the grid (2.1 vs 3.9 km) and more often faces south.

- **My role:** ML and spatial analysis · team of three.

`Python` `Earth Engine` `rasterio` `GeoPandas` `scikit-learn` `QGIS` `Leaflet`

</details>

<details>
<summary><b>Soil Organic Carbon Mapping</b> — Dhanolti, Uttarakhand</summary>

#### [Soil Organic Carbon Mapping](https://github.com/sathwikramaka/soil-carbon-mapping-uttarakhand) · Dhanolti, Uttarakhand

Topsoil SOC at 30 m from 80 field samples: Random Forest and a Random Forest + SVR blend on 27 Earth Engine covariates (SCORPAN-E), with prediction and uncertainty rasters.

- **Validation:** the single-split R² of 0.44 did not hold up. Over 50 repeated splits with selection redone in each training set, mean R² is 0.06 (RF) and 0.13 (blend); spatially blocked CV is negative, so the map is valid inside the sampled watershed only.
- Written in R · co-authored with K. Yaswanthi.

`R` `randomForest` `e1071` `caret` `terra` `sf` `Google Earth Engine`

</details>

<details>
<summary><b>FasalAlert</b> — pan-India crop stress advisory</summary>

#### [FasalAlert](https://github.com/sathwikramaka/fasalalert) · pan-India crop stress advisory · [live dashboard](https://fasalalert-iirs.streamlit.app) · [static map](https://sathwikramaka.github.io/fasalalert/)

The last 30 days of weather in all 594 districts, and in the areas under Pakistani and Chinese occupation, against the 2001–2025 normal for the same days from NASA POWER, scored for each crop at its growth stage from the ICAR crop calendar and mapped on India's official boundary. Heat and humidity count the days over each crop's limits beyond a normal year. In the 2 Nov – 1 Dec 2026 snapshot, **12** crop scores were High, all from a wet harvest: Andhra Pradesh and Telangana had about 139 mm of rain against 50 mm at the cotton and sugarcane harvest, and Dindigul and Karur in Tamil Nadu 228 mm against 133 mm at the sugarcane harvest. A warm November gave wheat in seven districts of Punjab and Haryana 16–23 days above its 28 °C limit, against 7–12 normally.

- **My role:** the Streamlit app, with the map of every district, fresh weather for any district and crop, and the method, plus a static copy of the map on GitHub Pages that opens at once · team of four.

`Python` `Streamlit` `GeoPandas` `Folium` `NASA POWER` `Leaflet`

</details>

---

### Stack
<a id="stack"></a>

<a href="#stack"><img src="https://skillicons.dev/icons?i=py,r,postgres,mongodb,flask,sklearn,tensorflow,pytorch,git&perline=9" alt="Python, R, PostgreSQL, MongoDB, Flask, scikit-learn, TensorFlow, PyTorch, Git"></a>


Where I actually am, not where I'd like to be:

| | |
|---|---|
| **Work independently** | Python, Google Earth Engine, pandas, NumPy, scikit-learn, GeoPandas, Rasterio, QGIS, PostGIS, Flask, Streamlit, Git |
| **Working knowledge** | R, SQL, Sentinel-1/2, Landsat, MODIS, spectral indices, spatial cross-validation, leakage and proxy diagnostics |
| **Learning now** | PyTorch for network training (so far used as a GPU array backend, not for deep learning), semantic segmentation on multispectral imagery, xarray/rioxarray |

### Certifications

- NASA ARSET — Fundamentals of Remote Sensing (Jan 2026)
- NASA ARSET — Hyperspectral Data for Land and Coastal Systems (Jan 2026)

---

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sathwikramaka/sathwikramaka/output/snake-dark.svg">
  <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/sathwikramaka/sathwikramaka/output/snake.svg">
</picture>
</div>
