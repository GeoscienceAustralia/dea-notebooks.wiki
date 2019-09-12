Given that we’ll be making a lot of independent notebooks, it would be great to have a consistent branching process so that it’s easy to contribute to each-other’s notebooks and review them.

When starting a new notebook, the following workflow is recommended
1. Checkout a new branch for your notebook using `git checkout -b notebook-notebookname develop`
     - Including `develop` means that you’ll checkout the right directory structure
     - Replace `notebookname` with a simple unique name for the notebook you’re working on. The `notebook-` preface will help people find branches where we’re making new notebooks for the overhaul
2. Do your work, regularly committing to the `notebook-notebookname` branch
3. When you’re ready for feedback, raise a draft PR
     - Make sure you set it to merge from `notebook-notebookname` to `develop` (rather than `master`)
     - Select people you’d like to review it
     - Post it in slack and ask for feedback
4. Contribute to someone’s draft PR
     - Checkout the notebook-name branch you want to review or contribute to using git fetch and then `git checkout --track origin/notebook-notebookname`
     - Commit and push any changes you make, which will become part of the open draft PR
5. Once you’re ready to merge, change from draft PR to full PR and either merge, or ask a reviewer to do a final check before merging.
6. Delete the branch (or keep it around if you/others intend to do more work on this notebook!)

