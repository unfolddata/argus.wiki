# File and directory conventions

## Directory structure

Directory structure and file name conventions

```
/
├── data/ 
│   ├── [yyyymm].[site_id].[data_source].csv    (either)
│   ├── [epoch].[site_id].[data_source].csv     (or)
│   └── ...
├── images/
│   ├── [epoch].[station_id].[image_source].[image_product].jpg
│   └── ...
├── stations.csv
└── sites.csv
```

#### Directory `data/`

Monthly archives for each site and "data_source", allowing to provide timeseries data either in individual files (one file for each data timeseries, necessary for differing timesteps) or in joint files (for equal timesteps).

Filenames encode:
- `month`: expressed either in year/month (yyyymm) or epoch time (the number of seconds since January 1, 1970 (GMT))
- `site_id`: the unique site identifier
- `data_source`: the data source reference stored in the sites definition file

#### Directory `images/`

Images for each station, image source and image product. Based on file naming conventions from https://github.com/Coastal-Imaging-Research-Network/Forum-Wiki/wiki/Directory-Naming-Conventions (omitting redundant "longHumanTimeDate" and directory structure)

Filenames encode:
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

## Sites definition file

A list of all sites, containing all site-specific information

| Column | Type | Definition | Required? |
|--|--|--|--|
| id | string or number | Unique site id (internal) | * |
| name | string | Public site name (as displayed on website) | * |
| lat | number | Site location: latitude | * |
| lon | number | Site location: longitude | * |
| timezone | string | site timezone | * |
| start | date | earliest monthly archive with available data, either year-month (`yyyymm`) or epoch date | * |
| end | date | latest monthly archive where data is available, leave blank when ongoing ||
| msl | number | Mean Sea Level at site (m) (used as reference for waterlevel timeseries) ||
| mhw | number | Mean High Water level at site (m) ||
| mhhw | number | Mean High High Water level at site (m) ||
| mlw | number | Mean Low Water Level at site (m) ||
| mllw | number | Mean Low Low Water Level at site (m) ||
| orient | number | Beach orientation (used as reference for wave direction timeseries) ||
| hs | string | Significant wave height data source, referencing data source where wave height data timeseries is stored, leave blank when not available for site ||
| tp | string | Peak wave period data source, referencing data source where wave period data timeseries is stored, leave blank when not available for site ||
| dp | string | Peak wave direction data source, referencing data source where wave direction data timeseries is stored, leave blank when not available for site ||
| ecg | string | Wave energy data source, referencing data source where wave energy data timeseries is stored, leave blank when not available for site ||
| sxx | string | Shoreward wave radiation stress data source, referencing data source where wave radiation stress data timeseries is stored, leave blank when not available for site ||
| sxy | string | Longshore wave radiation stress data source, referencing data source where wave radiation stress data timeseries is stored, leave blank when not available for site ||
| ws | string | Wind speed data source, referencing data source where wind speed data timeseries is stored, leave blank when not available for site ||
| wd | string | Wind direction data source, referencing data source where wind direction data timeseries is stored, leave blank when not available for site ||

## Stations definition file

A list of all stations, containing all station-specific information

| Column | Type | Definition | Required? |
|--|--|--|--|
| id | string or number | Unique station id (internal) | * |
| name | string | Public station name (as displayed on website) | * |
| site_id | string or number | Reference to unique site id | * |
| lat | number | Station location: latitude (optional: if different from site lat) ||
| lon | number | Station location: longitude (optional: if different from site lat) ||
| start | date | Date of first available images, epoch date | * |
| end | date | Date of last available images | * |
| orient | number | Beach orientation (optional: if different from site orientation) ||
| cameras | number | Number of cameras available at station | * |
| rm | boolean | Rectified-merged source available? ||
| snapshot | boolean | 'Snapshot' product available? ||
| timex | boolean | 'Timex' product available? ||
| bright | boolean | 'Bright' product available? ||
| dark | boolean | 'Dark' product available? ||
| rundark | boolean | 'Rundark' product available? ||

