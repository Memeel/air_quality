# Module 1 — Understand the Air Quality Problem

### Question 1
What information is already available in the problem statement? What is missing (e.g., how many monitoring stations, over what time period, how PM2.5 was measured on the ground)?

#### Answer
**Primary objective:** Since PM2.5 sensors are expensive and unevenly distributed, researchers are trying to develop a model that could predict PM2.5 concentration based on satellite measurements. 

The problem statement already tells us that the dataset was taken from two cities: Kampala and Nairobi. We also have access to the target variable `pm2_5` in the dataset. However, we don't know the exact time range covered by the dataset yet. We also don't know the number of distinct ground measurement stations and the distribution between the cities (are there more stations in one city than the other?). Another piece of missing information is the sampling frequency.


### Question 2
Who would use a model that predicts PM2.5 from satellite data, and for what decision? What would make such a model trustworthy to them?

#### Answer
The model will first be used by researchers to estimate ground-level PM2.5 pollution in cities where no physical sensor exist, and later, by health professionals as air pollution is one of the leading environmental health risks and PM2.5 is particularly dangerous. This model will be used to replace physical sensors, which are expensive and unevenly distributed. According to the researchers, the model is trustworthy if it can be trained in one city and still accurately predict pollution in another city.


### Question 3
`pm2_5` is the target variable. Which other variables do you expect to be genuinely informative predictors, and which ones look more like identifiers than physical measurements?

#### Answer
**Informative predictors (physical measurements):** `sulphurdioxide_so2_column_number_density`, `carbonmonoxide_co_column_number_density`, `nitrogendioxide_no2_column_number_density`, `formaldehyde_tropospheric_hcho_column_number_density`, `uvaerosolindex_absorbing_aerosol_index`, `ozone_o3_column_number_density`, 
`uvaerosollayerheight_aerosol_height`, and `cloud_cloud_fraction`
**Identifiers (indicating where and when the measurements were taken):** `city`, `date`, `hour`, `site_latitude`, and `site_longitude`

### Question 4
Suppose you train a model only on Kampala data. What could go wrong when you apply it to Nairobi? List at least two concrete risks.

#### Answer
There are two concrete risks if a model is trained only on Kampala data and then applied to Nairobi: 
- The two cities could have different sources of pollution so the model could look for Kampala-specific patterns in Nairobi, completely ignoring the actual sources of pollution. This will lead to inaccurate predictions.
- The two cities also have different altitudes, humidity levels, and typical cloud cover. Because the satellite is looking down from space, a different climate or altitude in Nairobi changes how the satellite "sees" through the atmosphere, affecting its readings.

### Question 5
Describe the expected type, measurement scale, and analytical role of every variable.

|Variable | Expected type or scale | Possible analytical role |
|:--------|:-----------------------|:------------------------|
|city|string|Grouping variable|
|date|datetime|Temporal identifier|
|hour|int|Temporal feature|
|site_latitude|float|Spatial identifier|
|site_longitude|float|Spatial identifier|
|pm2_5|float|Target variable|
|sulphurdioxide_so2_column_number_density|float|Feature for the model|
|carbonmonoxide_co_column_number_density|float|Feature for the model|
|nitrogendioxide_no2_column_number_density|float|Feature for the model|
|formaldehyde_tropospheric_hcho_column_number_density|float|Feature for the model|
|uvaerosolindex_absorbing_aerosol_index|float|Feature for the model|
|ozone_o3_column_number_density|float|Feature for the model|
|uvaerosollayerheight_aerosol_height|float|Feature for the model|
|cloud_cloud_fraction|float|Feature for the model|