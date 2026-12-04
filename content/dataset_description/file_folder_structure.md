## Dataset folder and file structure

All CEFI datasets are organized around the components described in the previous section.  Depending on whether you're accessing it through Earthmover or the legacy sites, the exact details vary a bit.

### Component options

```{list-table} Regions: region
:header-rows: 1
:name: tab-regions

* - Earthmover
  - Legacy Long
  - Legacy Short
* - `nwa12`
  - `northwest_atlantic`
  - `nwa`
* - `nep10k`
  - `northeast_pacific`
  - `nep`
* - `arc11k`
  - `arctic`
  - `arc`
* - `hic6k`
  - `pacific_islands`
  - `pci`
* -
  - `great_lakes`
  - `glk`
```


```{list-table} Experiment types: experiment_type
:header-rows: 1
:name: tab-experiments

* - Earthmover
  - Legacy Long
  - Legacy Short
* - `hindcast`
  - `hindcast`
  - `hcast`
* - `seasonal-forecast`
  - `seasonal_forecast`
  - `ss_fcast`
* -
  - `seasonal_forecast_initialization`  
  - `ss_fcast_init`  
* - `seasonal-reforecast`                              
  - `seasonal_reforecast`               
  - `ss_refcast`     
* -                                   
  - `decadal_forecast_initialization`   
  - `dc_fcast_init`  
* -                                   
  - `decadal_forecast`                  
  - `dc_fcast`       
* - `multi-decadal-outlook`                           
  - `multi_decadal_outlook`             
  - `multi_decade`   
```

```{list-table} Spatial grid: grid_type
:header-rows: 1
:name: tab-gridspace

* - Earthmover
  - Legacy Long
  - Legacy Short
* - `native`
  - `raw`
  - `raw`
* - `regrid`
  - `regrid`
  - `regrid`
```

```{list-table} Temporal archiving grid: output_frequency
:header-rows: 1
:name: tab-gridspace

* - Earthmover
  - Legacy Long
  - Legacy Short
* - `daily`
  - `daily`
  - `daily`
* - `monthly`
  - `monthly`
  - `monthly`
* - `yearly`
  - `yearly`
  - `yearly`
* - `static`
  - 
  - 
```

```{list-table} Subdomain: subdomain
:header-rows: 1
:name: tab-gridspace

* - Earthmover
  - Legacy Long
  - Legacy Short
* - 
  - `full_domain`
  - `full`
```

<!-- TODO: describe release naming -->

<!-- TODO: describe model temporal extent bits -->

<!-- TODO: list projection scenario options -->

### Earthmover structure

The Earthmover datasets are first subdivided at the Marketplace dataset level based on region and experiment type.  These follow the naming scheme:

`<region>-<experiment_type>`

Within each dataset, data variables are grouped into two levels based on the spatial and temporal grids:

`<spatial_grid/output_frequency`>

<!-- TODO: How will we handle releases?  Tags?  Branches? -->

### Legacy structure

The original CEFI directory structure was organized hierarchically as follows:

`<region>/<subdomain>/<experiment_type>/<output_frequency>/<grid_type>/<release>/`

All folder name components use the "Legacy Long" options from the tables above.

Within each folder, files were named using similar components, but using the "Legacy Short" options, as follows:

Hindcasts:

`<variable_name>.<region>.<subdomain>.<experiment_type>.<output_frequency>.<grid_type>.<release>.YYYY0M-YYYY0M.nc`

Forecasts: 

`<variable_name>.<region>.<subdomain>.<experiment_type>.<output_frequency>.<grid_type>.<release>.<ens>.iYYYY0M`

Multi-decadal outlooks:

`<variable_name>.<region>.<subdomain>.<experiment_type>.<output_frequency>.<grid_type>.<release>.<scenario>.YYYY-YYYY`

<!-- TODO: this projection naming scheme doesn't include parent model... update? -->