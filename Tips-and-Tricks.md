## Using the Gerrit Sandbox

It is possible to upload changes to a personal sandbox on Gerrit. This way a change can be shared between machines and developers before it is ready for code review.

To upload a change to the personal sandbox:

    $ git push origin HEAD:refs/sandbox/mygerritusername/branchname

To list available sandboxes in _project_ for user _mygerritusername_:

    $ git ls-remote git://gerrit.lsdev.sil.org/project.git 'refs/sandbox/mygerritusername/*'

To delete a branch in the personal sandbox:

    $ git push origin :refs/sandbox/mygerritusername/branchname

To fetch a _branch_ from the personal sandbox of user _mygerritusername_ in _project_:

    $ git fetch git://gerrit.lsdev.sil.org/project.git refs/sandbox/mygerritusername/branch && git checkout FETCH_HEAD

If you want to create a local _branch_ from the fetched sandbox:

    $ git checkout -b branch FETCH_HEAD