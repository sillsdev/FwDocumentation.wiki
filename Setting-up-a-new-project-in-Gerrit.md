* Create a new project in Gerrit (in Gerrit UI: Projects->Create New Project). Inherit from `All-FieldWorks-Projects-Mirrored` if you want the repo to appear on github, otherwise from `All-FieldWorks-Projects` (You might have to temporarily change the `All-FieldWorks-Projects(-Mirrored)` and set it to `read-only` instead of `hidden`).  

    **NOTE:** Mirroring to github is recommended since that gives much better performance and also doesn't clog the bandwidth of the Gerrit server.

* In the Gerrit UI set the Project Options for the newly created project: Fast Forward Only, and activate the "Require Change-Id" checkbox. Enter a project description.

* Don't forget to change the `All-FieldWorks-Projects(-Mirrored)` back to `hidden` if you changed it before.

* Create the new repo locally on your machine. Create at least a `master` and a `develop` branch.

* Push the new repo to gerrit: 

        git push ssh://gerritusername@gerrit.lsdev.sil.org:59418/newproject.git refs/heads/master:refs/heads/master
        git push ssh://gerritusername@gerrit.lsdev.sil.org:59418/newproject.git refs/heads/develop:refs/heads/develop

* Add the new repo to the definitions for the initrepo script to `fwmeta/repodefs.config`. If the repo isn't mirrored on github you have to add the URL where the project can be fetched (`git://gerrit.lsdev.sil.org/newproject`).

* test the initrepo script with the new definitions:

         cd /c/fwrepo/
         fwmeta/initrepo --modify

    and then specify the new repo along with the other repos you had before.

* commit the change to `repodefs.config` and upload for review.

* If applicable set up two Jenkins build jobs for the changes submitted to the repo as well as the changes uploaded for review.
