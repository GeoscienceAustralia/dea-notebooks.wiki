This guide will show you how to create a new DEA Notebook and contribute it to the [dea-notebooks](DeaNotebooksRepo) repository. The [DEA Notebooks Template](NotebookTemplate) will be the basis of your page. You don't need to install anything to your computer; however, you must have a basic understanding of git and Github.

## Create a Notebook

1. Log in or sign up to the [DEA Sandbox](https://app.sandbox.dea.ga.gov.au/).

    The sandbox will contain the Notebooks from the `stable` branch of the `dea-notebooks` repository. Learn more about [the DEA Sandbox](https://docs.dea.ga.gov.au/guides/setup/Sandbox/sandbox/).

    | :warning: Warning |
    | :--- |
    | Don't create your Notebook in any of these folders because your changes will not be saved! |

1. Click the "**+**" (plus) icon in the top-left to open the **Launcher** then click to open the **Terminal**. This is a Linux terminal for your Sandbox environment.
1. Navigate to the home directory then clone the 'dea-notebooks' repository's `develop` branch into a new folder called `dev`. Then, enter the new `dev` folder.

    ```bash
    cd ~

    git clone --depth 1 --branch develop https://github.com/GeoscienceAustralia/dea-notebooks.git dev

    cd dev
    ```

1. Create a new git branch with a name of your choice.

    ```bash
    git checkout -b your-branch  # Change this to a relevant branch name
    ```

1. Enter the folder where you want to put your new Notebook, then copy the [DEA Notebooks Template](NotebookTemplate) to a new file with a relevant filename. For example ...

    ```bash
    cd How_to_guides

    cp ../DEA_notebooks_template.ipynb Your_page.ipynb  # Change this to a relevant filename for your page
    ```

    The filename displays in the URL of your new page, so make sure it is relevant and not too long.

1. In the sidebar, double-click your new page to open it in a new tab.
1. You can now edit your page in the interactive editor, commit your changes, and eventually publish it. Follow the [Edit a DEA Notebook](./Edit-a-DEA-Notebook) guide to complete these steps.

[DeaNotebooksRepo]: https://github.com/GeoscienceAustralia/dea-notebooks
[NotebookTemplate]: https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop/DEA_notebooks_template.ipynb
