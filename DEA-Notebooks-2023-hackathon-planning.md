# DEA Hackathon Planning

11:30am - Intro from someone

11:40-12:00pm - Demo of DEA Notebooks repo and project board from Robbi

12:00-12:30pm - Open explore of the repo and fill out https://github.com/orgs/GeoscienceAustralia/projects/4/views/1
## 
12:30pm - Lunch - Thinking about ideas to work on 

1:00pmish - Work on ideas



## DEA notebooks purposes:

- Training new users
- Providing code samples for experienced users
- Providing case studies for how DEA can help answer questions
- Serving a whole range of users
- Resources for education
- Providing documentation in conjunction with dea-docs & backend code for dea-docs
- Quick answers for skilled stakeholders
- Integration testing for DEA Sandbox

## DEA notebooks Hackathon purposes:

- Goal: expanding contributors,
- Upskilling people
- Making any big changes/improvement
- Developing/drafting a work-program related to the notebooks

## Hackathon plan:

- Ask Claire K to give an intro?
- 5-10 min Robbi gives an intro to the repo and what's there
- Free time to explore and try out repo - focus on new and beginner users learning in a peer- supported environment
- Show the github hackathon kanban board and get people to use it in the hackathon
- Hack!

## Hackathon ideas:

Add any ideas here - can be small or huge or everything in between!

- Tagging notebooks/issues for newer users to engage with
- Showcase of things in the Africa notebooks that we might like to have e.g. interactive notebooks
    - Port notebooks to DEA
- Add missing DEA products notebooks to the [DEA Datasets](https://github.com/GeoscienceAustralia/dea-notebooks/tree/develop/DEA_datasets) github folder
    - GeoMAD notebook
    - Mangroves (https://github.com/GeoscienceAustralia/dea-notebooks/issues/901)
    - ITEM, NIDEM, HLTC (https://github.com/GeoscienceAustralia/dea-notebooks/issues/668)
    - WIT (https://github.com/GeoscienceAustralia/dea-notebooks/issues/902)
- Review the [DEA notebooks template](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop/DEA_notebooks_template.ipynb) and repo directory structure (Beginners guide, Frequently used code etc...)
    - One idea:
        - `Beginners_guide`
        - `DEA_products` (rename from "DEA_datasets")
        - `Interactive_apps` (interactive widgets moved from other folders)
        - `How_to_guides` (rename of "Frequently_used_code" to move this after "Interactive apps" alphabetically)
        - `Real_world_examples`
- Update notebooks to point to same set of test datasets and spatial extents/time periods to make the tests run easier and get full test coverage, e.g. 
    - one tile in Canberra (urban, rural, forest)
    - one coastal tile (Queensland somewhere?)
    - one inland water tile (Menindee lakes)
    - Then index all e.g. 2020 data for those tiles into test datacube
- Training course
    - Think about the[ANU DEA training course](https://github.com/ANU-WALD/dea_course) and whether it could come into the repo[dea training video by Pablo](https://geoscienceau.sharepoint.com/sites/DEAEngagementAndInnovation/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FDEAEngagementAndInnovation%2FShared%20Documents%2FTraining%2FNov2022&viewid=d4d29677%2D6c30%2D4558%2Da52f%2D787dc59f51e9)
- CMI and User Guide
    - Conceptualising how CMI and other DEA documentation could be incorporated into dea docs including what future docs should/could look like
    - Testing porting CMI docs to dea-notebooks/other?
- Define ideal high level architecture for notebooks
- Plan/improve how DEA Notebooks interacts with stackexchange to engage with external users
- Interactive notebooks
    - Drag interactive notebooks out into a new subfolder (with an alphabetical name? "Interactive\_apps")
    - Develop more interactive notebooks and promote amongst relevant stakeholders
- DEA Tools Python package
    - Brainstorm `dea.tools` and add/wishlist (issues) relevant functionality (any useful functions? tools? ideas?) – prepare for v1.0.0 release
    - Get DEA Tools on Conda?
- Triage old issues
- Get more ideas!

## General thoughts

- Support model: Board/working group like opendatacube with cross-team representation
- Claire's dream: sign into sandbox and have options for what sort of environment it's loading e.g. simple to use interactive notebooks (stakeholder focus), existing dea-notebooks (research and development focus), perhaps a training environment/resource set
- Demo of interactive stuff in notebooks
- Do we have wishlists from previous hackathons?
- Dea docs and DEA notebooks kind of the same thing
- Do we want to release version 1.0.0 of DEA-tools?
- Bex to consider inviting the 2023 grads
