(sec:dataset:intro)=
## Introduction

The CEFI dataset is a collection of regional MOM6 ocean simulation output that spans a variety of regional domains, experiment types, focus areas, and spatiotemporal scales.  In this Dataset Overview section, we provide some high-level context for the dataset to help users better explore, sift through, and understand the data available.  We hope this will serve as a quick introduction for users new to working with this type of ocean model output, and also as a place to highlight and aggregate key information about each dataset.

### A very brief intro to MOM6

[The Modular Ocean Model, version 6 (MOM6)](https://www.gfdl.noaa.gov/mom-ocean-model/) is the ocean component of the NOAA Geophysical Fluid Dynamics Laboratory (GFDL)’s earth system model (ESM4). This model has been developed over several decades and is one of the world’s premier ESMs. The MOM6 ocean model simulates physical ocean dynamics like ocean currents, temperature, and salinity, and can be coupled to a sea ice model (SIS2) that simulates formation and melting of sea ice and an ocean biogeochemical model (COBALT) that simulates nutrient cycling and lower trophic level dynamics.

For the CEFI program, MOM6 is used in a regional configuration, usually coupled to the SIS2 sea ice model and COBALT biogeochemical model.  While the global version of MOM6 has existed for many decades, the regional version has been developed much more recently. Simulating open lateral boundaries is a complex task, and it took time to add these capabilities in a manner compatible with the global MOM6 configuration.  A description of how these boundary conditions are implemented can be found in the [documentation paper](https://gmd.copernicus.org/articles/16/6943/2023/) for the northwest Atlantic implementation. Both the global and regional implementations use the same underlying code base.

MOM6 is widely used today in both global and regional configurations by major earth system modeling centers around the world.  For more information about the model and its many current uses, and to access its public development tools, please visit the [MOM6 Documentation](https://mom-ocean.github.io).


### The CEFI Dataset components

The CEFI dataset is organized around a few different components.  

**Region/domain: Where?**

The model grid determines where the simulation is located in the world and the spatial resolution at which that region is resolved.  See {ref}`sec:dataset:regions` for more information about the primary CEFI regions.

**Experiment type: When?**

The experiment type encompasses the type of forcing datasets used to drive the model, generally determining whether the simulation is retrospective (hindcasts) or forward-looking (forecast and projections).  Different experiment types are designed to explore different types of research and management questions.  See {ref}`sec:dataset:experiments` pages for more details on the 
experiment types available within the CEFI collections.

**Grid options: How was it saved?**

CEFI data is available on two different spatial grids (native and regridded) and a variety of temporal archiving grids. See {ref}`sec:dataset:grids` for more information about these grids.

**Variables: What?**

The MOM6-SIS2-COBALT model includes hundreds of different output diagnostic variables, ranging from common ocean and ecosystem properties like temperature, salinity, and phytoplankton biomass to obscure intermediate properties likely only examined by a handful of topic area experts.  But the diagnostic archiving scheme is very flexible, meaning that lead modelers can choose which of these to archive, and at what temporal resolution, for any given simulation.  

Some efforts have been made to standardize the output diagnostics across CEFI simulation types, but you may still find considerable variability in what is available across each.  We recommend using the [interactive availability matrix](https://viz.pmel.noaa.gov/cefi) to peruse which variables are available across simulations; see {ref}`sec:dataaccess:findingdata` for more details.

**Release: When was it updated?**

<!-- TODO: come back to this once I've sorted out the releases -->

<!-- 

**Datasets (Repositories)**



At the highest level, simulation output is collected into individual repositories based on two characteristics:

Regional grid: 

Experiment type: 

The naming scheme for the CEFI datasets follows a "gridname-experiment-type" naming scheme.  See the {ref}`sec:dataset:regions` and {ref}`sec:dataset:experiments` pages for more details on the specific model grids and experiment types available within the CEFI collections.

**Groups: spatial and temporal grids**

Each CEFI dataset is split into two group levels.  

The first grouping separates output based on whether variables are located on the model's native grid or have been interpolated to a regular east/north-oriented grid.  See {ref}`sec:dataset:grids` for more information about these grids.

The second grouping level separates variables based on their temporal archiving period.  Internally, the MOM6 uses a few different time steps for different processes, on the order of a few minutes, but output is typically archived over longer intervals for dataset size considerations.  In the CEFI dataset, a few key variables are archived using daily averages.  The majority of output diagnostics are archived at monthly resolution, and a handful at yearly resolution.  Each domain may also include static variables, which refer to non-time-varying diagnostics, typically those related to the model grid (e.g., bathymetry, grid cell area).

**Variables**
 -->
