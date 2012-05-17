This page describes the process of updating the GeoServer/GeoTools/GeoWebCache dependencies in the suite.

## Update Submodules

The relevant submodules live under the directory ``geoserver/externals``. 

First do a ``git status`` to ensure that there are no current changes to the submodules. If you see output like this:

    # On branch dev
    # Your branch is ahead of 'jdeolive/dev' by 356 commits.
    #
    # Changes not staged for commit:
    #   (use "git add <file>..." to update what will be committed)
    #   (use "git checkout -- <file>..." to discard changes in working directory)
    #   (commit or discard the untracked or modified content in submodules)
    #
    #	modified:   geoserver/externals/geowebcache (new commits, untracked content)

They must be resolved. If this is the case do the following:

  1. From the root of the repository execute ``git submodule update --recursive``
  1. If after the first step "untracked content" is still reported you will have to change directory to the external and clean up untracked files manually (such as target directories, etc...)

Once no changes are reported in any submodules, do the following for each of the submodules:

  1. Change directory to the submodule directory
  1. Update from its origin:

      git pull origin

  1. Check out the new revision/tag/branch corresponding that the submodule will be pegged to.

      git checkout <commit>

## Update Version Number References

Once the submodules are up to date a number of version number references must be updated. The new version numbers are determined from the new submodules that have been updated. 

The following files are referenced from the root of the repository:

  * ``pom.xml`` - Update the maven properties ``gs.version``, ``gt.version``, and ``gwc.version``
  * ``geoserver/externals/build.xml`` - Update the ant properties ``gt.version`` and ``gwc.version``

## Commit and Push Changes

Once everything has been updated, add and commit the changes.

    git add pom.xml geoserver/externals
    git commit -m "Updating geoserver externals ..."
    git push opengeo dev
    
    


