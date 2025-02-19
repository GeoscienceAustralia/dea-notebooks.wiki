1. Register for an account on the NCI [using the guide here](https://knowledge.dea.ga.gov.au/setup/NCI/account.html)
    * Pay particular attention to the [NCI Data Access Groups](https://knowledge.dea.ga.gov.au/setup/NCI/account.html#id2) step of the guide. Joining these NCI projects allows you to have access to DEA's satellite datasets and derived products.
    * At minimum, we recommend joining: 
        * `wd8` (to use the Virtual Desktop Intrastructure)
        * `xu18` (to use the latest Geoscience Australia Landsat Analysis Ready Data Collection 3)
        * `ka08` (to use the latest Geoscience Australia Sentinel-2 Analysis Ready Data Collection 3)
        * `jw04` (to use the latest Landsat Derivatives Collection 3 data, e.g. WO, FC)
        * `fk4` (to use legacy derived DEA products, e.g. NIDEM, ITEM, HLTC)
        * `if87` (to use legacy Geoscience Australia Sentinel-2 Analysis Ready Data Collection 1)
2. Follow instructions here to [set up the Virtual Desktop Infrastructure/VDI and install DEA](https://knowledge.dea.ga.gov.au/guides/setup/NCI/README/)
   * If you run into problems with the VDI, check the latest [FAQ](https://opus.nci.org.au/display/Help/4.+VDI+FAQ)
3. Follow the instructions in [Using git with DEA Notebooks](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-git) to start writing your own notebooks or contribute back to the repository using `git` or Github.

## Using the NCI -- note, the documentation above is current as at Feb 2025. The documentation below is out of date ---

Advanced users can use the NCI via the Virtual Desktop Infrastructure (VDI) instead of the Sandbox. The steps to do so are very similar to those for the Sandbox; however, please note the following.

* To get started with `dea-notebooks` using git on the NCI, the first step is to clone this repository to a suitable location. This will most likely be a location you can access on the VDI, so you can easily work with your notebooks. Note that this repo is likely to become quite large, so make sure you have enough space in the location you clone the repository to (i.e. probably not your home directory, but a directory on `/g/data/` should be perfect). 
* If you haven't used Git on the VDI before, you will need to set up some SSH keys before you will be able to clone the repository. To set up the SSH keys, follow these [instructions to generate a new SSH key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) in your home directory on the VDI. You will need to generate the key, register it with your `ssh` agent, and then [add the newly generated id_rsa.pub public key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent). 

<details>
<summary><strong>Troubleshooting: Firefox web browser freezing</strong></summary>

<br />

Some VDI users have encountered an issue with the Firefox browser freezing with an `A webpage is slowing down your browser` error when attempting to launch JupyterLab. This seems to occur when there is a large Git repository (e.g. DEA Notebooks) in JupyterLab's working directory that causes issues with the `jupyterlab_git` extension. A workaround for this issue is to disable this extension: to do this, right click on the "Digital Earth Australia" icon on your desktop, click "Properties", and replace the text in "Command:" with the following:

```bash
bash -c "module use /g/data/v10/public/modules/modulefiles && module load dea && module load otps && module load ffmpeg && jupyter serverextension disable jupyterlab_git && jupyter lab --notebook-dir=~ --NotebookApp.default_url=lab/tree/dea-notebooks"
```

Alternatively, run the following line before launching JupyterLab (e.g. in a shell script or on the command line):

```bash
jupyter serverextension disable jupyterlab_git
```
</details>

<details>
<summary><strong>Troubleshooting: Errors after VDI release on 26 October 2020</strong></summary>

<br />

Some VDI users have experienced errors after the new VDI release on 26 October 2020. Check out the [VDI FAQ](https://opus.nci.org.au/display/Help/4.+VDI+FAQ) for help on this issue
</details>

[DeaNotebooksRepo]: https://github.com/GeoscienceAustralia/dea-notebooks
[PrChecklist]: https://github.com/GeoscienceAustralia/dea-notebooks/blob/stable/.github/PULL_REQUEST_TEMPLATE.md