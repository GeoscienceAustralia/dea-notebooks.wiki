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

1. If you haven't already, complete the [**Getting started with Git**](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Getting-started-with-Git/) guide to clone the `dea-notebooks` repository into a new folder called `dev`.

1. Click the blue "**+**" (New Launcher) button in the top-left corner to open the **Launcher** then click to open the **Terminal**. This is a Linux terminal for your Sandbox environment.
1. Navigate to the home directory then enter your `dev` folder.

    ```bash
    cd ~
    cd dev
    ```
1. It is good practice to always check what branch you are on and whether you have any unsaved ("unstaged" or "uncommitted") changes:

    ```bash
    git status
    ```

1. If you have not already done so, create a new git branch with a name of your choice. Ideally, choose a short descriptive name that describes your changes (e.g. `update_notebook_x`).

    ```bash
    git checkout -b your-branch develop  # Change this to a relevant branch name
    ```

1. In the sidebar of the sandbox, click to open your **dev** folder, then open any notebook. For example, click **How_to_guides** then double-click **Analyse_multiple_polygons.ipynb** to open it in a new tab.
1. Edit the notebook using the interactive editor. Learn how to [edit Jupyter Notebooks in the interactive editor](https://docs.dea.ga.gov.au/notebooks/Beginners_guide/01_Jupyter_notebooks/).
1. Once your edits are complete, re-run the entire notebook by clicking `Kernel > Restart Kernel and Run All Cells`.
1. Switch back to the **Terminal** tab then "commit" and "push" the changes to your branch up to the Github website. But first, you will need to configure a git email and name.

    ```bash
    git config --global user.email "you@example.com"  # Change this to your email
    git config --global user.name "Your Name"  # Change this to your name

    git status
    git add --all
    git commit -m "Edited the notebook: Analyse multiple polygons"  # Change this to a short but descriptive commit message
    git push -u origin your-branch  # Change this to your branch name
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

1. A reviewer must review your pull request before approving and merging it. Reviewers can follow this guide to [review pull requests](https://docs.dea.ga.gov.au/notebooks/README/#approving-pull-requests). They must ensure that all the [checklist](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop/.github/PULL_REQUEST_TEMPLATE.md) items have been satisfied.
1. After your pull request is merged, please wait some time until your changes display in all new Sandboxes and on the [Notebooks section of the DEA Knowledge Hub](https://docs.dea.ga.gov.au/notebooks/README/).
