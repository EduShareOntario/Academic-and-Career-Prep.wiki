# We have 2 branches with an infinite lifetime.

1.	stable    – this represents the latest code running in production
1.	master  - this represents the latest delivered development changes for the next release 

We will have 3 supporting branches to aid parallel development between team members, ease tracking of features, and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited life time, since they will be removed eventually.

1.	Feature – used when developing a new feature, is branched from master
1.	Bug – a bug branch will be created when there is a non-level 1 bug on the production site that should be fixed and merged into the next deployment, is branched from master
1.	Hotfix – created when there is level 1 error in production and must be fixed immediately, branched from stable.

## What does this mean to you?

Any changes you want to have promoted will need to be done thru a pull request, developers won’t be able to push code to the master or stable branch.  For more information on creating a pull request click [[here]]|[[https://help.github.com/articles/creating-a-pull-request/]]

All code in the pull request will reviewed by at least 1 other developer so be ready to do some code review.

Please review the naming conventions for the branches, if you have a better idea on how to name them – now is the time to speak up. The naming convention will be enforced.


# Main branches

The central repository will always hold 2 branches with an infinite lifetime.

* stable
* master
 
## Stable branch

Consider origin/stable to always represent the latest code running in production. During day to day development, the stable branch will not be interacted with. 

When the source code in the master branch is stable and has been deployed, all of the changes will be merged into stable and tagged with a release number.

## Master branch

The main branch should be considered origin/master and will be the main branch where the source code of HEAD always reflects a state with the latest delivered development changes for the next release. **All deployments  are initiated from this branch**.


# Supporting branches 

Supporting branches are used to aid parallel development between team members, ease tracking of features, and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited life time, since they will be removed eventually. 
The different types of branches we will use are:
 
## Feature branches
Feature branches are used when developing a new feature or enhancement which has the potential of a development lifespan longer than a single deployment. When starting development, the deployment in which this feature will be released may not be known. No matter when the feature branch will be finished, it will always be merged back into the master branch.

During the lifespan of the feature development, the developer (you) should watch the master branch (network tool or branch tool in GitHub) to see if there have been commits since the feature was branched. Any and all changes to master should be merged into the feature before merging back to master; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.

	• Must branch from: master
	• Must merge back into: master
	• Branch naming convention: feature<story><details> I.e featureTimeTableDetailPane

## Working with a feature branch
If the branch does not exist yet (check with the admin), create the branch locally and then push to GitHub. A feature branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch. The examples below are all done using the git command line interface.  You can accomplish this from Visual Studio and the GitHub client as well.

git checkout -b feature-id master          // creates a local branch for the new feature from the master branchgit push origin feature-id                        // makes the new feature remotely available

Periodically, changes made to master (if any) should be merged back into your feature branch. This should be done daily to limit the number of merge conflicts.

git pull origin master                          // 
git merge master                                  // merges changes from master into feature branch

When development on the feature is complete, create a pull request.  The github administrator (GHA) in consultation with other members of the team will review the changes. If further changes are required, you will be notified by the GHA otherwise the GHA will merge thechanges into the master branch and delete the remote feature branch.

## Bug branches
Bug branches differ from feature branches only semantically. Bug branches will be created when there is a bug on the live site that should be fixed and merged into the next deployment. For that reason, a bug branch typically will not last longer than one deployment cycle. Additionally, bug branches are used to explicitly track the difference between bug development and feature development. No matter when the bug branch will be finished, it will always be merged back into master.

Although likelihood will be less, during the lifespan of the bug development, the developer (you) should watch the master branch (network tool or branch tool in GitHub) to see if there have been commits since the bug was branched. Any and all changes to master should be merged into the bug before merging back to master; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.
	
* Must branch from: master
* Must merge back into: master
* Branch naming convention: bug
 
## Working with a bug branch

If the branch does not exist yet (check with the github administrator), create the branch locally and then push to GitHub. A bug branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch.

git checkout -b bug-id master              // creates a local branch for the new bug from master
git push origin bug-id                    // makes the new bug remotely available

Periodically, changes made to master (if any) should be merged back into your bug branch. This should be done daily to limit the number of merge conflicts.

git merge master                          // merges changes from master into bug branch

When development on the bug is complete, [the github administrator] should merge changes into master and then make sure the remote branch is deleted.

## Hotfix branches

A hotfix branch comes from the need to act immediately upon an undesired state of a live production version. Additionally, because of the urgency, a hotfix is not required to be  pushed during a scheduled deployment. Due to these requirements, a hotfix branch is always branched from a tagged stable branch. This is done for two reasons:

1. Development on the master branch can continue while the hotfix is being addressed.
1. A tagged stable branch still represents what is in production. At the point in time where a hotfix is needed, there could have been multiple commits to master which would then no longer represent production.

* Must branch from: tagged stable
* Must merge back into: master and stable
* Branch naming convention: hotfix
	
	
## Working with a hotfix  branch

If the branch does not exist yet (check with the github administrator), create the branch locally and then push to GitHub. A bug branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch.

git checkout -b hotfix-id stable   // creates a local branch for the new hotfix from the stable branch

git push origin hotfix-id          // makes the new hotfix remotely available

When development on the hotfix is complete, [the Lead] should merge changes into stable and then update the tag.

$ git checkout stable                               // change to the stable branch

$ git merge --no-ff hotfix-id                       // forces creation of commit object during merge

$ git tag -a <tag>                                  // tags the fix

$ git push origin stable --tags                     // push tag changes

Merge changes into master so not to lose the hotfix and then delete the remote hotfix branch.

$ git checkout master                             // change to the master branch

$ git merge --no-ff hotfix-id                    // forces creation of commit object during merge

$ git push origin master                         // push merge changes

$ git push origin :hotfix-id                     // deletes the remote branch

 
### Quick Legend
Instance| Branch | Description, Instruction,Notes |
| --- | --- | --- |
| Stable | stable | Accept merges from Working and Hotfixes |
| Master | master | Accept merges from Features/Bugs and Hotfixes |
| Features | feature* | Always branch off head of working |
| Bugs | bug* | Always branch off head of working |
| Hotfix | hotfix* | Always branch off stable |
