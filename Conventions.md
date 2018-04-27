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