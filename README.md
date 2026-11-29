# Heat in Accra, Kumasi and Tamale, 1990 to 2023

Anyone who has lived in Kumasi for a while will tell you the city feels hotter than it used to, and that the shade trees around houses are disappearing. I wanted to see what the temperature record says for Ghana's three biggest cities, and how the number of very hot days has changed.

The notebook looks at yearly mean, maximum and minimum temperature, heatwave days, rainfall, humidity and urban population for each city. It fits a linear trend, works out the anomaly against 1990, and extends the trend to 2040.

## Results

| City | Change 1990 to 2023 | Trend | Heatwave days in 2023 |
|---|---|---|---|
| Accra | +3.4 °C | 1.00 °C per decade | 53 |
| Kumasi | +3.4 °C | 0.97 °C per decade | 47 |
| Tamale | +3.4 °C | 0.97 °C per decade | 74 |

Tamale has by far the most heatwave days, which fits with its position in the northern savanna.

## Before you trust these numbers

These warming rates are much higher than the ones reported in the published literature for Ghana, which are well under half a degree per decade. The dataset in `data/ghana_urban_heatwave.csv` was put together from the sources listed below and is smoother than real station data would be, which is also why the R² values are so high. I'm treating this version as a working draft of the pipeline. The next step is to replace the table with ERA5 data pulled directly for each city and rerun everything. Until then, please don't quote the trend values.

## Figures

- `fig1_mean_temp_trend.png`: mean temperature with trend lines
- `fig2_heatwave_days.png`: heatwave days per year
- `fig3_anomaly_heatmap.png`: anomaly against 1990
- `fig4_pop_vs_anomaly.png`: urban population against anomaly
- `fig5_temp_projection_2040.png`: trend extended to 2040
- `fig6_rainfall_vs_temp.png`: rainfall and temperature together

There is also an interactive Folium map ([open it on nbviewer](https://nbviewer.org/github/ChaseKelvin/ghana-urban-heatwave-trends/blob/main/outputs/ghana_heatwave_map.html)) and a static map I made in QGIS:

![QGIS map](outputs/figures/qgis_heatwave_map.png)

## Files

```
data/ghana_urban_heatwave.csv        yearly values, 3 cities, 1990-2023
notebooks/analysis.ipynb             trends, anomalies, projection, figures 1-6
notebooks/fig7_interactive_map.ipynb Folium map
outputs/                             figures and the map html
```

## Sources

- ERA5 reanalysis (Copernicus Climate Change Service)
- NASA POWER
- Ghana Meteorological Agency annual reports
- World Bank urban population data
- Yamba et al. (2019), Climate 7(12), 141
- Asante and Amuakwa-Mensah (2015), Environment and Natural Resources Research 5(1)

## Running it

```
git clone https://github.com/ChaseKelvin/ghana-urban-heatwave-trends.git
cd ghana-urban-heatwave-trends
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```

## About me

Kelvin Asiedu Yirenkyi, MSc student in Water Resources Engineering and Management at KNUST, Kumasi.
kerenkyi11@gmail.com

Other projects: [galamsey river contamination](https://github.com/ChaseKelvin/galamsey-water-contamination-ghana), [Lake Bosomtwe](https://github.com/ChaseKelvin/Lake-Bosomtwe-Water-Quality), [fisheries and aquaculture](https://github.com/ChaseKelvin/ghana-fisheries-aquaculture)

MIT License
