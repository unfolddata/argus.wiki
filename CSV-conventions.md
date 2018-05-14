#### Sites definition file

CSV file with a list of all sites, containing all site-specific information

| Column | Type | Definition | Required? |
|--|--|--|--|
| id | string or number | Unique site id (internal) | * |
| name | string | Public site name (as displayed on website) | * |
| lat | number | Site location: latitude | * |
| lon | number | Site location: longitude | * |
| TZName | string | site timezone | * |
| TZOffset | number | difference from GMT in minutes | * |
| start | date or number | earliest monthly archive with available data, year-month (`yyyymm`) | * |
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
| wlev | string | Water level data source, referencing data source where water level data timeseries is stored, leave blank when not available for site ||

#### Stations definition file

CSV file with a list of all stations, containing all station-specific information

| Column | Type | Definition | Required? |
|--|--|--|--|
| id | string or number | Unique station id (internal) | * |
| shortName | string | Unique station short name (internal) | * |
| name | string | Public station name (as displayed on website) | * |
| siteID | string or number | Reference to unique site id | * |
| lat | number | Station location: latitude (optional: if different from site lat) ||
| lon | number | Station location: longitude (optional: if different from site lat) ||
| timeIN | number | Date of first available images, epoch date | * |
| timeOUT | number | Date of station retirement, epoch date | |
| orient | number | Beach orientation (deg, optional: if different from site orientation) ||
| cameras | number | Number of cameras available at station | * |
| rm | boolean | Rectified-merged source available? ||
| snapshot | boolean | 'Snapshot' product available? ||
| timex | boolean | 'Timex' product available? ||
| bright | boolean | 'Bright' product available? ||
| dark | boolean | 'Dark' product available? ||
| rundark | boolean | 'Rundark' product available? ||
| var | boolean | 'Standard deviation' product available? ||

#### Data files

CSV file for met data that can contain timeseries for one or more data sets with equal timesteps.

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
| wlev | number | Water level (m) ||

#### Image files

CSV file as image index for timeseries for all available images (for each product)

| Column | Type | Definition | Required? |
|--|--|--|--|
| time | number | Epoch time of available image file (the number of seconds since January 1, 1970 (GMT)) | * |
| snapshot | boolean | 'Snapshot' product available? ||
| timex | boolean | 'Timex' product available? ||
| bright | boolean | 'Bright' product available? ||
| dark | boolean | 'Dark' product available? ||
| rundark | boolean | 'Rundark' product available? ||
| var | boolean | 'Standard deviation' product available? ||