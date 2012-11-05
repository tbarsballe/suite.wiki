Describes the git repository structure and branching model used for the suite project. This process was inspired by http://nvie.com/posts/a-successful-git-branching-model/.

## Repository Distribution

The git repository at https://github.com/opengeo/suite is the "canonical" repository. It is the authoritative copy of the suite code base. In addition to this central repository, each developer has their own fork of this repository. For example:

 * https://github.com/jdeolive/suite
 * https://github.com/tschaub/suite

All work is done in a developers forked repository, and from there changes are pushed up to the canonical repository. To create your repository:

 1. Visit https://github.com/opengeo/suite and fork the repository.
 1. Clone your repository locally:

        git clone git@github.com:jdeolive/suite.git

 1. Setup the ``origin`` remote pointing back to the online repository:

        git remote add origin git@github.com:jdeolive/suite.git

 1. Setup the ``opengeo`` remote pointing to the canonical repository:

        git remote add opengeo git@github.com:opengeo/suite.git

 1. Setup additional remotes for other developers from which you plan to pull changes from:

        git remote add tschaub git://github.com/tschaub/suite.git


## Repository Branches

The repository contains two primary branches: `master` and `dev`. The `master` branch represents the state of the "current release" of the suite. That is only ever contains code that has been tested and is considered release ready. This branch is by definition stable. Conversely, the `dev` branch is where all development occurs and is unstable by nature.

In addition to the two primary branches, a number of supplementary branches are used in day to day suite development. These branches are shorter lived and often don't make it into the canonical repository, living only in a developers forked repository.

### Master branch

The primary stable branch. Releases branches are *merged into* this branch during a release, and this branch *merges into* the ``dev`` branch after a release.

### Dev branch

The development branch where all feature development goes on. This branch is the parent of all feature and bugfix branches. 

### Feature branches

Feature branches are used to develop new features, or to work on a bug fix. A feature branch *branches from* the `dev` branch, and always *merges back into* the `dev` branch. 

Creating a feature branch:

    git checkout -b myfeature dev

Merging a feature branch (making sure you have the latest from the canonical repository):

    git checkout dev
    git pull opengeo dev
    git merge myfeature

**Note**: Feature branches are not deleted until after a release. The reason being in case a feature must be rolled back.

### Release branches

Release branches are used to accumulate features and fixes from the `dev` branch, in preparation for a release. A release branch *branches from* the `master` branch, and always *merges back into* the `master` branch. Commits from the `dev` branch are *merged into* release branches. The naming convention for a release branch is `r<major>.<minor>.<patch>`. For example, `r2.4.0`. 

Creating a release branch:

    git checkout -b r2.4.0 master

Pulling all features from the `dev` branch:

    git merge dev

Merging a release branch with the ``master`` branch:

    git checkout master
    git merge r2.4.0
    git branch -d r2.4.0


## Development Process

In general you should **never** commit directly to the ``master`` branch. The only exception to this rule is immediately after a release when the current release branch is merged back into ``master``. This operation will be performed by the "release manager". 

When doing development, in general you should never be working directly on the ``dev`` branch. Instead always create a branch for your work, and merge it back into ``dev`` when the feature, bug fix, etc... has been completed. While it might seem onerous to create a branch for a trivial change but it helps to keep the history on the ``dev`` branch clean and organized, protecting from cases where we think a change will be a simple single commit, but ends up being multiple fragmented commits. 

During a release iteration, feature branches are kept around until after the release has been tagged, at which time they are deleted. The reason for this is to make it easier to deal with situation in which a feature must be rolled back from the ``dev`` branch, and excluded from the release.


### Releasing

Performing a new release involves creating a new release branch, and merging changes from ``dev`` into it. The release branch is a temporary staging ground that used to integrate and test the changes incoming from ``dev``. Once the release is tested and considered ready, the release branch is merged into ``master``. The release branch is then deleted and the release is officially tagged. Post release the ``master`` branch is merged back into the ``dev`` branch.

Creating a release branch:

    git checkout -b r2.4.0 master

Merging in changes from ``dev``:

    git merge dev

Merging changes from release branch to ``master``:

    git checkout master
    git merge r2.4.0
    git branch -d r2.4.0

Tagging the release:

    git tag 2.4.0


Often the situation arises in which a new feature has been committed to ``dev``, meaning it is to be included in the release, but during integration tests issues are found and it is decided that the feature should be excluded from the release. In this situation the feature is removed from the ``dev`` branch and moved back to a feature branch. The release branch is then recreated and merged once again with ``dev``. 

1. First step is to recreate the feature branch if it does not exist, which it should. However if it was deleted the following steps should be followed, otherwise skip to step two.

    TODO: there should be an easier way to do this

    1. Recreate the feature branch off of the ``dev`` branch, from a commit before the feature was merged into ``dev``:

            git checkout -b myfeature dev <commit>

    1. Cherry pick the commits from ``dev`` for the feature:

            git cherry-pick <commit1>
            git cherry-pick <commit2>

1. Switch back to ``dev`` and roll back the feature commits:

        git checkout dev
        git diff -R <commit1> > patch1
        git diff -R <commit2> > patch2
        patch -p1 < patch1
        patch -p1 < patch2
        git add .
        git commit -m "rolling back feature ..."

1. Rebase the feature branch to top of ``dev``:

        git checkout myfeature
        git rebase dev
       



   
