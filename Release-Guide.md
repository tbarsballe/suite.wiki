Guide to building a release of the OpenGeo Suite.

## Prerequisites

### Write access to canonical git repository

In order to push the release branch to the opengeo repository, you must be able to write to it. If for some reason you cloned the repo with the git read only url, you can easily change it:

    % git remote set-url opengeo git@github.com:opengeo/suite.git

## Create release branch

A dedicated branch is created from ``master`` to prepare the release. 

    % git checkout -b <RELEASE> master

Use the branch naming convention ``<major>.<minor>.<patch>[-<tag>]``. Examples would be "2.4.4" and "2.4.4-RC1". 

## Merge release branch with dev

The release branch is merged with ``dev``, bringing in all features to be included in the release. 

    % git merge dev

## Update version numbers on release branch

Use the ``update_versions.sh`` script to update all version numbers.

    % update_versions.sh <FROM> <TO>

``FROM`` should be a SNAPSHOT version, like "2.4-SNAPSHOT". ``TO`` should be the same as the name of the branch, like "2.4.4". 

After updating versions commit the result.

    % git add .
    % git commit -m "updating version numbers for <RELEASE>"

## Push release branch

Push the release branch up to the canonical repository.

    % git push opengeo <RELEASE>

## Perform the release build

Go to https://astromech.opengeo.org/jenkins/job/suite/ and start the ``suite`` job with the following parameters:

* ``REV`` - The name of the release branch, example "2.4.4"
* ``DIST_PATH`` - Choose "stable" for a release candidate, or "release" for the official final release build

## Test the Windows and OSX installers:

Upon a successful release build, installers should be located at:

* ``http://suite.opengeo.org/winbuilds/<DIST_PATH>/`` 
* ``http://suite.opengeo.org/osxbuilds/<DIST_PATH>/``

For release candidates:

* http://suite.opengeo.org/winbuilds/stable
* http://suite.opengeo.org/osxbuilds/stable

For final releases:

* http://suite.opengeo.org/winbuilds/release
* http://suite.opengeo.org/osxbuilds/release

## Build preliminary Linux packages




