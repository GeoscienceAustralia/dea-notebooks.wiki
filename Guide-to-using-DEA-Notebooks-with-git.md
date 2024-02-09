Please see the guide: [Edit a DEA Notebook](/GeoscienceAustralia/dea-notebooks/wiki/Edit-a-DEA-Notebook)

<!-- To be able to write your own analyses and contribute back to the `dea-notebooks` repository, follow this guide to get started with `git`, a version-control software designed to help track changes to files and collaborate with multiple users on a project. Using `git` is the recommended workflow for working with `dea-notebooks` as it makes it easy to stay up to date with the latest versions of functions and code, and makes it impossible to lose your work. -->
<!--  -->
<!-- The guide is currently split into two sections: -->
<!--  -->
<!-- 1. [Guide to using Git on the DEA Sandbox](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-git#guide-to-using-git-on-the-dea-sandbox) -->
<!-- 2. [Additional tips for using Git on the NCI](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-git#guide-to-using-git-on-the-nci) -->
<!--  -->
<!-- > Note: Alternatively, the Github website can be used to upload and modify the DEA Notebooks repository directly. This can be a simple way to get started with git (see the [Guide to using DEA Notebooks with the Github website](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-the-Github-website) here). -->
<!--  -->
<!-- *** -->
<!--  -->
<!-- # Guide to using Git on the DEA Sandbox -->
<!--  -->
<!-- ## Setup -->
<!-- On launch, the sandbox is pre-populated with notebooks from the `stable` branch of the `dea-notebooks` repository. -->
<!-- However, for development and review, you'll need your own copy of the `dea-notebooks` repository that won't be overwritten by the Sandbox's launch behavior.  -->
<!--  -->
<!-- > **Warning:** If you do not create a new copy of the `dea-notebooks` repository, any changes you make to notebooks or code will be lost each time you launch the Sandbox. -->
<!--  -->
<!-- To get your own copy of the repository: -->
<!-- 1. Open a terminal from the JupyterLab Launcher (click the "+" New Launcher button on the top-left of JupyterLab, then click "Other > Terminal") -->
<!-- 2. Make a new directory to work in by typing: -->
<!--  -->
<!--     `mkdir dev` -->
<!--  -->
<!-- 3. You should see the `dev` directory appear in the file structure. Enter the new directory by typing: -->
<!--  -->
<!--     `cd dev` -->
<!--  -->
<!-- 4. Clone the notebooks repository by typing: -->
<!--  -->
<!--     `git clone https://github.com/GeoscienceAustralia/dea-notebooks.git` -->
<!--  -->
<!--  -->
<!-- 5. Enter the notebooks directory by typing: -->
<!--  -->
<!--     `cd dea-notebooks` -->
<!--  -->
<!-- ## Getting latest updates -->
<!--  -->
<!-- If you just cloned the repository, you should have an up-to-date set of notebooks.  -->
<!-- However, it is worth using `git pull` regularly to keep your repository up to date. -->
<!--  -->
<!-- First we check out the `develop` branch (the default branch for recent updates to the repository), then pull in any recent changes: -->
<!--  -->
<!-- ``` -->
<!-- git checkout develop -->
<!-- git pull -->
<!-- ``` -->
<!--  -->
<!-- ## Starting a new branch -->
<!-- 1. Start a new branch (using `develop` as the base) by typing the command below (replace `branch_to_work_on` with a name of your choice) -->
<!--  -->
<!--     `git checkout -b branch_to_work_on develop` -->
<!--  -->
<!-- ## Committing changes and pushing to GitHub -->
<!-- 1. See which files you've changed by typing: -->
<!--  -->
<!--     `git status` -->
<!--  -->
<!-- 2. See the changes to notebooks by clicking the `git` extension button in the notebook -->
<!-- 3. Add the files you want to commit by typing `git add` followed by the filenames you want to add or `--all` to add everything -->
<!-- 4. Commit the files with a message by typing: -->
<!--  -->
<!--     `git commit -m "Simple commit message"` -->
<!--  -->
<!-- > **warning:** The following message will be shown for the first time `git commit` is run. -->
<!-- ``` -->
<!-- Author identity unknown -->
<!--  -->
<!-- *** Please tell me who you are. -->
<!--  -->
<!-- Run -->
<!--  -->
<!--   git config --global user.email "you@example.com" -->
<!--   git config --global user.name "Your Name" -->
<!--  -->
<!-- to set your account's default identity. -->
<!-- Omit --global to set the identity only in this repository. -->
<!--  -->
<!-- fatal: unable to auto-detect email address (got 'jovyan@jupyter-pin-2ejin-40ga-2egov-2eau.(none)')` -->
<!-- ``` -->
<!--  -->
<!-- 4a. Run the following command with your details. -->
<!--   -->
<!-- ``` -->
<!--    git config --global user.email "you@example.com" -->
<!--    git config --global user.name "Your Name" -->
<!-- ``` -->
<!--  -->
<!-- 5. Push your changes by typing `git push` -->
<!--     * If this is the first push from this branch, you'll need to type: -->
<!--  -->
<!--     `git push --set-upstream origin branch_to_work_on` -->
<!--  -->
<!-- 6. Enter your Github username and password to complete the push. If you do not have a Github account, [create one here](https://github.com/join). -->
<!--  -->
<!-- > **Troubleshooting:** If this is your first time using `dea-notebooks`, you will probably receive a `remote: Permission to GeoscienceAustralia/dea-notebooks.git denied` error. To resolve this, an existing member of `dea-notebooks` will need to invite you to the repository (`Settings > Collaborators and Teams > Search by username, full name or email address > Add Collaborator`) -->
<!--  -->
<!-- > **Troubleshooting:** If you get the error message: `remote: Invalid username or password. -->
<!-- fatal: Authentication failed for 'https://github.com/GeoscienceAustralia/dea-notebooks.git/'`, follow the guide to [creating a personal access token here](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line) (**only the "repo" tickbox/scope needs to be selected** in order to push to `dea-notebooks`).  Once you have generated a token (a string of letters and numbers), save the token in a safe location (if you lose this you can regenerate it again). Now you can `git push` and when git asks for your user name and password in the sandbox, enter your GitHub username e.g. `BexDunn` and instead of entering your GitHub password, enter your token string e.g. `3i4htrou3fgffgyy45tysiduhg6779yho87rtiouhihrego7wery`: -->
<!--  -->
<!-- ``` -->
<!-- git push -->
<!-- Username: your_username -->
<!-- Password: your_token -->
<!-- ``` -->
<!--  -->
<!--  -->
<!-- ## Creating a pull request to add content to `develop` -->
<!--  -->
<!-- Work can be added to the `develop` branch using a "pull request". A pull request will take all changes made to a branch and merge this into another branch (typically, `develop`). Because we don't always want all changes on a branch to be merged in, we need to first create a temporary pull request branch containing only the changes we want. -->
<!--  -->
<!-- ### Creating a temporary pull request branch containing new work -->
<!--  -->
<!-- 1. Avoid merge conflicts later on by getting the latest version of the `develop` branch: -->
<!--  -->
<!--     ``` -->
<!--     git checkout develop -->
<!--     git pull -->
<!--     ``` -->
<!--  -->
<!-- 2. Create a new temporary branch that is an exact copy of `develop`. This is where the files you want to publish will be placed (change `temp_branch_name` to a simple name of your choice that describes the changes you are making): -->
<!--  -->
<!--     `git checkout -b temp_branch_name develop`  -->
<!--  -->
<!-- 3. Copy the files (e.g. `Scripts/dea_datahandling.py`) you want to publish from your main branch (e.g. `branch_to_work_on` that we created above) to this new temporary branch: -->
<!--  -->
<!--     `git checkout branch_to_work_on -- Scripts/dea_datahandling.py`  -->
<!--  -->
<!-- 4. The new file (e.g. `Scripts/dea_datahandling.py`) will be added to the staging area of temp_branch_name, check using: -->
<!--  -->
<!--     `git status` -->
<!--  -->
<!-- 5. Commit the new file using: -->
<!--  -->
<!--     `git commit -m 'your_message'`  -->
<!--  -->
<!-- 6. Push the temporary branch up to Github so we can create a pull request: -->
<!--  -->
<!--     `git push --set-upstream origin temp_branch_name` -->
<!--  -->
<!-- ### Creating a pull request on Github -->
<!--  -->
<!-- 1. When you’ve pushed your changes and are ready for feedback, visit the pull requests page on the DEA Notebooks repository:  -->
<!--  -->
<!--     https://github.com/GeoscienceAustralia/dea-notebooks/pulls -->
<!--  -->
<!-- 2. The name of the temporary branch you just pushed should appear in yellow. Click the green "Compare and make pull request" button to the right. -->
<!-- 3. This will take you to the 'Open pull request' page. -->
<!-- 4. Add a description of your changes, and select people you’d like to review it -->
<!-- 5. [Post it in Slack and ask for feedback](https://opendatacube.slack.com/) -->
<!--  -->
<!-- ## Contributing to someone else's pull request -->
<!--  -->
<!-- 1. To make changes/updates/edits to someone else's pull request, first check out the branch you want to edit (e.g. `pull_request_branch`): -->
<!--  -->
<!--     `git checkout --track origin/pull_request_branch` -->
<!--  -->
<!-- 2. Commit and push any changes you make, which will become part of the open pull request -->
<!--  -->
<!-- ## Reviewing and approving a pull request -->
<!-- You will need to review the code before you can approve the request. Ensure that all relevant items in the pull request [checklist](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop/.github/PULL_REQUEST_TEMPLATE.md) have been ticked off and incorporated into the notebook. A more detailed description on approving pull requests for DEA notebooks can be found [here](https://docs.dea.ga.gov.au/notebooks/README.html#approving-pull-requests).  -->
<!--  -->
<!-- A general guide on reviewing proposed changes in a pull request can also be found [here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request?tool=webui) -->
<!--  -->
<!-- ## Staying up-to-date -->
<!-- * You can update your branch by checking it out, then typing `git pull` -->
<!--     * You should regularly do this for the `develop` branch -->
<!-- * To get the latest updates from the `develop` branch back into your own branch, follow the steps below (this can also be useful to check for conflicts between your branch and `develop`): -->
<!--  -->
<!--     ``` -->
<!--     git checkout develop -->
<!--     git pull -->
<!--     git checkout branch_to_work_on -->
<!--     git merge develop -->
<!--     ``` -->
<!--  -->
<!-- * When the text message pops up to give the merge commit a name, it will be in the Vi editor. To accept the default message, hit `Esc` on your keyboard, followed by `:wq` -->
<!--  -->
<!--  -->
<!-- # Guide to using Git on the NCI -->
<!--  -->
<!-- The above instructions should work for setting up Git on both the DEA Sandbox and the NCI (via the Virtual Desktop Infrastructure or VDI). However, there are some important things to keep in mind: -->
<!--  -->
<!-- * To get started with `dea-notebooks` using git on the NCI, the first step is to clone this repository to a suitable location. This will most likely be a location you can access on the VDI, so you can easily work with your notebooks. Note that this repo is likely to become quite large, so make sure you have enough space in the location you clone the repository to (i.e. probably not your home directory, but a directory on `/g/data/` should be perfect).  -->
<!-- * If you haven't used Git on the VDI before, you will need to set up some SSH keys before you will be able to clone the repository. To set up the SSH keys, follow the instructions [here](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) to generate an ssh key pair in your home directory on the vdi. You will need to generate the key, register it with your `ssh` agent, and then [add the newly generated id_rsa.pub public key to your GitHub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/).  -->
<!--  -->
<!-- > **Troubleshooting:** Some VDI users have encountered an issue with the Firefox browser freezing with an `A webpage is slowing down your browser` error when attempting to launch JupyterLab. This seems to occur when there is a large Git repository (e.g. DEA Notebooks) in JupyterLab's working directory that causes issues with the `jupyterlab_git` extension. A workaround for this issue is to disable this extension: to do this, right click on the "Digital Earth Australia" icon on your desktop, click "Properties", and replace the text in "Command:" with the following: -->
<!-- ``` -->
<!-- bash -c "module use /g/data/v10/public/modules/modulefiles && module load dea && module load otps && module load ffmpeg && jupyter serverextension disable jupyterlab_git && jupyter lab --notebook-dir=~ --NotebookApp.default_url=lab/tree/dea-notebooks" -->
<!-- ``` -->
<!-- > Alternatively, run the following line before launching JupyterLab (e.g. in a shell script or on the command line): -->
<!-- ``` -->
<!-- jupyter serverextension disable jupyterlab_git -->
<!-- ``` -->
<!-- > **Troubleshooting:** Some VDI users have experienced errors after the new VDI release on 26/10/2020. Check out the [VDI FAQ](https://opus.nci.org.au/display/Help/4.+VDI+FAQ) for help on this issue -->
