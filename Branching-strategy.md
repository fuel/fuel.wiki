What the branches for Fuel mean and what commit/pull-request should go where.

## master
* Contains the latest release
* Bugfixes
* Hotfixes
* Tweaks

## develop
* Continuous dev work towards the next release
* All master fixes should be synced up with develop when possible

## version/{number}
* The "master" branch for an older release

## feature/{name}
* Contains just commits for a specific new feature, **nothing more**
* Based on develop branch