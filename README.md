# UHI-Impacts-on-Low-Income-and-Marginalized-Communities
This project examines seasonal variations in the urban heat island effect (and associated meteorological/land conditions) to explore if winter UHI leads to noticeable temperature increases for urban areas.
## Datasets
The meteorological data comes from the Baltimore Social Environmental Collaborative, the meteorological data I utilized includes:\
Dew Point Temperature (°C), Heat Index (°C), Humidity (%), Solar Radiation (W*m-2), Air Temperature (°C), and Wind Speed (m/s).\
Raw Hourly and Daily Data provides the meteorological data for the years 2023-2025.\
Station Hourly and Daily Data is the raw data reorganized, so that there is a CSV per station (instead of per metric) and the metrics are the columns of each CSV.\
The 100m buffer data provides the land characteristics for the stations:\
Impervious surface area (%)- Chesapeake Bay Program Land Use/Land Cover Dataset\
Vegetation (%)- Chesapeake Bay Program Land Use/Land Cover Dataset\
Tree Canopy Cover (%)- Chesapeake Bay Program Land Use/Land Cover Dataset\
Normalized Differential Vegetation Index (-1 to 1)- Landsat 9 data (satellite data)\
Normalized Differential Built-up Index (-1 to 1)- Landsat 9 data (satellite data)\
Elevation (m)- Maryland LiDAR Survey
## Maps
The maps provided are the overall stations map and the classified stations map.\
The stations were classified by land characteristics. There are three categories: extreme urban, urban, and rural. Urbanism is defined by impervious surface area and normalized differential built-up index.\ 
Ruralism is defined by tree canopy cover, vegetation, and normalized differential vegetation index.
## Graphs
Seasonal Classified Stations- This folder holds the seasonal choropleths for each of the metrics. These represent spatially how the UHI effect varies across station classifications and seasons. The seasons of focus are summer and winter.\
Seasonal Box Plots- This folder holds the seasonal box plots for each of the metrics. These show the variance more explicitly for each metric across the classified stations.\
Land Characteristics Box Plot- This file shows the variation in the listed land characteristics between the classified stations.\
Spearman Correlation Heat Map- This file shows the Spearman Correlation between land and meteorological features of stations and the Degree-Day total.\
Classification Based Time Series Plots- This folder holds the diurnal temperature range and minimum temperature time series data for the year 2025.\
Degree Day Bar Chart- This file shows the mean and median cooling degree-day and heating degree-day values across the classified stations.
## Python Scripts
Station Reorganization- Stations are reorganized to produce the Station Hourly Data.\
Seasonal Variations of Metrics- Using the reorganized Station Hourly Data, this script produces the box plots and choropleths.\
Degree Day and DTR- Stations are reorganized to produce the Station Daily Data, and then used to produce the Spearman correlation heat map, the Degree Day Bar Chart, and the Time Series Plots.
