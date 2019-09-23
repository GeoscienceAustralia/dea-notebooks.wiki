## Helpful info
* [Guide to contributing DEA-notebooks refresh notebooks through Git](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/DEA-notebooks-refresh:-contributing-new-notebooks-through-git)
* [`develop` branch to add notebooks to](https://github.com/GeoscienceAustralia/dea-notebooks/tree/develop)
* [Guide to loading Collection 3 Landsat](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/DEA-notebooks-refresh:-Collection-3-Landsat)
* [Template notebook](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop/DEA_notebooks_template.ipynb)
* If you find any datasets or packages missing from the NCI or DEA Sandbox, [record them here](https://github.com/GeoscienceAustralia/dea-notebooks/issues/344)
* Link to [DEA Sandbox](https://app.sandbox.dea.ga.gov.au/)

## Frequently_used_code
Short, simple, reproducible examples of code required to perform simple but commonly used tasks. End goal is a ‘recipe book’ of useful code that users can copy-paste into their analyses.

Feel free to add any extra notebooks/ideas to this list!

* Simple best-practice DC load with explanation of all important dc.load arguments - Imam/Kirill
* ~~load_ard - Robbi~~ ([#350](https://github.com/GeoscienceAustralia/dea-notebooks/pull/350))
* Applying fmask cloud mask (flag definitions/cloud masking, possible buffering) - Imam
* Calculating band indices (both manually e.g. `(ds.red - ds.blue)` and using `calculate_indices`) - Ness/Bex
* Generating a geomedian - Chad
* Writing to geotiff - Chad
* Plotting rgb - Claire K
* Making animations - RBT
* Pixel drill - Claire K
* Polygon drill/masking xarray with a polygon - Claire K/Bex
* Working with time / summarising with groupby - RBT
* Integrating external data (e.g. tide/river guage) - RBT
* Lazy loading with Dask - Kirill
* Parallelised processing with Dask - Kirill
* Virtual products - Imam
* Vectorising/rastering - Claire K
* Tasseled Cap (e.g. calculating exceedance) - Bex
* Reading/writing shapefiles - Ness
* Matching/concatenating datasets - Caitlin/Leo
* Image segmentation - Chad
* Extracting contours - RBT
* Regression on geospatial data - RBT

#### Unclaimed
* Writing to netcdf - Bex?
* Applying Wofs bitmask- Belle?
* Loading netcdfs into xarray
* Loading geotiffs into xarray
* Conditional reclassification
* CRS/map projections
* Interpolation/resampling 
* Spatial joins/merges

## DEA_datasets
Reference or tutorial style notebooks aimed at introducing DEA’s datasets, and how to load/access/analyse them. Where possible, aimed at the beginner level.

* Landsat 5/7/8 (Collection Upgrade) - RBT
* Sentinel 2 - Claire K
* ITEM/HLTC/NIDEM - RBT

#### Unclaimed
* Annual geomedians - Dale/Cate/Sean?
* WOFS - Belle/Bex/Cate/Ben?
* Fractional Cover - Fang?
* S2 temporal cloudmask - Peter T/Imam? (might need to wait until data is ready)
