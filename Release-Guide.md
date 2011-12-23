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

Next step is to build the linux packages for the distros we support, and populate the package repositories. We maintain two sets of package repositories:

* ``test`` - The "staging" or "testing" repositories used to test packages before we push them into production
* ``production`` - The public facing repository that users see

Before any release we *always* populate the test repository first to test both a fresh install of the packages, and test an upgrade.

For each of the linux packaging servers:

Ubuntu 10.04:

* https://packaging-u1040-32.dev.opengeo.org/hudson/
* https://packaging-u1040-64.dev.opengeo.org/hudson/

CentOS 5:

* https://packaging-c55-32.dev.opengeo.org/hudson/
* https://packaging-c55-64.dev.opengeo.org/hudson/

Start the ``build-all`` job with the following parameters:

* ``DIST_PATH`` - same value used for the primary release build
* ``REPO`` - "test"

Upon success the following repositories should be populated with the new packages.

* http://apt.opengeo.org/test
* http://yum.opengeo.org/test/centos

**Note**: It is important that you manually verify through the hudson interface that all package jobs successfully completed. Failures occur often due to network issues on our packaging servers. For any jobs that failed you can invoke them again individually, using the same parameters passed to the ``build-all`` job. 