## New librepo version

1) Bump version

    vim VERSION.cmake

2) Commit the change

    git commit VERSION.cmake -m "Bump to X.Y.Z"

3) Push the change

    git push

4) Add a tag

    git tag -a librepo-X.Y.Z COMMIT_HASH

5) Write a tag description

    vX.Y.Z
    - Changelog entry A
    - Changelog entry B


6) Push the tag

    git push --tags


## Fedora package

### Prep

Clone fedora repo for librepo package.

    mkdir ~/fedora-scm
    cd ~/fedora-scm
    fedpkg clone librepo

### Update

Make sure that your fedora librepo's git is up to date.

    cd ~cd/fedora-scm/librepo
    fedpkg switch-branch master  # Master branch is rawhide
    fedpkg pull

Prepare a tarball & try to build the package locally.

    cd git/librepo
    utils/cleanup.sh       # Remove old artefacts (tarballs, rpm packages, etc.)
    utils/make_tarball.sh  # Prepare a tarball from current local git revision
    utils/make_rpm.sh      # (Optional) Build librepo package locally (this step includes the previous one)
                           # Note: This step requires librepo.spec in the checkout dir

Add your changes (use your own paths).

    fedpkg new-sources ~/git/librepo/librepo-XXXXXX.tar.xz
    cp ~/git/librepo/librepo.spec .  # Copy the spec used for local build

Review the changes, commit & push them

    fedpkg diff
    fedpkg commit -m "Update to X.Y.Z" -p

Build the package in Koji

    fedpkg build

Optionally update other branches (fedora or EPEL versions as well)

    fedpkg switch-branch fXX
    git merge master  # Merge changes from the master branch (rawhide)
    fedpkg push
    fedpkg build
    fedpkg update

Tips

    koji build f23 --scratch librepo-X.Y.Z.fcBB.src.rpm    # Sratch build for Fedora 23
    koji build dist-6E-epel --scratch librepo-X.Y.Z.fcBB.src.rpm    # Sratch build for EPEL for RHEL 6
    koji build epel7 --scratch librepo-X.Y.Z.fcBB.src.rpm  # Sratch build for EPEL for RHEL 7
