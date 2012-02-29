Guide to building a release of the OpenGeo Suite.

## Prerequisites

### Write access to canonical git repository

In order to push the release branch to the opengeo repository, you must be able to write to it. If for some reason you cloned the repo with the git read only url, you can easily change it:

    % git remote set-url opengeo git@github.com:opengeo/suite.git

## Create release branch

A dedicated branch is created from ``master`` to prepare the release. 

    % git checkout -b <RELEASE_BRANCH> master

Use the branch naming convention ``r<major>.<minor>.<patch>``. Example would be "r2.4.4".

## Merge release branch with dev

The release branch is merged with ``dev``, bringing in all features to be included in the release. 

    % git merge dev

## Push a release candidate

Typically a number of release candidates will be built before the final release.

Use the ``update_versions.sh`` script to update all version numbers.

    % update_versions.sh <FROM> <TO>

``FROM`` should be a SNAPSHOT version, like "2.4-SNAPSHOT". ``TO`` should be the name of the release suffixed with a release candidate tag, something like "2.4.4-RC1".

After updating versions commit the result.

    % git add .
    % git commit -m "updating version numbers to <TO>"

Push the release branch up to the canonical repository.

    % git push opengeo <RELEASE_BRANCH>

Tag the release branch using a tag name of the form ``<major>.<minor>.<patch>-<rc>`` where ``rc`` is something like "RC1", "RC2", "BETA1", etc..

    % git tag <TAG>

Push the tag.

    % git push opengeo <TAG>

Fire off a release build. See section "Perform the release build" for more info.

## Push the final release

After a release candidate has been accepted as final it is time to push the final release.

Use the ``update_versions.sh`` script to update all version numbers to the final release number.

    % update_versions.sh <FROM> <RELEASE>

``FROM`` will be the last release candidate version, ``RELEASE`` is the final release version.

Add and commit the result.

    % git add .
    % git commit -m "updating version numbers to <RELEASE>"

Check out the master branch and merge the release branch into it.

    % git checkout master
    % git merge <RELEASE_BRANCH>
    
Tag master and push it.

    % git tag master <RELEASE>
    % git push opengeo master
    % git push opengeo <RELEASE

## Perform the release build

Go to https://astromech.opengeo.org/jenkins/job/suite/ and start the ``suite`` job with the following parameters:

* ``REV`` - The name of the release tag, examples: "2.4.4-RC1", "2.4.4"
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

## Test the Linux packages

As mentioned above testing the linux packages involves testing a fresh install, as well as an update.

### Ubuntu 10.04 fresh install

1. Install the gpg key from the ubuntu repository:

        % wget -qO- http://apt.opengeo.org/gpg.key | sudo apt-key add - 

1. Add the test repository:

        % echo "deb http://apt.opengeo.org/test lucid main" >> /etc/apt/sources.list

1. Install:

        % apt-get update
        % apt-get install opengeo-suite

1. Test

### Ubuntu 10.04 upgrade

1. Install the gpg key from the ubuntu repository:

        % wget -qO- http://apt.opengeo.org/gpg.key | sudo apt-key add - 

1. Add the production repository:

        % echo "deb http://apt.opengeo.org/ubuntu lucid main" >> /etc/apt/sources.list

1. Install:

        % apt-get update
        % apt-get install opengeo-suite

1. Add the test repository:

        % echo "deb http://apt.opengeo.org/test lucid main" >> /etc/apt/sources.list

1. Upgrade:
    
        % apt-get update
        % apt-get install opengeo-suite

### CentOS 5 fresh install

1. Add the test repository:

        % cd /etc/yum.repos.d
        % wget http://yum.opengeo.org/test/centos/5/i386/OpenGeo.repo

1. Install:

        % yum update
        % yum install opengeo-suite

### CentOS 5 upgrade

1. Add the production repository:

        % cd /etc/yum.repos.d
        % wget http://yum.opengeo.org/centos/5/i386/OpenGeo.repo

1. Install:

        % yum update
        % yum install opengeo-suite

1. Add the test repository:

        % cd /etc/yum.repos.d
        % wget http://yum.opengeo.org/test/centos/5/i386/OpenGeo.repo -O OpenGeoTest.repo 

1. Edit ``OpenGeoTest.repo`` and change the repository name to "opengeo_test". The file should look something like:

        [opengeo_test]
        name=opengeo_test
        baseurl=http://yum.opengeo.org/test/centos/5/i386
        enabled=1
        gpgcheck=0

1. Upgrade:

        % yum update
        % yum install opengeo-suite


        
