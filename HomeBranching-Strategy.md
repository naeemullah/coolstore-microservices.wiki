<IMG  src="https://nvie.com/img/git-model@2x.png"/>

[Branching mode](https://nvie.com/posts/a-successful-git-branching-mode)
[Feature branching](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

# Branches:

- ```master```: the main branch, representing ```Production``` version (will be same as the latest release)
- ```develop```: development branch, used to create features branches and push changes to ```Dev``` | ```Test``` environments
- ```feature/***```: feature branches for development, once feature work is done, should get merged back to ```develop``` (through **Pull-Request** review process)
- ```fix/***```: bug fixes discovered in ```Test``` environment, these bugfix branches will also be taken from ```develop``` and merged back to it through same review process
- ```ci/***```: refactoring and improvements
- ```release/***```: release branches, as part of ```Staging``` and ```Production``` release, it will be a cut-off version from ```master``` which then will be released to ```staging``` and after staging-UAT will be pushed to ```Production```
- ```hotfix/***```: any ```Production``` issues during or after release (within support window) that needs to be fixed will be done through hotfix branches, it will be created from the release branch that it belongs to and will merge back to it, and after successful ```prod-verification-testing``` or ```PVT``` it will get merged back to ```master```, during this period ```master``` branch will be freeze.


# Continues Integration (CI) Process:

```develop``` branch is the primary source for all the development, any new feature development will follow following steps:

1. Refresh local ```develop``` branch
1. Create new feature branch e.g. ```feature/feature-01``` and check-out it
1. Do the development and developer testing, make sure this branch is pushed to ```remote (origin)``` so no changes will be lost, or if someone else needs to pick and work on it then it will be available
1. Once development is competed make, create a pull request (see: https://docs.microsoft.com/en-us/azure/devops/repos/git/pull-requests?view=azure-devops&tabs=new-nav), make sure:
   - Title includes user-story (e.g. ```[US-970] Error logging in xxx api```)
   - User story is linked to the pull-request under **Work Items**
   - The build is **successful with all tests passing** in the build pipeline
   - Target branch is correct (```develop```)
1. At least one reviewer should approve the pull request (other then the developer)
1. If there are any comments from any reviewer, make the changes in same branch and push the changes, it will get reflected in the pull-request
1. Once it been approved, the approver will merge it and will delete the feature branch (we don't want bunch of feature branches laying there).
   - Please also consider [merge options](https://devblogs.microsoft.com/devops/pull-requests-with-rebase/) specially ```squash``` if too many commits in a single PR
1. Make sure ```develop``` branch after merge builds and all tests are passing, if something is broken (e.g. any integration test) then fix in a separate ```buildfix``` branch


# Note

- Prefer squashing your commits to keep all relevant changes in a single Commit:
https://docs.microsoft.com/en-us/azure/devops/repos/git/merging-with-squash?view=azure-devops
- There will be a ```Slack``` channel for all the build status reports, once available, always keep an eye on it for any broken changes