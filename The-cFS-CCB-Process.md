The cFS Configuration Control Board (CCB) reviews proposed design changes on a weekly cadence. This is done by evaluating open issues and pull
request that are marked with "CCB" prefixed labels.

Specifically, we ask that pull request (PR) and issue authors mark their submissions with the labels "CCB:Ready" or "CCB:FastTrack" when they are ready to discuss the item.

## Reviewing Pull Requests

The bulk of the CCB discussions focus on code review of new pull requests(PR). A PR marked with "CCB:Ready" can be either finished or under development. We ask that PR authors who wish to mark things for review first request a review using GitHub's "reviewers" panel. If you don't know who to tag, visit the [cFS Subject Matter Experts List](https://github.com/nasa/cFS/wiki/cFS-Subject-Matter-Experts) to see who is better equipped to tag each repository. Though this step is not required, it usually accelerates how quickly a pull request will be merged into the codebase.


### Fast Tracked Pull Requests

The label "CCB:FastTrack" is used by authors to request a pull request be merged quickly with minimal CCB review. For fast-tracked pull requests, please request a review using the GitHub interface and tag the maintainers in the [cFS Subject Matter Experts List](). Fast-tracked pull requests tend to be small documentation changes or urgent bug fixes needed by a stakeholder.


## Reviewing Issues

An issue marked as "CCB:Ready" usually requires design-focused discussions with the cFS Architects and NASA stakeholders. Some examples include changes to the API, proposals for deprecation, and other proposals that change how cFS functions, is built, or deployed. Typically, issues affecting multiple components or stakeholders will be discussed at the weekly CCB meeting and then a topic-specific discussion will be scheduled later in that week.

## What happens to issues and pull requests after CCB Review?

Once a pull request has been discussed at the CCB it can be either approved, marked for changes, or assigned for discussion.

### Approved Pull requests

Pull request that are approved at a CCB are included in the next integration candidate cycle. The cFS bundle and each of its components has an `integration-candidate` branch that serves as a testing ground where things get merged before putting them on the `main` branch. The pull request flow happens on a weekly cadence as indicated in the diagram below.

![cFS Pull Request Flow](/nasa/cFS/wiki/cFS-pull-request-flow.svg)

### Pull requests marked with changes or for discussion

Sometimes the CCB determines that a submitted pull request is not ready or warrants more discussion. In these cases the pull request can be
- marked with specific changes for the author to implement,  
- closed and reopened with a new or different approach,
- split up into multiple pull requests to accelerate implementation of approved components,
- tagged for review by specific subject matter experts, often the architects, or
- tagged with a  "splinter" label indicating that an in-depth, synchronous discussion needs to happen

## Preparing for the CCB as a cFS Maintainer

cFS maintainers use the [cFS framework Kanban Board](<https://app.zenhub.com/workspaces/cfs-5f52a413a715c20022728815/board?repos=4814601,95805331,95806205,186877209,186877696,186877320,186877266,186877574,186877362,186877930,186877461,186877527&showEstimates=false>) (internal-only) to place issues and pull requests from across the cFS framework's repositories into the appropriate status column.

### Adding issues and pull requests to the upcoming CCB's agenda.

We use the "CCB:Ready" label as a queue for the next set of issues and pull requests to discuss. 

#### Useful search keys

The following GitHub search keys are useful for finding new pull requests and issues for discussion at the CCB:  
`label:CCB:Ready` `label:CCB:FastTrack` `is:new` `is:pr`  `is:open`

#### Preparing the Agenda and adding a new entry to the Wiki
