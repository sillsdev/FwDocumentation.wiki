To update our custom mono to a newer upstream version, you basically need to do the following steps:

* Fetch upstream mono
* Create a feature branch
* Merge upstream branch into our develop branch
* Create a new version number to make our custom mono unique
* Build and test locally
* Upload for review

More in detail this involves the following commands in a git-bash (on Windows) or terminal window:

### Fetch upstream mono

    cd fwrepo/mono
    git remote add upstream git://github.com/mono/mono.git
    git fetch upstream
    git checkout develop
    git pull origin

### Create a feature branch

    git start task develop mono-3.2

### Merge upstream tag into our develop branch

You can see the available tags with

    git tag -l

Then merge the desired tag into our develop branch. 

    git merge mono-3.2.1

You can probably make your life easier by using the 'recursive' merge strategy and favour the changes from the upstream branch:

    git merge -s recursive -X theirs mono-3.2.1

and resolve any conflicts. Review all changes that the merge introduced, especially the places where both ours and theirs introduced new code. Then commit the merge locally. Since it's a merge from upstream we ignore any whitespace issues.

    git commit --no-verify --message "Merge upstream tag 'mono-3.2.1' into develop"

Verify that the commit has a change-id appended. If not simply amend the commit and it will be added.

### Create a new version number to make our custom mono unique

We want our custom mono that have a unique version number so that MonoDevelop can distinguish our custom mono from the stock mono. Edit the file configure.in. Towards the top there's a line similar to

    AC_INIT(mono, [3.2.1],

that contains the version number (the exact syntax depends on the mono version, or rather the autotools version that is used). Change that to

    AC_INIT(mono, [3.2.1.1],

and commit the change:

    git add configure.in
    git commit -m "Increment our mono version number"

### Build and test locally

    git clean -dxf
    ./autogen.sh --prefix=/usr/local
    make
    sudo make install
    sudo cp -f /usr/local/bin/mono{,-real}
    sudo cp -f /usr/local/bin/mono-fw /usr/local/bin/mono

If you get any compilation errors because the merge introduced errors, it's easiest to move the increment version number commit out of the way (doing an interactive rebase to amend the merge commit would also be possible but is more complicated because it involves a merge conflict):

    git checkout -b tmp
    git checkout feature/mono-3.2.1
    git reset --hard HEAD^

You're now on the merge commit. Make the necessary changes and amend the merge commit. Then cherry-pick the increment version number commit and try the build again.

    git commit
    git cherry-pick tmp
    git branch -D tmp
    make

If everything compiled and installed successfully you should start FW and test that everything works.

### Upload for review

    git review

