We use the Git Flow branching model, which is described in detail here: [[http://nvie.com/posts/a-successful-git-branching-model/]]. See it in action with this great walkthrough video by Mark Derricutt: [[http://vimeo.com/16018419]].

We strictly follow this model and strongly encourage the use of the Git-Flow extension.  Installation instructions can be found here: [[https://github.com/nvie/gitflow]].

Basically, what this all means is that we have 2 primary branches: master and develop.  These branches will always be there.  No development is **ever** done on master.

## Pull Requests

All pull requests must be done using the **develop** branch.  Any pull request sent not on this branch, will be rejected.

## Basic Workflow

Basically, you just develop on the develop branch and that is it.

## Major Feature Workflow

When working on a major feature you should use Git-Flow and create a feature branch:

    $ git flow feature start "foo"
    ... Commit Some Stuff ...
    $ git flow feature finish "foo"

This will create a branch named "feature/foo" which you develop and commit on.  Then when you "finish" the feature it will merge it back into develop and delete the branch.  If it is a long-term developed branch, then the branch should be pushed up to GitHub.

## Branch Types

### master
* Always at the latest release
* No commits are ever done directly on this branch
* No branch is ever merged into this branch except for on a release

### develop
* Continuous development of the next version is done on this branch

### feature/{name}
* Branched off of develop
* Merged back to develop upon completion, then deleted
* Major features should be developed on a feature branch
* These may be pushed to GitHub for on going development

### hotfix/{name}
* Branched off of master
* Merged back to master and develop upon completion, then deleted
* Upon merge with master, you create a release branch (see below) and follow that flow
* Contain hotfixes on the current release.

### release/{name}
* Branched off of develop
* Merged back to develop and master, deleted then tag master
* Used for release preparation (e.g. changing version number)