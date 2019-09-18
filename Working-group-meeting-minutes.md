## Minutes 15/08/2019

* Strong agreement that we need a better focus on introductory/beginner level notebooks
  * To work with the GA Learning Centre and a grad rotation to assist building these tutorial-style notebooks in conjunction with FrontierSI
  * May require a grad proposal soon (for Rotation 3 2019)?
* Support for structure starting with basic/simple and increasing in complexity
  * Exact structure to be worked out over next fortnight
  * Belle putting a draft together in Google Doc, will combine with existing Google Sheets
* Getting Sandbox and NCI environments synchronised is likely to be harder than it sounds
  * Should identify any differences in installed libraries and push for them to be installed, while being conscious that this may be a time consuming process that may conflict with existing work
  * Encourage a shift to Conda on the Sandbox to make this easier?
  * In the interim, clearly mark updated notebooks with the environments they work in if they only work in one (including datacube version info)
  * Should prioritise making beginner notebooks work on both environments for ease of use
* Priorities for next meeting:
  * Bring ideas for what we want included in a template notebook (e.g. formatting, style guide etc) to discuss next meeting (add ideas to Google Sheets)
  * Bring ideas on proposed repository structure (add ideas to Google Sheets)
  * Bring ideas for a “wish list” of notebooks we would want included in the updated repo (e.g. a geomedian notebook etc)
  * Need to set up development branch on Github repo
  * Finish testing notebooks, including FrontierSI notebooks for NCI compliance
  * Move meeting to 10:30am on Thursday

The Google sheets page is here (If people find it super annoying, we can easily move everything except the notebooks stocktake to a Doc instead)
https://docs.google.com/spreadsheets/d/1p9jq-FNJx9X1ovX7W7JdViBpk1lTvy1pkI_yDWJMmEY/edit#gid=0 


## Notes from Erin Telfer regarding ANU

I just met with Pablo from ANU about the DEA/NCI training.

I showed Pablo the DEA-repo (which the group within ANU were already aware of) and the FrontierSI portal and then I told him about the sandbox/cloud cube. A couple of notes:

1) They are in the process of planning a two day training course where they teach VDI/NCI access, basic python/Jupyter/matplotlib, DEA API basics, how to use DEA data, and then case studies. They plan to have material ready towards the end of September. There are still some details that we are working out around students and the timing of when the first training sessions will be held.

2) ANU are pretty happy to work at standardising material so that the three resources (DEA-repo, FrontierSI , and ANU) are similar. I showed Pablo some of the notebooks and he is happy to base his material on our workflows, and then update stuff at a later point once we have updated/standardised.

3) They are happy to record a training session and then put it on Youtube. Pablo did say that they would like to run a couple of sessions to polish the material before they record it, so they are expecting this to occur later within the year.

4) We discussed linking our websites together so that users can access information about using DEA on NCI or sandbox platforms. Pablo is happy to mention the sandbox and link to the portal from within the github/read the docs page and for Frontier to link to their github/read the docs page. He's also happy to discuss ways that we can work together to make accessing the DEA more efficient. (edited)

## Minutes: 22/08/2019

Today’s meeting revealed some important resources that should be used as part of the notebooks refresh process as well as identifying a number of key issues that require further discussion in the coming weeks.
Notes from today’s meeting:

*  Scoping the refresh project
    *  It was agreed that geoscienceaustralia.github.io/digitalearthau has become an unofficial landing page when searching for DEA online.
        * This material is generated from the DEA-notebooks and the Dev Team (confirm)
        * The Introduction page requires updating including revising the language used and linking to existing products (www.ga.gov.au/dea/products) using thumbnail images
        * Damian suggested redirection to docs.dea.ga.gov.au
    * Need to better scope the refresh project to clearly identify the current purpose of the dea-notebooks and who these resources are targeted to. For discussion at next weeks meeting.
*  Regarding the template:
    * PEP8 agreed to be used as the official python writing style guide during notebook refresh. Extensions are available in Jupyter Notebook (not sure about Jupyter Lab) that enable quick style editing for code snippets.
    * All code, where possible, should be in the style of the ODC API (datacube-core.readthedocs.io)
    * Need to identify supplemental areas (such as deadatahandling) where consistency is required from a style perspective. Frequently used scripts/modules should be considered for addition to the DEA API
    * Recommendation: include a self-review checklist at the bottom of the template
    * Two styles of template discussed. No concensus reached
        * Develop a comprehensive template that includes style and best-practice code snippets
        * Develop a simpler template that includes mandatory style guide elements and a supporting guide/template with best practice but optional elements/code snippets
*  Regarding the revised directory structure:
    * Beginners section could have a primary codeless notebook that directs users to supporting information e.g. DEA user guide, ODC API, DEA products page, national map, stack exchange, slack etc
    * CEOS maintains a git repository with some excellent training material that could be referred to from our beginners section
* For the next meeting:
    * Discussion regarding scope development of the notebook refresh project
    * Claire P to draft a directory structure from google sheets notes and existing notebooks for discussion

## Agenda: 29/08/2019

* Settle on a directory structure
* Notebook Template https://github.com/GeoscienceAustralia/dea-notebooks/blob/robbibt/DEA-notebooks_template.ipynb
    * Anything missing?
    * Standard code snippets	
    * Where? In the same notebook or somewhere else?
    * What? Load, plotting, masking…
    * Who?

* Review work required for changing the docs and discuss current process for contributing
    * Have revised the connect section to mention sandbox and NCI (https://github.com/GeoscienceAustralia/digitalearthau/pull/236)
    * Need:
        * Revised introduction
        * Revised NCI instructions
        * Revised Jupyter notebook guide
        * Revised data guide/data notebooks
    * Also need to define review process for changing this content (can be done offline)

* PEP8 linter on Sandbox? https://github.com/mlshapiro/jupyterlab-flake8

* Possible action: all to list key simple steps that they regularly use. E.g. load data, concatenate, apply a mask, subset data, groupby, different aspects of plotting. Idea would be to potentially make something like a gallery page (http://xarray.pydata.org/en/stable/auto_gallery/index.html)




