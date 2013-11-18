Describes the git repository structure and branching model used for the suite project. 

## Repository Distribution

The git repository at https://github.com/boundlessgeo/suite is the "canonical" repository. It is the authoritative copy of the suite code base. In addition to this central repository, each developer has their own fork of this repository. For example:

 * https://github.com/jdeolive/suite
 * https://github.com/tschaub/suite

All work is done in a developers forked repository, and from there changes are pushed up to the canonical repository. To create your repository:

 1. Visit https://github.com/opengeo/suite and fork the repository.
 1. Clone your repository locally:

        git clone git@github.com:jdeolive/suite.git

 1. Setup the ``origin`` remote pointing back to the online repository:

        git remote add origin git@github.com:jdeolive/suite.git

 1. Setup the ``opengeo`` remote pointing to the canonical repository:

        git remote add opengeo git@github.com:boundlessgeo/suite.git

 1. Setup additional remotes for other developers from which you plan to pull changes from:

        git remote add tschaub git://github.com/tschaub/suite.git


## Repository Branches

### Master branch

The primary branch of the repository and the branch where all feature development goes on. This branch is the parent of all other branches (with the exception of a release being created from a maintenance branch). 

### Maintenance Branches

Branches corresponding to previous minor version of the suite. Typically these branches lay dormant with the exception of a case arising of issuing a patch release for an older suite version. For example:

  * 3.0.x
  * 3.1.x 
  * 4.0.x

The suite team typically only does development on the `master` branch at any given time so these branches aren't changed much past initial creation. But they allow for the ability to easily issue patch releases for older versions.

### Feature branches

Feature branches are used to develop new features, or to work on a bug fix. A feature branch *branches from* the `master` branch, and always *merges back into* the `master` branch. 

Creating a feature branch:

    git checkout -b myfeature master

Merging a feature branch (making sure you have the latest from the canonical repository):

    git checkout master
    git pull opengeo master
    git merge myfeature

These branches are shorter lived and often don't make it into the canonical repository, living only in a developers forked repository.

### Release branches

Release branches are used as a temporary place to prepare the master branch (or a maintenance branch) for release. A release branch *branches from* the `master` (or maintenance) branch but *is not* merged back in. Instead once the branch is ready for release it is tagged and the tag pushed up the canonical repository. 

The naming convention for a release branch is `r<major>.<minor>[.<patch>]`. For example: `r4.0` or `r4.0.1`

Creating a release branch:

    git checkout -b r4.1 master

Updating version numbers on a release branch:

    ./update_versions.sh 4-SNAPSHOT 4.1
    git add .
    git commit -m "updated version numbers to 4.1"

Pulling in new changes from the master branch:

    git merge master

Final tagging of release branch:

    git tag 4.1
    git push upstream 4.1
    git checkout master
    git branch -D r4.1

## Development Process

In general the target for development work is always the `master` branch. However it is **strongly** recommended that for any non-trivial change you don't work directly on ``master`` but work on a feature branch. Even for trivial changes feature branches are commended. While it might seem onerous to create a branch for a trivial change but it helps to keep the history on the ``master`` branch clean and organized, protecting from cases where we think a change will be a simple single commit, but ends up being multiple fragmented commits. 

### Releasing

Performing a new release involves creating a new release branch from `master`. The release branch is a temporary staging ground that is used for updating version numbers so that we don't repeatedly change version numbers on master. 

Once the release is tested and considered ready, the release branch is tagged and the tag is pushed up to the canonical repository. The local release branch is then deleted.

Creating a release branch:

    git checkout -b r4.0 master

Updating version numbers:

    ./update_versions.sh 4-SNAPSHOT 4.0
    git add .
    git commit -m "updating version numbers to 4.0"

Merging in more changes from master (perhaps due to a last minute bug fix):

    git checkout master
    git pull upstream master
    git checkout r4.0
    git merge master

Tagging the release

    git checkout r4.0
    git tag 4.0
    git push upstream 4.0
    git checkout master
    git branch -D r4.0

       



   
