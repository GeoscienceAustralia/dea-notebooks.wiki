This guide will show you the recommended way for editing a DEA Notebook and contributing to the [dea-notebooks](DeaNotebooksRepo) repository. It involves editing the content within the Sandbox which is an interactive online workspace where you can edit and run Jupyter Notebooks. You don't need to install anything to your computer; however, you must have a basic understanding of git and Github.

| :blue_book: Making a minor edit? |
| :--- |
| You can save time by instead [editing using the Github website](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-the-Github-website). |

## Edit a Notebook

1. Log in or sign up to the [DEA Sandbox](https://app.sandbox.dea.ga.gov.au/).

    The sandbox will contain the Notebooks from the `stable` branch of the `dea-notebooks` repository. Learn more about [the DEA Sandbox](https://docs.dea.ga.gov.au/guides/setup/Sandbox/sandbox/).

    | :warning: Warning |
    | :--- |
    | Don't edit these Notebooks directly because your changes will not be saved! |

    ![The Launcher application in the Sandbox. The notebooks are listed in the sidebar.](./images/sandbox-launcher.png)

1. Click the blue "**+**" (New Launcher) button in the top-left corner to open the **Launcher** then click to open the **Terminal**. This is a Linux terminal for your Sandbox environment.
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

1. In the sidebar of the sandbox, click to open your **dev** folder, then open any notebook. For example, click **How_to_guides** then double-click **Analyse_multiple_polygons.ipynb** to open it in a new tab.
1. Edit the notebook using the interactive editor. Learn how to [edit Jupyter Notebooks in the interactive editor](https://docs.dea.ga.gov.au/notebooks/Beginners_guide/01_Jupyter_notebooks/).
1. Switch back to the **Terminal** tab then commit and push the changes to your branch. But first, you will need to configure a git email and name.

    ```bash
    git config --global user.email "you@example.com"  # Change this to your email
    git config --global user.name "Your Name"  # Change this to your name

    git status
    git add --all
    git commit -m "Edited the notebook: Analyse multiple polygons"  # Change this to a relevant commit message
    git push -u origin your-branch  # Change this to a relevant branch name
    ```

    You will then need to enter your Github username and password. If you do not have a Github account, [sign up here](https://github.com/signup).

    <details>
    <summary><strong>Troubleshooting: Permission denied</strong></summary>

    <br />

    If this is your first time contributing to the 'dea-notebooks' repository, you will probably receive the error: `remote: Permission to GeoscienceAustralia/dea-notebooks.git denied`

    To resolve this, an existing member of the 'dea-notebooks' repository will need to send you an invite. They must go to [dea-notebooks](DeaNotebooksRepo) &gt; **Settings** &gt; **Collaborators and Teams** &gt; **Search by username ...** &gt; **Add Collaborator**.
    </details>

    <details>
    <summary><strong>Troubleshooting: Invalid username or password</strong></summary>

    <br />

    You may encounter the following error.

    ```
    remote: Invalid username or password.
    fatal: Authentication failed for 'https://github.com/GeoscienceAustralia/dea-notebooks.git/'
    ```

    If so, [create a personal access token](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line) with the **repo** scope. Save the token to a secure location then retry pushing to the repo except when it asks for your password, enter the token instead. For example ...

    ```bash
    git push -u origin your-branch

    Username: your-username
    Password: 3i4htrou3fgffgyy45tysiduhg6779yho87rtiouhihrego7wery
    ```
    </details>

1. Continue editing the notebooks and pushing your changes to the branch.

    | :warning: Push your changes regularly |
    | :--- |
    | If you don't sign in to your Sandbox for three months, it will be deleted. Therefore, push all changes to prevent them becoming lost. |

1. Once you are ready to publish your changes, create a pull request to merge your branch into the `develop` branch.

    1. Open the [dea-notebooks repository](DeaNotebooksRepo) &gt; click **Pull requests** &gt; click **New pull request**.
    1. Click the second dropdown and select your branch.

        ![On Github, comparing 'your-branch' to the 'develop' branch.](./images/github-compare-branches.png)

    1. Click **Create pull request** then follow the instructions in Github to create the pull request and ensure to complete all [checklist](PrChecklist) items.
    1. Post your pull request to our [Slack channel](https://opendatacube.slack.com/) for feedback.

    <details>
    <summary><strong>Troubleshooting: Can’t automatically merge</strong></summary>

    <br />

    This means that you will need to merge the latest `develop` branch into your branch and resolve any 'merge conflicts'. 

    1. In the Sandbox's Terminal, run the following commands.

        ```bash
        git checkout develop
        git pull origin develop
        git checkout your-branch
        git merge develop
        ```

        You will be prompted to name the merge commit. Accept the default name by pressing `Esc` on your keyboard, then type `:wq` followed by `Enter`. (This prompt uses the Vim editor.)

    1. Resolve any merge conflicts that occur.
    1. Push to your branch.

        ```bash
        git push origin your-branch
        ```

    1. Your pull request should update to say that it is able to be merged.
    </details>

1. A reviewer must review your pull request before approving and merging it. Reviewers can follow this guide to [review pull requests](https://docs.dea.ga.gov.au/notebooks/README/#approving-pull-requests). They must ensure that all the [checklist](PrChecklist) items have been satisfied.
1. After your pull request is merged, please wait some time until your changes display in all new Sandboxes and on the [Notebooks section of the DEA Knowledge Hub](https://docs.dea.ga.gov.au/notebooks/README/).

## Advanced: Using the NCI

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
