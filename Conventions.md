# File and directory conventions

## Directory structure

Directory structure and file name conventions (see also for an example set up: https://drive.google.com/drive/folders/14az3n_PPiwqURd3mvZem7GulDpO7E-7i?usp=sharing)

```
/
├── data/ 
│   ├── [yyyymm].[site_id].[data_source].csv    (either)
│   ├── [epoch].[site_id].[data_source].csv     (or)
│   ├── [yyyymm].[station_id].[images].csv    (either)
│   ├── [epoch].[station_id].[images].csv     (or)
│   └── ...
├── images/
│   ├── [epoch].[station_id].[image_source].[image_product].jpg
│   └── ...
├── stations.csv
└── sites.csv
```

#### Directory `data/`

- Monthly archives for each site and met "data_source", allowing to provide timeseries data either in individual files (one file for each data timeseries, necessary for differing timesteps) or in joint files (for equal timesteps).
- Monthly index for each station's available images

##### Met data filename convention: 

Either `[yyyymm].[site_id].[data_source].csv` or `[epoch].[site_id].[data_source].csv` where:
- `month`: expressed either in year/month (yyyymm) or epoch time (the number of seconds since January 1, 1970 (GMT))
- `site_id`: the unique site identifier
- `data_source`: the data source reference stored in the sites definition file

##### Image index filename convention: 

Either `[yyyymm].[station_id].images.csv` or `[epoch].[station_id].images.csv` where:
- `month`: expressed either in year/month (yyyymm) or epoch time (the number of seconds since January 1, 1970 (GMT))
- `station_id`: the unique station identifier

#### Directory `images/`

Images for each station, image source and image product. Based on file naming conventions from https://github.com/Coastal-Imaging-Research-Network/Forum-Wiki/wiki/Directory-Naming-Conventions (omitting redundant "longHumanTimeDate" and directory structure)

##### Filename convention

`[epoch].[station_id].[image_source].[image_product].jpg` where:
- `epoch`: the image timestamp in epoch time (the number of seconds since January 1, 1970 (GMT))
- `station_id`: the unique station identifier
- `image_source`: cameras (`c[no]`, e.g.: `c1`, `c2`, ...) or rectified-merged (`rm`)
- `image_product`: the image product, one of 
  - `snapshot`: Snapshot
  - `timex`: Timex - average of 2Hz frames collected over ten-minute period
  - `var`: Var – standard deviation of same image sample
  - `bright`: Bright – brightest that each pixel gets over the same period
  - `dark`: Dark - darkest that each pixel gets over the same period
  - `rundark`: Rundark - darkest computing using a running average algorithm to suppress noise

---

## CSV file columns

#### Sites definition file

A list of all sites, containing all site-specific information

| Column | Type | Definition | Required? |
|--|--|--|--|
| id | string or number | Unique site id (internal) | * |
| name | string | Public site name (as displayed on website) | * |
| lat | number | Site location: latitude | * |
| lon | number | Site location: longitude | * |
| timezone | string | site timezone | * |
| start | date or number | earliest monthly archive with available data, either year-month (`yyyymm`) or epoch date | * |
| end | date or number | latest monthly archive where data is available, leave blank when ongoing ||
| msl | number | Mean Sea Level at site (m) (used as reference for waterlevel timeseries) ||
| mhw | number | Mean High Water level at site (m) ||
| mhhw | number | Mean High High Water level at site (m) ||
| mlw | number | Mean Low Water Level at site (m) ||
| mllw | number | Mean Low Low Water Level at site (m) ||
| orient | number | Beach orientation (deg, used as reference for wave direction timeseries) ||
| hs | string | Significant wave height data source, referencing data source where wave height data timeseries is stored, leave blank when not available for site ||
| tp | string | Peak wave period data source, referencing data source where wave period data timeseries is stored, leave blank when not available for site ||
| dp | string | Peak wave direction data source, referencing data source where wave direction data timeseries is stored, leave blank when not available for site ||
| ecg | string | Wave energy flux data source, referencing data source where wave energy flux data timeseries is stored, leave blank when not available for site ||
| sxx | string | Shoreward wave radiation stress data source, referencing data source where wave radiation stress data timeseries is stored, leave blank when not available for site ||
| sxy | string | Longshore wave radiation stress data source, referencing data source where wave radiation stress data timeseries is stored, leave blank when not available for site ||
| ws | string | Wind speed data source, referencing data source where wind speed data timeseries is stored, leave blank when not available for site ||
| wd | string | Wind direction data source, referencing data source where wind direction data timeseries is stored, leave blank when not available for site ||

#### Stations definition file

A list of all stations, containing all station-specific information

| Column | Type | Definition | Required? |
|--|--|--|--|
| id | string or number | Unique station id (internal) | * |
| name | string | Public station name (as displayed on website) | * |
| site_id | string or number | Reference to unique site id | * |
| lat | number | Station location: latitude (optional: if different from site lat) ||
| lon | number | Station location: longitude (optional: if different from site lat) ||
| start | date or number | Date of first available images, epoch date | * |
| end | date or number | Date of last available images | * |
| orient | number | Beach orientation (deg, optional: if different from site orientation) ||
| cameras | number | Number of cameras available at station | * |
| rm | boolean | Rectified-merged source available? ||
| snapshot | boolean | 'Snapshot' product available? ||
| timex | boolean | 'Timex' product available? ||
| bright | boolean | 'Bright' product available? ||
| dark | boolean | 'Dark' product available? ||
| rundark | boolean | 'Rundark' product available? ||

#### Data files

Data files can contain timeseries for one or more data sets with equal timesteps.

In addition to time column can contain one or more of the following data columns: 

| Column | Type | Definition | Required? |
|--|--|--|--|
| time | number | Epoch time of data point (the number of seconds since January 1, 1970 (GMT)) | * |
| hs | number | Significant wave height (m) ||
| tp | number | Peak wave period (s) ||
| dp | number | Peak wave direction (deg) ||
| ecg | number | Wave energy flux data source (kJ/m/s) ||
| sxx | number | Shoreward wave radiation stress (N/m) ||
| sxy | number | Longshore wave radiation stress (N/m) ||
| ws | number | Wind speed (m/s) ||
| wd | number | Wind direction (deg) ||