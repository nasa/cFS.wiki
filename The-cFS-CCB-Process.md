The cFS Configuration Control Board (CCB) reviews proposed design changes on a weekly cadence. This is done by evaluating open issues and pull 
request that are marked with "CCB" prefixed labels. 

Specifically, we ask that pull request (PR) and issue authors mark their submissions with the labels "CCB-READY" or "CCB-FASTTRACK" when they are ready to discuss the item. 

## Reviewing Pull Requests

The bulk of the CCB discussions focus on code review of new pull requests(PR). A PR marked with "CCB-READY" can be either finished or under development. We ask that PR authors who wish to mark things for review first request a review using GitHub's "reviewers" panel. If you don't know who to tag, visit the [cFS Subject Matter Experts List]() to see who is better equipped to tag each repository. Though this step is not required, it usually accelerates how quickly a pull request will be merged into the codebase.


### FastTracked Pull Requests

The label "CCB-FASTTRACK" is used by authors to request a pull request be merged quickly with minimal CCB review. For fast-tracked pull requests, please request a review using the GitHub interface and tag the maintainers in the [cFS Subject Matter Experts List](). Fast-tracked pull requests tend to be small documentation changes or urgent bug fixes needed by a stakeholder.


## Reviewing Issues

An issue marked as "CCB-READY" usually requires design-focused discussions with the cFS Architects and NASA stakeholders. Some examples include changes to the API, proposals for deprecation, and other proposals that change how cFS functions, is built, or deployed. Typically, issues affecting multiple components or stakeholders will be discussed at the weekly CCB meeting and then a topic-specific discussion will be scheduled later in that week.

## What happens to issues and pull requests after CCB Review?


## Preparing for the CCB as a cFS Maintainer

cFS maintainers use the [cFS framework Kanban Board](https://github.com/orgs/nasa/projects/4) (internal-only) to place issues and pull requests from across the cFS framework's repositories into the "Ready for CCB" column. This often requires searching for new pull requests and issues and adding them to the "cfs-framework" GitHub project. 

### Useful search keys

The following GitHub search keys are useful for finding new pull requests and issues for discussion at the CCB:  
`label:CCB_READY``label:CCB_FASTRACK` `is:new` `is:pr`  `is:open` 
