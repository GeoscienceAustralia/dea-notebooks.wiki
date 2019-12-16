# Digital Earth Australia Notebooks wiki

## Useful links

* The [Digital Earth Australia User Guide](https://docs.dea.ga.gov.au/)
* Join the [Open Data Cube slack](https://opendatacube.slack.com). This is a friendly and active community of Open Data Cube users who are always happy to help answer any questions about DEA, Open Data Cube, `xarray` and Python!
* The DEA NCI and Sandbox environments both contain slightly different datasets. To see what data is available, use:
    * [DEA Explorer](https://explorer.dea.ga.gov.au/ls5_fc_albers) for browsing the data that is available within DEA's NCI environment
    * [DEA Sandbox Explorer](https://explorer.sandbox.dea.ga.gov.au/ls5_fc_albers) for browsing the data that is available within DEA's Sandbox environment

## Getting started on the DEA Sandbox

1. Sign up to the DEA Sandbox JupyterLab environment using your email and log in [using the guide here](http://geoscienceaustralia.github.io/digitalearthau/setup/sandbox.html). This may take ~5 minutes if this is the first time signing in to the Sandbox.
2. One you are logged in to the Sandbox, you will be presented with a selection of ready-made Jupyter notebooks in the Sandbox's built-in file browser which will walk you through getting started with DEA. Browse to find a notebook you want to run (e.g. `Beginners_guide/01_Jupyter_notebooks.ipynb` and double-click to launch it.

3. The previous steps allow you to load and run existing notebooks. To be able to write your own analyses and contribute back to the `dea-notebooks` repository, follow either of the following guides to get started with git or Github:
    * [DEA notebooks using git](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-git#guide-to-using-git-on-the-dea-sandbox): Git is a version-control software designed to help track changes to files and collaborate with multiple users on a project. Using git is the recommended workflow for working with `dea-notebooks` as it makes it easy to stay up to date with the latest versions of functions and code, and makes it impossible to lose your work.
    * [DEA notebooks using Github](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-the-Github-website): Alternatively, the Github website can be used to upload and modify the dea-notebooks repository directly. This can be a good way to get started with `dea-notebooks`.
4. When writing notebooks for your own analyses, copy and rename the [DEA Notebooks template notebook](https://github.com/GeoscienceAustralia/dea-notebooks/blob/master/DEA_notebooks_template.ipynb). This template has been developed to make it easier to create new notebooks that meet all pull request checklist requirements. The template notebook contains a simple structure and useful general advice on writing and formatting Jupyter notebooks. 
5. At the end of the notebook, add [a selection of tags using this guide](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/List-of-tags). These will be used to build an index of tags on the [DEA User Guide](https://docs.dea.ga.gov.au/genindex.html) that will help future users find the notebooks they need.
6. When you're happy with the notebook, push it to Github and [create a pull request](https://github.com/GeoscienceAustralia/dea-notebooks/pulls).


## Getting started on the NCI

1. Register for an account on the NCI [using the guide here](http://geoscienceaustralia.github.io/digitalearthau/connect/account.html)
    * Pay particular attention to the [NCI Data Access Groups](https://docs.dea.ga.gov.au/connect/account.html#id2) step of the guide. Joining these NCI projects allows you to have access to DEA's satellite datasets and derived products.
3. Follow instructions here to [set up the Virtual Desktop Infrastructure/VDI and install DEA](http://geoscienceaustralia.github.io/digitalearthau/connect/install.html)

4. The previous steps allow you to load and run existing notebooks. To be able to write your own analyses and contribute back to the `dea-notebooks` repository, follow either of the following guides to get started with git or Github:
    * [DEA notebooks using git](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-git#guide-to-using-git-on-the-nci): Git is a version-control software designed to help track changes to files and collaborate with multiple users on a project. Using git is the recommended workflow for working with `dea-notebooks` as it makes it easy to stay up to date with the latest versions of functions and code, and makes it impossible to lose your work.
    * [DEA notebooks using Github](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-the-Github-website): Alternatively, the Github website can be used to upload and modify the dea-notebooks repository directly. This can be a good way to get started with `dea-notebooks`.
5. When writing notebooks for your own analyses, copy and rename the [DEA Notebooks template notebook](https://github.com/GeoscienceAustralia/dea-notebooks/blob/master/DEA_notebooks_template.ipynb). This template has been developed to make it easier to create new notebooks that meet all pull request checklist requirements. The template notebook contains a simple structure and useful general advice on writing and formatting Jupyter notebooks. 
6. At the end of the notebook, add [a selection of tags using this guide](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/List-of-tags). These will be used to build an index of tags on the [DEA User Guide](https://docs.dea.ga.gov.au/genindex.html) that will help future users find the notebooks they need.
7. When you're happy with the notebook, push it to Github and [create a pull request](https://github.com/GeoscienceAustralia/dea-notebooks/pulls).

