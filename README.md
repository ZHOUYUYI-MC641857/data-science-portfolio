# ZHOU YUYI's Data Science Portfolio

## About Me

I am a CISC7204 Data Science and Data Visualization student interested in urban data analysis, spatiotemporal data mining, and interactive visualisation.

## Technical Skills

- **Programming:** Python, SQL, R
- **Data processing:** Pandas, NumPy, GeoPandas
- **Modelling:** scikit-learn, Statsmodels, XGBoost
- **Visualisation:** Matplotlib, Seaborn, Plotly, Folium, Tableau

## Featured Project

### Imbalance in the Tide: Shared Bicycle Morning-Peak Supply-Demand Tides in Xiamen

**Research question:** During the 06:00–10:00 morning peak in Xiamen, which regions and time periods show the most severe shared-bicycle tidal imbalance, and how are weather conditions associated with that imbalance?

### Visualisations

![Spatiotemporal heatmap of tidal imbalance](images/fig1a_heatmap_cluster_slot.png)

The heatmap shows the strongest accumulation and deficit patterns around 07:00–08:30. Accumulation clusters reach about +0.06 capacity-normalised index, while the deficit cluster reaches about −0.05.

![Weather marginal effects](images/fig2_forest_weather.png)

The coefficient plot reports two-way fixed-effects estimates with HC1 robust confidence intervals for temperature, humidity, wind speed, pressure, and interaction terms. Precipitation could not be estimated because the released precipitation column is constant.

### Limitation

The data cover five weekdays from 21–25 December 2020, one city, and only the 06:00–10:00 period. The results may not generalise to weekends, other seasons, other times, or other cities.

### Project Links

- **Live portfolio:** https://zhouyuyi-mc641857.github.io/data-science-portfolio/
- **Project repository:** https://github.com/ZHOUYUYI-MC641857/data-science-project

### Status

Completed analysis pipeline and portfolio-ready project. The repository includes the Notebook, requirements file, reproduction instructions, saved outputs, dashboard, and peer-feedback record.
