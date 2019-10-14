## Getting started
* Link to [DEA Sandbox](https://app.sandbox.dea.ga.gov.au/)
* [Getting started guide (best place to start)](https://github.com/GeoscienceAustralia/dea-notebooks/wiki#getting-started-guide)

### Other useful links
* [Guide to using Git on the Sandbox](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-Git-on-the-DEA-Sandbox)
* [Guide to contributing DEA-notebooks refresh notebooks through Git](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/DEA-notebooks-refresh:-contributing-new-notebooks-through-git)
* [Guide to loading Collection 3 Landsat](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/DEA-notebooks-refresh:-Collection-3-Landsat)
* [Template notebook](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop/DEA_notebooks_template.ipynb)
* [`develop` branch to add notebooks to](https://github.com/GeoscienceAustralia/dea-notebooks/tree/develop)
* [Excel page of existing notebooks](https://docs.google.com/spreadsheets/d/1p9jq-FNJx9X1ovX7W7JdViBpk1lTvy1pkI_yDWJMmEY/edit#gid=0)
* If you find any datasets or packages missing from the NCI or DEA Sandbox, [record them here](https://github.com/GeoscienceAustralia/dea-notebooks/issues/344)

## Notebook categories
### Beginners_guide

The following notebooks will enable new users to get started with the DEA API:

* 01_Getting started on DEA sandbox
* 02_Getting started on NCI
* 03_Introduction to Jupyter notebooks - Claire P (see pull request)
  * Running a cell
  * Types of Jupyter cells
  * Exporting as a .py script
* 04_Introduction to Open Data Cube (ODC structure, Link to ODC repo's?)
* 05_Introduction to DEA - Claire P (in progress)
  * Review sensors
  * Analysis ready data (at least, introduce NBAR, NBART, OA)
  * Discuss data formats e.g. CRS, band names etc
* 06_Introduction to products and measurements - Claire P (see pull request)
  * How to connect to a datacube
  * List products
  * List measurements
* 07_Introduction to querying - Claire P (see pull request)
  * Loading data
  * How to read your xarray.Dataset
  * Customising the `dc.load` function 
* 08_Introduction to plotting - Claire P (see pull request)
  * View your location pre-query
  * Run a query
  * View imagery (using rgb function)
* 09_Basic analysis
  * Retrieval, basic filtering and visualisation of data
* Other training materials (notebooks or folder perhaps?)
  * ANU
  * FrontierSI
  * NCI

### Frequently_used_code
Short, simple, reproducible examples of code required to perform simple but commonly used tasks. End goal is a ‘recipe book’ of useful code that users can copy-paste into their analyses.

Feel free to add any extra notebooks/ideas to this list!

* Simple best-practice DC load with explanation of all important dc.load arguments - Kirill
* ~~load_ard - RBT~~ ([#350](https://github.com/GeoscienceAustralia/dea-notebooks/pull/350))
* Applying fmask cloud mask (flag definitions/cloud masking, possible buffering) - Imam
* ~~Calculating band indices (both manually e.g. `(ds.red - ds.blue)` and using `calculate_indices`) -Bex~~
* ~~Generating a geomedian~~ - Chad
* ~~Writing to geotiff - Chad~~ ([#371](https://github.com/GeoscienceAustralia/dea-notebooks/pull/371))
* Plotting rgb - Claire K
* Making animations - RBT
* Pixel drill - Claire K
* Polygon drill/masking xarray with a polygon - Claire K/Bex/Ness
* ~~Working with time / summarising with groupby - RBT~~ [(#366)](https://github.com/GeoscienceAustralia/dea-notebooks/pull/366)
* ~~Integrating external data (e.g. tide/river guage) - RBT~~ [(#373)](https://github.com/GeoscienceAustralia/dea-notebooks/pull/373)
* Parallelised processing with Dask - Kirill
* Virtual products - Imam
* ~~Vectorising/rastering - Chad~~
* Tasseled Cap (e.g. calculating exceedance) - Bex
* Reading/writing shapefiles - Ness
* Matching/concatenating datasets - Caitlin/Leo
* ~~Image segmentation~~ - Chad
* ~~Extracting contours - RBT~~
* Regression on geospatial data - RBT
* Applying Wofs bitmask- Belle
* Loading geotiffs into xarray - Cate
* Loading netcdfs into xarray - Cate
* Writing to netcdf - Ben

#### Unclaimed
* Lazy loading with Dask - Kirill?
* Random forest classification (simple example)
* CRS/map projections/things to do with geobox
* Interpolation/spatial resampling in xarray
* Spatial joins/merges using geopandas
* Connecting via a custom config (in notebook cell)
* Plotting and hillshading DEM data - Abhijeet K?
* Image compositing using xarray methods

### DEA_datasets
Reference or tutorial style notebooks aimed at introducing DEA’s datasets, and how to load/access/analyse them. Where possible, aimed at the beginner level.

* Landsat 5/7/8 (Collection Upgrade) - RBT
* Sentinel 2 - Claire K
* ITEM/HLTC/NIDEM - RBT
* Fractional Cover - Fang
* WOFS - Belle

#### Unclaimed
* Annual geomedians - Dale/Cate/Sean?
* S2 temporal cloudmask - Peter T/Imam? (might need to wait until data is ready)

### Real_world_examples

These notebooks feature demonstrations of how Digital Earth Australia can be used to address various problems.

These notebooks should:
* Be based around a specific scientific/management/business goal/problem, and with a useful end product/output (e.g. framed around a use case/narrative)
* Present more complex workflows often involving multiple analysis steps and/or multiple datasets (ideally using techniques available in `Frequently_used_code` notebooks)

Notebooks:
* Agriculture - Caitlin
* ~~Coastal erosion monitoring  - RBT~~
* Intertidal elevation modelling  - RBT
* Shipping lanes  - Caitlin
* Water classification with SAR  - Caitlin
* ~~Change detection with hypothesis testing - Caitlin~~
* ~~Chlorophyll detection with NDCI - Caitlin~~

### Scripts
Scripts to support common tasks for dea-notebooks users.

* Classification tools - Richard & Sean
