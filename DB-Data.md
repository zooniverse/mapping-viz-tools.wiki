## DB Tables

### **Subjects**
Floating Forest subjects, with joined temperature data (`temp_celsius`) and cross-ID for temperature table (`temperature_grid_index`).

Column Descriptions:
- `id`: subject ID; identical to Panoptes subject ID value
- `latitude`/`longitude`: center spatial position of subject (from subject metadata)
- `date`: date of LANDSAT observation from subject metadata (format = YYYY-MM-DD)
- `metadata`/`media_location`/`subject_set_id`: Panoptes subject metadata & ancillary info
- `kelp_km2`: area of kelp coverage in square kilometers for subject, based on N >= 4 classification threshold
- `temperature_grid_index`: spatial grid ID (range: 1 to 2016) for low-res (0.25 deg) temperature grid
- `temp_celsius`: pre-joined temperature from `temperatures` DB table.  These entries are enhanced over DB-based join -- uses a local non-`NULL` value in case that best match (year-month date + spatial location) is `NULL`.

CSV Data File: [preliminary data for 1.3k subjects (Dropbox; 1.9 MB)](https://www.dropbox.com/s/vn9zde6gvyihxvp/subjects.csv?dl=0)

### **Temperatures**
Temperatures (`temp_celsius`) are available at monthly resolution (adopting value for 15th of month, no averaging attempted) for dates in the range from Jan 1982 to Dec 2019 spanning a low-to-moderate resolution spatial grid.

Column Descriptions
- `id`: arbitrary ID for gridpoint-date combination
- `latitude` / `longitude`: spatial position of grid point
- `temp_celsius`: sea surface temperature in Celsius degrees, based on Optimum Interpolation Sea Surface Temperature (OISST v2.1; [link](https://www.ncdc.noaa.gov/oisst)) derived from gridded netCDF data files ([link](https://www.ncei.noaa.gov/data/sea-surface-temperature-optimum-interpolation/v2.1/access/avhrr/)).
- `date`: date of daily temperature observation (format = YYYY-MM-DD)
- `temperature_grid_index`: spatial grid ID (range: 1 to 2016) for low-res (0.25 deg) temperature grid

CSV Data File: [data (Dropbox; 41 MB)](https://www.dropbox.com/s/s54u8ag1gxs95r3/temperatures.csv?dl=0)


## Using Temperature Data

The `subjects` and `temperatures` table share an spatial index ID (`temperature_grid_index`) that identifies the best matched gridpoint (lat/lon) for which the temperatures are available.  There are two options for aggregating temperature data for display purposes in the temperature plot of the map detail interface:
1. Each subject entry has a pre-joined `temp_celsius` value available in the `subjects` table.  Pro: Over a given time bin, averaging these `temp_celsius` entries will provide a meaningful average temperature that takes into account the relative intra-bin distribution of ages and temperatures. Con: the availability and temporal coverage of temperatures is limited to the temporal coverage of the subjects.
2. For a given selection of `subjects` rows, one can select the most common / mode of the `temperature_grid_index` to define a "best match" series of temperatures to display.  This time series can either be display at full monthly resolution, or averaged to create a lower resolution set of values to match the subject time binning.  Pro: selecting a given spatial grid point in the temperature data provides full temporal coverage (monthly over 1982-2019 range).  Con: This option may obscure trends due to intra-bin date distributions of subjects.