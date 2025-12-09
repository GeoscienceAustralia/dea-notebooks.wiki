## 🌏 Welcome to the DEA Notebooks ODC-STAC Hackathon!

Thanks for joining our two-day hackathon to help improve Digital Earth Australia’s (DEA) Notebooks!

## 🏆 What’s the goal of this hackathon?

The primary goal of the hackathon is to transition [DEA Notebooks](https://github.com/GeoscienceAustralia/dea-notebooks) to use [odc-stac](https://odc-stac.readthedocs.io/en/latest/). This will be the first full repository refresh of DEA Notebooks since 2019. A more detailed list of hackathon goals is outlined below.

* Convert DEA Notebooks repo to use `odc-stac.load` rather than `datacube.load​`
* Develop skills and knowledge on `odc-stac` (and STAC more generally) ​
* Further test, refine, and document alternate access patterns for DEA (e.g. CodeSpaces, Colab)
* Develop communications and KH articles on the update to DEA Notebooks
* Address backlog DEA Notebooks tasks (‘Issues’)
* Add/update documentation and guides to the DEA Notebooks wiki on accessing DEA data via sandbox, GitHub Codespaces, Google Colab and local environments

## 🗓️ Hackathon Structure
**Day 1**

9am 
* Introduction
* Assign yourself (or small team) to tasks in the [Hackathon project board](https://github.com/orgs/GeoscienceAustralia/projects/9/views/1)
* Get started!

**Day 2**

9am 
* Open discussion on any issues encountered on Day 1

3.30pm
* Showcase of work
* Discuss next steps and timeline for approval and deployment of updated DEA-Notebooks
* Publication of JOSS paper timeline?


## 🔧 Helpful Resources

### Planning tools
* [Hackathon project board](https://github.com/orgs/GeoscienceAustralia/projects/9/views/1): See what needs doing, and what others are working on 
* [Prioritised notebook list](https://geoscienceau.sharepoint.com/:x:/s/DEA/EW0DRYJkV8VOmcofu0bi5a8BJ_wSC6_-0tpIE752C_9eVQ?wdOrigin=TEAMS-MAGLEV.p2p_ns.rwc&wdExp=TEAMS-TREATMENT&wdhostclicktime=1765242258668&web=1): Shows which notebooks are highest priority for updating (but feel free to pick any!)

### Getting set up
* [Set up instructions](#%EF%B8%8F-dea-sandbox-set-up-instructions): How to get your environment running - see below
* [`develop_stac` branch](https://github.com/GeoscienceAustralia/dea-notebooks/tree/develop_stac): The branch we're working in - make sure you're on it!
* [DEA_notebooks_template](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop_stac/DEA_notebooks_template.ipynb): The latest notebook layout and style we are standardising on

### Example notebooks already coverted to STAC and new notebooks template
* [Introduction to loading data with STAC](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop_stac/Beginners_guide/04a_Loading_data_STAC.ipynb)
* [Introduction to DEA Surface Reflectance (Landsat, Collection 3)](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop_stac/DEA_products/DEA_Landsat_Surface_Reflectance.ipynb)
* [Using "load_ard" to load and cloud mask Landsat and Sentinel-2](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop_stac/How_to_guides/Using_load_ard.ipynb)
* [Generating satellite imagery animations](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop_stac/Interactive_apps/Generating_satellite_animations.ipynb)
* [Monitoring coastal erosion along Australia's coastline](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop_stac/Real_world_examples/Coastal_erosion.ipynb)

### Other resources
* [Knowledge Hub article on STAC](https://knowledge.dea.ga.gov.au/guides/setup/gis/stac/) 
* [DEAfrica `odc-stac` conversion repository](https://github.com/digitalearthafrica/deafrica-direct-access)
* [FrontierSI `odc-stac` example notebooks](https://github.com/frontiersi/eo-insights)
* [`odc-stac` docs page](https://odc-stac.readthedocs.io/en/latest/)
* [`pystac-client` docs page](https://pystac-client.readthedocs.io/en/stable/)
* [`pystac` docs page](https://pystac-client.readthedocs.io/en/stable/)
* [STAC spec](https://stacspec.org/)
* [Introduction to STAC (with the Brazilian DataCube)](https://github.com/brazil-data-cube/code-gallery/blob/master/jupyter/Python/stac/stac-introduction.ipynb)

## ✅ Generalised Notebook Conversion Checklist
* Notebook updated to follow [updated DEA Notebooks template format](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop_stac/DEA_notebooks_template.ipynb)
* For STAC loading:
    * odc-stac `load()` and `configure_s3_access` imported
    * `pystac_client` `Client` imported
    * Environment setup includes `catalog`, `stac_client` and `configure_s3_access()`
    * Cell that searched a collection for items with `pystac-client`
    * Cell that loads discovered items into an xarray with `odc-stac`
* Notebook no longer requires `datacube`
* Notebook no longer does `sys.path.insert(1, '../Tools/')`

## ⚙️ Set up instructions

### DEA Sandbox

1. Start up an **"unstable" Sandbox server**
2. Navigate to where you have cloned your repo, e.g.:
    ```
    cd dev/dea-notebooks
    ```
3. Make sure you have the latest copy of the repo:
    ```
    git pull
    ```
4. Check out `develop_stac` branch:
    ```
    git checkout --track origin/develop_stac
    ```
5. Create a copy of `develop_stac` to do your work:
    ```
    git checkout -b my_new_branch develop_stac
    ```
6. Install latest local version of DEA Tools:
    ```
    pip install -e .
    ```
> [!IMPORTANT]  
> Installing DEA Tools with `pip install -e .` is important to make sure you can access any functions we update during the hack.

7. Update your notebook to use STAC and the new DEA Notebooks template
8. When ready, commit and push your changes:
    ```
    git commit -am 'I made some changes woooo'
    git push
    ```
9. Raise a pull request in the DEA Notebooks repository, setting the "base branch" as `develop_stac`:
<img width="604" height="93" alt="image" src="https://github.com/user-attachments/assets/8bc45c43-c815-4766-b500-9923f58a026b" />

### Github CodeSpaces

Instead of using the sandbox environments, you can also **launch a GitHub CodeSpace** cloud instance by clicking the badge below. If you are accessing DEA notebooks from outside the Geoscience Australia organisation, you should use this option.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/GeoscienceAustralia/dea-notebooks/tree/develop_stac)

> [!TIP]
> Allow CodeSpaces a few minutes to bootup and for all python libraries to install. 
> To **open Jupyterlab** within the default VSCode session (if you perfer that IDE), in the terminal run `jupyter lab --no-browser --NotebookApp.token=''`, and jupyter lab will open in a seperate browser tab. Note, you may have to **disable any pop-up blockers** in your browser. Alternatively, you can configure your Github CodeSpaces settings to open Jupyterlab by default; go to [Editor preferences](https://github.com/settings/codespaces).

> [!WARNING]  
> When you open a Codespace, the compute time is billed to **your own GitHub account** (using your free monthly allowance or any paid plan you may have).
> [Free users](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces) get 120 compute hours per month. The compute size set up for this repo is **4 cores, 16GB RAM, 15GB of storage.** On a free account, this means you have 30 free hours of usage per month.

### Opening Codespaces using VS Code (Desktop)
If you work within vs code, you can open codespaces within your IDE rather than in a web UI. To do this, you must:
* have vs code installed
* install the codespaces extension from the vs code extensions tab: 
<img width="388" height="143" alt="image" src="https://github.com/user-attachments/assets/177b39c6-4364-48e3-8c75-5b251e7091bd" />

* Set the default editor to VS Code (Desktop) by:
> * In the upper-right corner of any page on GitHub, click your profile picture, then click **Settings**
> * In the "Code, planning, and automation" section of the sidebar, click **Codespaces**
> * Under "Editor preference", select the option you want


You can also find instructions for setting up codespaces to open in vs code [here](https://docs.github.com/en/codespaces/developing-in-a-codespace/using-github-codespaces-in-visual-studio-code).

