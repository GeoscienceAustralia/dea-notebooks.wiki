If you're developing notebooks for `dea-notebooks`, or reviewing someone's work there, it's useful to work with git to track and push changes. 
This guide covers how to get set up, along with how to use git for development and review.

The guide is currently split into two sections (these will be eventually streamlined into a single guide):

1. [Guide to using Git on the DEA Sandbox](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-git#guide-to-using-git-on-the-dea-sandbox)
2. [Guide to using Git on the NCI](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Guide-to-using-DEA-Notebooks-with-git#guide-to-using-git-on-the-nci)

***

# Guide to using Git on the DEA Sandbox

## Setup
On launch, the sandbox is pre-populated with notebooks from the `dea-notebooks` repo.
Specifically, with copies of the notebooks in the `DEA_Sandbox` folder on the master branch.
However, for development and review, you'll need your own copy of the `dea-notebooks` repo that won't be overwritten by the sandbox's launch behavior.

To get your own copy of the repository:
1. Open a terminal from the JupyterLab Launcher (click the "+" New Launcher button on the top-left of JupyterLab, then click "Other > Terminal")
2. Make a new directory to work in by typing:

    `mkdir dev`

3. You should see the `dev` directory appear in the file structure. Enter the new directory by typing:

    `cd dev`

4. Clone the notebooks repository by typing:

    `git clone --depth 1 https://github.com/GeoscienceAustralia/dea-notebooks.git`


5. Enter the notebooks directory by typing:

    `cd dea-notebooks`


## Starting a new branch
1. Start a new branch (using `develop` as the base) by typing the command below (replace `branch_to_work_on` with a name of your choice)

    `git checkout -b branch_to_work_on develop`

## Committing changes and pushing to GitHub
1. See which files you've changed by typing:

    `git status`

2. See the changes to notebooks by clicking the `git` extension button in the notebook
3. Add the files you want to commit by typing `git add` followed by the filenames you want to add or `--all` to add everything
4. Commit the files with a message by typing:

    `git commit -m "Simple commit message"`

5. Push your changes by typing `git push`
    * If this is the first push from this branch, you'll need to type:

    `git push --set-upstream origin branch_to_work_on`

6. Enter your username and password to complete the push.

> If this is your first time using `dea-notebooks`, you will probably receive a `remote: Permission to GeoscienceAustralia/dea-notebooks.git denied` error. To resolve this, an existing member of `dea-notebooks` will need to invite you to the repository (`Settings > Collaborators and Teams > Search by username, full name or email address > Add Collaborator`)

## Creating a pull request to add content to `develop`

Work can be added to the `develop` branch using a "pull request". A pull request will take all changes made to a branch and merge this into another branch (typically, `develop`). Because we don't always want all changes on a branch to be merged in, we need to first create a temporary pull request branch containing only the changes we want.

### Creating a temporary pull request branch

1. Avoid merge conflicts later on by getting the latest version of the `develop` branch:

    `git checkout develop`
    `git pull`

4. Create a new temporary branch where the files you want to publish will be placed (change `temp_branch_name` to a name of your choice that describes the changes you are making):

    `git checkout -b temp_branch_name develop` 

6. Copy the files (e.g. `Scripts/dea_datahandling.py`) you want to publish from your main branch (e.g. `branch_to_work_on` that we created above) to this new temporary branch:

    `git checkout branch_to_work_on -- Scripts/dea_datahandling.py` 

7. Push the temporary branch up to Github so we can create a pull request:

    `git push`

### Creating a pull request on Github

1. When you’ve pushed your changes and are ready for feedback, visit the pull requests page on the DEA Notebooks repository: 

    https://github.com/GeoscienceAustralia/dea-notebooks/pulls

2. The name of the temporary branch you just pushed should appear in yellow. Click the green "Compare and make pull request" button to the right.
3. This will take you to the 'Open pull request' page.
4. Add a description of your changes, and select people you’d like to review it
5. Post it in Slack and ask for feedback

## Contributing to someone else's pull request

1. To make changes/updates/edits to someone else's pull request, first check out the branch you want to edit (e.g. `pull_request_branch`):

    `git checkout --track origin/pull_request_branch`

2. Commit and push any changes you make, which will become part of the open pull request

## Staying up-to-date
* You should regularly run `git fetch` to check if your branch is behind what's on GitHub
    * You can update your branch by checking it out, then typing `git pull`
    * You should regularly do this for the `develop` branch
* If you're planning to perform a pull request, update the branch you want to merge to, and then merge it into your own branch to check for conflicts, for example:

    `git checkout develop`

    `git pull`

    `git checkout branch_to_work_on`

    `git merge develop`

* When the text message pops up to give the commit a name, it will be in the Vi editor. To accept the default message, hit `Esc` on your keyboard, followed by `:wq`


# Guide to using Git on the NCI

To get started with `dea-notebooks` using command line git on the NCI, the first step is to clone this repository to a suitable location. This will most likely be a location you can access on the VDI, so you can easily work with your notebooks. Note that this repo is likely to become quite large, so make sure you have enough space in the location you clone the repository to (i.e. probably not your home directory, but your directory on `/g/data` should be perfect). 

## To clone the repo (on the VDI):
You need to have a GitHub account in order to clone the dea-notebooks repository. If you do not have one, you can sign up [here](https://github.com). If you haven't used GitHub on the VDI before, you will need to set up some SSH keys before you will be able to clone the repository. To set up the SSH keys, follow the instructions [here] (https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) to generate an ssh key pair in your home directory on the vdi. You will need to generate the key, register it with your ssh agent, and then [add the newly generated id_rsa.pub public key to your GitHub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/). Once you have added the public key to your GitHub account you might need to message @robbibt, @BexDunn or another repository collaborator to give you permissions to this repository. You can message on slack as well if you are having trouble cloning the repository and your error sounds like `Permission denied (publickey).`.

Once you have set up GitHub on the VDI, follow these steps:

* Navigate to the directory you want the repository to sit using a Terminal window (`cd <directory>`)

* Type `git clone git@github.com:GeoscienceAustralia/dea-notebooks.git`

* A new folder called `dea-notebooks` will be created, which is a copy of the code repo

* `cd dea-notebooks`

* Use the command `git status` (at any time) to check which branch you are on and any changes you have made. You should see that you are automatically on the `master` branch. This is the published branched of the repository. 

* to update your local copy of the `master` branch to match the remote copy of the master branch, type `git pull origin master`. This says 'pull the master branch changes to the origin, where the origin is where you are now, the local copy of the master branch'.

* To create your own branch, type `git checkout -b <yourname>` (where `<yourname>` will be the name of the new branch). Please note that wherever the branch is created from will be the 'base' branch for your new branch, _at that point in time_ , so if you create from master you will get all the nice master notebooks to start with. Git won't automatically update your branch for you, so any changes to the remote copy of master that happen after you create your branch you will need to merge in later.  

* You will automatically be changed to your new branch (you can use `git status` to check this). Any changes you make here will not affect the other branches of the repository. 

## Setting up your own version of the repo

You will notice that your branch of the repo contains a copy of everything in the master branch. This may not be what you actually want. You can feel free to delete everything that is automatically put in your own branch, and start from scratch with your own directory structures. 

**Note**: Make sure you are on your own branch *before* deleting everything. You can check this with `git status`. If you happen to delete everything from the master branch, it can be restored (that's the wonder of version control), but try to avoid this in the first place.

To delete folders (or files) in a `git` managed repository, use `git rm <file>`. This tells `git` you are deleting a file from the tracked repository, which makes things a lot cleaner when you go to commit those changes later on. If you would like to delete a whole directory, you need to add the `-r` (recursive) flag to the command; `git rm -r Getting_started`. 

## Committing and pushing changes to your personal branch on the online repository

The new branch you have created exists in your local version of the repository, but you won't yet see it on Github because the website doesn't know about your new branch yet. To do this, you will need to commit and then "push" your changes. If you now type `git status` you will see two groups of files; those `git` is tracking and has noticed have changed since the last commit, and those `git` is not tracking. 

To add the new files and folders you have created to the `git` tracked repo, type `git add <file or folder>`. Go through all the folders you would like `git` to track and `git add` them. Once you are ready to commit your changes, type `git commit -m "this is a short description of the changes you have made"`. 

Even though you will probably be the only person working on your personal branch, it is good practice to type `git pull` prior to pushing your commit. This will make sure you have the latest version of the repository, and will hopefully avoid any potential merge conflicts when you go to push. 

Assuming `git pull` didn't throw up any errors, you can now push your commit. To do this, type `git push -u origin <your branch name>`. `git` will now connect to the remote repository and add your commit to the Github repo. You should now be able to see your new branch on the online dea-notebooks repo. The `-u` switch will set up your branch to properly track the remote branch of the same name. If you do a `git pull` and get a message that says `you have not told me which branch to merge with`, this is because the local and remote repos were not set up to talk to each other properly. Easy fix! Type `git branch --set-upstream <branch> origin/<branch>`. `git` should now be happy.

## Publishing changes to the master branch using a pull request

The master branch of `dea-notebooks` is where notebooks go that you are ready to share and publish. Note that even once the notebooks are published, you can still edit and update them - this does not close them off to you for further work. 

Protection measures put in place within the `dea-notebooks` repo mean that you cannot simply `push` to the master branch. All code that you would like to publish on the `master` branch needs to go through a review process, which is done using a `pull` request. 

The process for completing a `pull` request may seem complicated, so if you are unsure feel free to grab someone to walk you through it the first time. You will need to commit all the changes you have made to your local branch before following these steps. 

1. Open a terminal window, and navigate to the `dea-notebooks` folder (e.g. `cd dea-notebooks`)

2. `git checkout master`

3. `git pull` (this will avoid merge conflicts later on by getting the latest version of the master branch)

4. Create a new temporary branch where the files you want to publish will be placed

5. `git checkout -b <tempbranchname>` - you can name the temp branch anything, but please include your name somewhere 

6. Now you need to move the files you want to publish from your branch to this new temporary branch

7. `git checkout <yourbranchname> -- <fileyouwanttopublish>` This command will grab the file from your branch, and move it to this temp branch

8. Repeat this for all the files you want to publish. You may need to move files around so that they sit in one of the default  directories (e.g. `Frequently_used_code`, `Real_world_examples`) designated in the master branch. You can just use the file browser to do this, or use `mv <oldlocation> <newlocation>` from the command line

9. `git status`. You should see that you are on the temp branch, and the files you have moved across are listed in red as untracked. Double check that these files are in one of the default `dea-notebook` directories, and not in a folder of your own naming.

10. `git add <file>`. Repeat this for every file that you want to publish. **Make sure to add the `README.rst` files you have updated as well!** (see the `Updating the .rst file to point to your new files`_ section above)! If you do a `git status` here, you should now see the list of files in green ready to be committed.

11. `git commit -m "Short explanation of the files being added"`

12. `git push origin <tempbranchname>`. This will push the new branch, with the files to be published, to the remote repo. You can jump on the website and see your latest push show up on the repo in a light yellow banner below the solid red line.

13. Click on `Compare & pull request` to set up your pull request

14. The `Open a pull request` page will show the `base` as `master` and the `compare` as your temp branch. If you did `git pull` at step three, this should mean that there are no conflicts, and you can automatically merge (hopefully).

15. Make sure you have addressed each of the checklist items in the pull request. Add a comment to the pull request, and click `Create pull request`.

## Revising a pull request

If your reviewer suggests you make changes to code you submitted as a `pull request`, it's easy to fix things up. Simply update your code on the same temporary branch you submitted the `pull request` from, commit the changes (`git commit -m "Short explanation"`), push them back up to the remote repo (`git push origin <tempbranchname>`), and the new commit will automatically appear in the same `pull request` ready to be accepted!

## Cleaning up your own repo

You will receive an email to the address your Github account is registered with to let you know when your pull request has been approved, and then merged. Although the temp branch was deleted from the Github website (the remote repo), you will still have a local copy of this branch that you will want to remove. 

`git branch` will show you all the branches your local repo is tracking. If there are staging branches you would like to clean up, use `git branch -D <branchtobedeleted>`. This will stop you accumulating useless branches in your local `git` repo.