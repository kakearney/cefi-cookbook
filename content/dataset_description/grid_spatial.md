## Spatial grids

CEFI output data is currently available on two types of horizontal spatial grids: the native (previously sometimes referred to as raw) grid and the regridded grid.

### The native (raw) horizontal grid

#### The Arakawa C grid

MOM6 uses an Arakawa C grid, which co-locates different types of model variables in different parts of the model grid cells, as follows:

<!-- TODO: add figure 
![Alt text](../../../ak_regional_mom6/workflows_quarto_book/_book/cefi_dataset_files/figure-html/fig-arakawagrid-output-1.png)
%| fig-cap: Schematic of the Arakawa C grid, showing positioning of tracer (h- or T-), corner (C- or q-), u-, and v-points, as well as indices for arrays within the model source code (i,j) and dimensions in files (iq,jq,ih,jh). 
-->

Within each grid cell, there are few primary locations where data will be located:

- **h-points** (also sometimes known as T-points): These are located in the center-ish of each grid cell, and are where most of the tracer variables --- like temperature, salinity, and all the biogeochemical variables --- are located.
- **u-points** and **v-points**: These are located in the middle-ish of the grid cell edges, and are where variables related to velocities are found.  They are staggered such that things pertaining to the x-direction (u-points) are offset from those pertaining to the y-direction (v-points).^[This staggering of variables is employed to retain non-divergence of the flow at all times, and it allows for more accurate representation and computation of physical quantities in numerical models.]
- **q-points**: These are the grid cell corners, and are where variables related to vorticities are found.  q-point coordinates are also useful when plotting h-point data, since the adjacent q-points define the bounds of the grid cell in which tracer data is located.

All points are indexed with an (i,j) scheme, where i increases in the x direction (east-ish for most domains) and j increases in the y direction (north-ish for most domains).  

:::{.callout-note}
The indexing uses a north-east convention, meaning that q(i,j), u(i,j), and v(i,j) are north and/or east of h(i,j) in the MOM6 calculations.  This is primarily relevent if one is looking at array-based equations in the model source code.
:::

#### Geographical coordinates for the native grid {#sec-geocoord}

While the diagram above shows a grid cell as a neat square, most MOM6 grids (including all the CEFI ones) are neither orthogonal nor east/north-aligned.  This means that the x- and y- (i.e., i- and j-) axes do not align neatly with longitude and latitude axes.  

The geographical coordinates for all points can be found in the following variables:

- h-points: `geolat`, `geolon`
- q-points: `geolat_c`, `geolon_c`
- u-points: `geolat_u`, `geolon_u`
- v-points: `geolat_v`, `geolon_v` 

The appropriate coordinate variables are replicated throughout the CEFI datasets for easy access.

#### Indexing the native horizontal grid

Each native-grid variable file includes a set of coordinate variables that describe the along-axis dimensions of the grid that the variable lies on.  Depending on the archiving options used for a given simulation, and whether the variable derives from the ocean or ice module, you will find one of the following sets of dimensions with associated coordinate variables:

- **ih, jh, iq, jq**:  integer-like indices that represent where each point is in grid-cell space, with i along the x axis and j along the y axis.  The q-points count in whole numbers (0, 1, 2, ..., N), while the h-points are staggered halfway (0.5, 1.5, 2.5, ..., N-0.5).  Variable placement is as follows: h(ih,jh), q(iq,jq), u(iq,jh), or v(ih,jq). 

- **xh, yh, xq, yq**: "nominal longitude/latitude" values.  These reflect the location of the grid's first row and column in geographical space.  But despite the label, these are *not* the true geographical coordinates of the points.  Depending on the characteristics of a grid, plotting values using these coordinates may look almost correct (NWA) or very distorted (NEP, Arctic) in terms of geographic location.  Variable placement is as follows: h(xh,yh), q(xq,yq), u(xq,yh), or v(xh,yq). 

- **xT, yT, xTe, yTe, xB, yB**: identical to the above "nominal longitude/latitude" values, but for variables that derive from the ice model rather than the ocean model.  Variable placement is as follows: h(xT,yT), q(xTe,yTe), u(xB,yT), or v(xT,yB).


Below, you can see the results of visualizing the northeast Pacific (NEP) grid using these various dimensions and/or coordinates.

<!-- 
TODO: add figure
![Alt text](../../../ak_regional_mom6/workflows_quarto_book/_book/cefi_dataset_files/figure-html/fig-dimensioncoord-output-1.png) 
%| fig-cap: The NEP grid plotted using cartesian i/j space, cartesian nominal lat/lon, and geographic coordinates using an equidistant conic projection.
-->

### The regridded (regrid) horizontal grid

The regridded data has been interpolated to a regular, east/north-oriented grid, with vector coordinate data (`lat`, `lon`, and `time`) included within the individual data files for easy access.  This makes the files easy to work with and compatible with most netCDF-reading software using out-of-the-box settings.

There are some tradeoffs when opting for this horizontal grid, though.  First, for data size considerations, the choice was made to maintain the approximate grid size when moving from the native grid to the regridded one.  For nearly rectilinear grids (e.g. the northwest Atlantic (NWA)), this preserves a similar spatial resolution to the native grid.  But for the diagonally-oriented northeast Pacific (NEP), the regridding loses significant resolution in the southern portion of the domain and increases the sparsity of the dataset.

<!-- 
TODO: add figure
![Alt text](../../../ak_regional_mom6/workflows_quarto_book/_book/cefi_dataset_files/figure-html/fig-rawregrid-output-1.png)
![Alt text](../../../ak_regional_mom6/workflows_quarto_book/_book/cefi_dataset_files/figure-html/fig-rawregrid-output-2.png)
%| fig-cap: Grid scale resolution (square root of grid cell area) in the a) raw versus b) regridded datasets for the NWA and NEP regions.
%| fig-subcap:
%|   - Raw
%|   - Regridded
-->