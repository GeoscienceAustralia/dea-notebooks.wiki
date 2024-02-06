This guide will walk you through the recommended way for editing a DEA Notebook and contributing to the [dea-notebooks](https://github.com/GeoscienceAustralia/dea-notebooks) repository. It involves editing the content within the Sandbox which is an interactive online workspace where you can edit and run Jupyter Notebooks. You will edit the content on your own git branch then create a pull request. This entire process can be done in your web browser without installing anything to your computer.

1. Log in or sign up to the [DEA Sandbox](https://app.sandbox.dea.ga.gov.au/).

    The sandbox will contain the Notebooks from the `stable` branch of the `dea-notebooks` repository.

    **Warning:** Don't edit these Notebooks because your changes will not be saved!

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
    git checkout -b your-branch
    ```

1. In the sidebar of the sandbox, click to open your **dev** folder, then open any notebook. For example, click **How_to_guides** then double-click **Analyse_multiple_polygons.ipynb** to open it in a new tab.
1. Edit the notebook using this interactive editor. (Learn more about [editing Jupyter Notebooks](https://docs.dea.ga.gov.au/notebooks/Beginners_guide/01_Jupyter_notebooks/).)
1. Switch back to the **Terminal** tab then commit and push the changes to your branch. But first, you will need to configure a git email and name.

    ```bash
    git config --global user.email "you@example.com"
    git config --global user.name "Your Name"

    git status
    git add --all
    git commit -m "Edited the notebook: Analyse multiple polygons"
    git push -u origin your-branch
    ```

    You will then need to enter your Github username and password. If you do not have a Github account, [sign up here](https://github.com/signup).

    <details>
    <summary>**Troubleshooting: Permission denied**</summary>

    If this is your first time contributing to the 'dea-notebooks' repository, you will probably receive the error: `remote: Permission to GeoscienceAustralia/dea-notebooks.git denied`

    To resolve this, an existing member of the 'dea-notebooks' repository will need to send you an invite. They must go to [dea-notebooks](https://github.com/GeoscienceAustralia/dea-notebooks) &gt; **Settings** &gt; **Collaborators and Teams** &gt; **Search by username ...** &gt; **Add Collaborator**.
    </details>

    <details>
    <summary>**Troubleshooting: Invalid username or password**</summary>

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
1. Once you are ready to publish your changes, create a pull request of your branch into the `develop` branch.

    1. Open the [dea-notebooks repository](https://github.com/GeoscienceAustralia/dea-notebooks) &gt; click **Pull requests** &gt; click **New pull request**.
    1. Click the second dropdown and select your branch.

    ![On Github, comparing 'your-branch' to the 'develop' branch.](./images/github-compare-branches.png)

    1. Click **Create pull request** then follow the instructions inside Github to create the pull request.
    1. Post your pull request to our [Slack channel](https://opendatacube.slack.com/) for feedback.

    <details>
    <summary>**Troubleshooting: Can’t automatically merge**</summary>

    This means that you will need to update your branch with the latest changes from the `develop` branch before you merge into it. In the Sandbox's Terminal, run the following commands.

    ```bash
    git checkout develop
    git pull
    git checkout your-branch
    git merge develop
    ```

    Then, resolve any merge conflicts that occur. Then, ...

    ```bash
    git push
    ```

    Then, your pull request should update to say that it is able to be merged.
    </details>

After your pull request is reviewed and merged, please wait some time until it is included in the `stable` branch of the repository.
