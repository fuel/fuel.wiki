We use a branching model based on Git Flow, which is described in detail here: [[http://nvie.com/posts/a-successful-git-branching-model/]]. See it in action with this great walkthrough video by Mark Derricutt: [[http://vimeo.com/16018419]].

Basically, what this all means is that we have 2 primary branches per released version: {version}/master and {version}/develop.  These branches will always be there.  No development is **ever** done on master. There will be no separate branches for maintenance or hotfix releases, they will be based on the develop and master branches for that particular version.

## Pull Requests

All pull requests must be done using the current **develop** branch.  Any pull request sent not on this branch, will be rejected. If the pull request is about a bug fix on the current release, we might backport it to a previous **develop** branch to release a bugfix release.

## Basic Workflow

Basically, you just develop on the latest develop branch and that is it.

## Major Feature Workflow

When working on a major feature you should use Git-Flow and create a feature branch:

    $ git flow feature start "foo"
    ... Commit Some Stuff ...
    $ git flow feature finish "foo"

This will create a branch named "feature/foo" which you develop and commit on.  Then when you "finish" the feature it will merge it back into develop and delete the branch.  If it is a long-term developed branch, then the branch should be pushed up to GitHub.

## Branch Types

### develop
* Continuous development is done on this branch
* It contains code for the upcoming release

### {version}/master
* Contains the released code branch
* No commits are ever done directly on this branch
* No branch is ever merged into this branch except for on a release

### {version}/develop
* Contains the code branch (to be) released
* Bugfixes for released versions will be applied to this branch
* Will be merged with the existing {version}/master for a maintenance release

### feature/{name}
* Branched off of develop
* Merged back to develop upon completion, then deleted
* Major features should be developed on a feature branch
* These may be pushed to GitHub for on going development

### hotfix/{name}
* Branched off of develop
* Merged back to develop upon completion, then deleted
* Contain hotfixes on the current release