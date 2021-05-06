## DB Tables

The DB for Mapping Viz Tools includes two tables:
1. **Subjects**: Floating Forest subjects, with joined temperature data (`temp_celsius`) and cross-ID for temperature table (`temperature_grid_index`).

Column Descriptions: TBD

2. **Temperatures**: Temperatures (`temp_celsius`) are available at monthly resolution for dates in the range from Jan 1982 to Dec 2019 spanning a low-to-moderate resolution spatial grid.

Column Descriptions: TBD

## Using Temperature Data

The `subjects` and `temperatures` table share an spatial index ID (`temperature_grid_index`) that identifies the best matched gridpoint (lat/lon) for which the temperatures are available.  There are two options for aggregating temperature data for display purposes in the temperature plot of the map detail interface:
1. Each subject entry has a pre-joined `temp_celsius` value available in the `subjects` table.  Pro: Over a given time bin, averaging these `temp_celsius` entries will provide a meaningful average temperature that takes into account the relative intra-bin distribution of ages and temperatures. Con: the availability and temporal coverage of temperatures is limited to the temporal coverage of the subjects.
2. For a given selection of `subjects` rows, one can select the most common / mode of the `temperature_grid_index` to define a "best match" series of temperatures to display.  This time series can either be display at full monthly resolution, or averaged to create a lower resolution set of values to match the subject time binning.  Pro: selecting a given spatial grid point in the temperature data provides full temporal coverage (monthly over 1982-2019 range).  Con: This option may obscure trends due to intra-bin date distributions of subjects.