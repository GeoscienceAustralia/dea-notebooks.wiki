This guide will walk you through the recommended way for editing a DEA Notebook and contributing to the [dea-notebooks](https://github.com/GeoscienceAustralia/dea-notebooks) repository. It involves editing the content within the Sandbox which is an interactive online workspace where you can edit and run Jupyter Notebooks. You will edit the content on your own git branch then create a pull request. This entire process can be done in your web browser without installing anything to your computer.

1. Log in or sign up to the [DEA Sandbox](https://app.sandbox.dea.ga.gov.au/).

    The sandbox will contain the Notebooks from the `stable` branch of the `dea-notebooks` repository. However, don't edit these because your content will be overwritten.

    Learn more about [the DEA Sandbox](https://docs.dea.ga.gov.au/guides/setup/Sandbox/sandbox/).

1. Click the "**+**" (plus) icon in the top-left to open the **Launcher** then click to open the **Terminal**.

    This is a Linux terminal for your sandbox environment.

1. Navigate to the home directory then clone the 'dea-notebooks' repository's `develop` branch into a new folder called `dev`. Then, enter the `dev` folder.

    ```bash
    cd ~

    git clone --depth 1 --branch develop https://github.com/GeoscienceAustralia/dea-notebooks.git dev

    cd dev
    ```

1. Create a new git branch with a name of your choice.

    ```bash
    git checkout -b polygon_edits
    ```

1. In the sidebar of the sandbox, click to open your **dev** folder, then open any notebook. For example, click **How_to_guides** then double-click **Analyse_multiple_polygons.ipynb** to open it in a new tab.
1. Edit the notebook using this interactive editor. (Learn more about [editing Jupyter Notebooks](https://docs.dea.ga.gov.au/notebooks/Beginners_guide/01_Jupyter_notebooks/).)
1. Switch back to the **Terminal** tab then commit and push the changes to your branch. But first, you will need to configure a git email and name.

    ```bash
    git config --global user.email "you@example.com"
    git config --global user.name "Your Name"

    git status
    git add How_to_guides/Analyse_multiple_polygons.ipynb
    git commit -m "Edited the notebook: Analyse multiple polygons"
    git push -u origin polygon_edits
    ```

1. 

