# Digital Earth Australia Notebooks wiki

<!-- ## Getting started -->
<!--  -->
<!-- To get started, see either of these articles. -->
<!--  -->
<!-- * [Create a DEA Notebook](/GeoscienceAustralia/dea-notebooks/wiki/Create-a-DEA-Notebook) -->
<!-- * [Edit a DEA Notebook](/GeoscienceAustralia/dea-notebooks/wiki/Edit-a-DEA-Notebook) -->

## Useful links

* The [Digital Earth Australia User Guide](https://docs.dea.ga.gov.au/)
* The [Digital Earth Australia Glossary](https://docs.dea.ga.gov.au/about/glossary.html)
* Join the [Open Data Cube slack](https://opendatacube.slack.com). This is a friendly and active community of Open Data Cube users who are always happy to help answer any questions about DEA, Open Data Cube, `xarray` and Python!
* The DEA NCI and Sandbox environments both contain slightly different datasets. To see what data is available, use:
    * [DEA Explorer](https://explorer.dea.ga.gov.au/) for browsing the data that is available within DEA's NCI environment
    * [DEA Sandbox Explorer](https://explorer.sandbox.dea.ga.gov.au) for browsing the data that is available within DEA's Sandbox environment
* Explore DEA products in [DEA Maps](https://maps.dea.ga.gov.au/)

### External links
* Very extensive page of resources for performing [deep learning on satellite imagery](https://github.com/robmarkcole/satellite-image-deep-learning)


## Getting started on the DEA Sandbox

1. Sign up to the DEA Sandbox JupyterLab environment using your email and log in [using the guide here](https://docs.dea.ga.gov.au/setup/Sandbox/sandbox.html). This may take ~5 minutes if this is the first time signing in to the Sandbox.
2. One you are logged in to the Sandbox, you will be presented with a selection of ready-made Jupyter notebooks in the Sandbox's built-in file browser which will walk you through getting started with DEA. Browse to find a notebook you want to run (e.g. `Beginners_guide/Jupyter_notebooks.ipynb`) and double-click to launch it.
3. Follow the instructions in [Using git with DEA Notebooks](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-git) to start writing your own notebooks or contribute back to the repository using `git` or Github.

## Getting started on the NCI/Virtual Desktop Infrastructure

1. Register for an account on the NCI [using the guide here](https://docs.dea.ga.gov.au/setup/NCI/account.html)
    * Pay particular attention to the [NCI Data Access Groups](https://docs.dea.ga.gov.au/setup/NCI/account.html#id2) step of the guide. Joining these NCI projects allows you to have access to DEA's satellite datasets and derived products.
    * At minimum, we recommend joining: 
        * `wd8` (to use the Virtual Desktop Intrastructure)
        * `xu18` (to use the latest Geoscience Australia Landsat Analysis Ready Data Collection 3)
        * `ka08` (to use the latest Geoscience Australia Sentinel-2 Analysis Ready Data Collection 3)
        * `jw04` (to use the latest Landsat Derivatives Collection 3 data, e.g. WO, FC)
        * `fk4` (to use legacy derived DEA products, e.g. NIDEM, ITEM, HLTC)
        * `if87` (to use legacy Geoscience Australia Sentinel-2 Analysis Ready Data Collection 1)
2. Follow instructions here to [set up the Virtual Desktop Infrastructure/VDI and install DEA](https://docs.dea.ga.gov.au/setup/NCI/install.html)
   * If you run into problems with the VDI, check the latest [FAQ](https://opus.nci.org.au/display/Help/4.+VDI+FAQ)
3. Follow the instructions in [Using git with DEA Notebooks](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-git) to start writing your own notebooks or contribute back to the repository using `git` or Github.

## DEA Notebooks template notebook

When writing notebooks for your own analyses, copy and rename the [DEA Notebooks template notebook](https://github.com/GeoscienceAustralia/dea-notebooks/blob/master/DEA_notebooks_template.ipynb). This template has been developed to make it easier to create new notebooks that meet all pull request checklist requirements. The template notebook contains a simple structure and useful general advice on writing and formatting Jupyter notebooks. 
