Hi everyone! 


So we're now pretty confident that the merges on dea-notebooks have worked correctly, so if you've been waiting for a good moment to swap your branches over to the new directory structure and notebooks, this is probably it! To merge the new content into your branch, you can use the following steps:

* `git checkout master`
* `git pull`
* `git checkout yourbranch`
* `git merge master`

Once you've done these steps, it's very likely you'll get a bunch of errors like this: 


`Auto-merging Beginners_guide/05_Plotting.ipynb`


`CONFLICT (content): Merge conflict in Beginners_guide/05_Plotting.ipynb`


Once you do, you can run `git status` to inspect them:


`You have unmerged paths.`


 `(fix conflicts and run "git commit")`


 `(use "git merge --abort" to abort the merge)`


`Changes to be committed:`


       `modified:   Beginners_guide/05_Plotting.ipynb`


       `new file:   Beginners_guide/06_Basic_analysis.ipynb`


`Unmerged paths:`


 `(use "git add/rm <file>..." as appropriate to mark resolution)`


       `both modified:   Beginners_guide/01_Jupyter_notebooks.ipynb`


       `both modified:   Beginners_guide/02_DEA.ipynb`


       `both modified:   Beginners_guide/03_Products_and_measurements.ipynb`


All of the files listed under Unmerged paths are files with conflicts that you need to resolve. It's then time to go through each file one-by-one and decide how you want to resolve the merges. Unless you've made local changes to files that you want to keep, you can do the following to simply take the latest version of the file from the master branch:
`git checkout --theirs -- Beginners_guide/03_Products_and_measurements.ipynb`


`git add Beginners_guide/03_Products_and_measurements.ipynb`


Once there's nothing left under Unmerged paths, commit your changes (`git commit -m 'Merged master into branch'`) and you should be done!
As often with git, things may not end up being as simple in reality, so please post in the #dea-beginners slack channel or let either @robbibt or @caitlinadams know if something something breaks and we can try and work through it!   

