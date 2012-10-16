* [Working on Features](#feature)
* [Cutting a Release](#release)
* [Hotfixes](#hotfix)
* [Fixing Older Versions](#support)

[JohnT suggestion: most of us will probably use the GUI tool or the command line, but not both. Would it be worth having two versions of this page?]

## Working on Features <a id="feature"/>

### Creating a feature branch

When starting work on a new feature, branch off from the `develop` branch. This will create a new branch `feature/FWR-1234`.

First make sure you are starting in the correct repository. The entire FieldWorks file set is split over several repositories. Open Git Gui. (One way to do this is to navigate in Windows Explorer to any file in your repository, right-click and select Git Gui.) In Git Gui, select Tools-->Feature-->Start. As argument pass the name of the feature: FWR-1234. Use the JIRA number of the task you're working on as name.

![Screenshot of starting a feature](pics/screenshot-gitgui_featstart.jpg)

JohnT: if you get a message something like this: "Branches 'develop' and 'origin/develop' have diverged.
And branch 'develop' may be fast-forwarded." you are probably working with an old version of the repo and need to get it again. AlistairI: To get it again, you may need to do all the following in Git Gui (or possibly a subset): Remote => Fetch from => origin; Branch => Checkout => develop; Merge => Local Merge => select Tracking Branch and origin/develop.

If everything succeeds you get the following screen:

![Screenshot when starting a feature is done](pics/screenshot-gitgui_featstart_done.jpg)

Alternatively you can do it on the command line:

    $ git flow feature start myfeature

### Implement Feature

After creating the feature branch you can implement the feature or fix the bug and commit locally:

On the context menu select “Git Commit Tool”. Review your changes in the diff pane, or by selecting Tools-->Visual Diff. Stage specific modified files to commit by clicking them and selecting Commit-->Stage To Commit, or stage all modified files for commit by selecting Commit-->Stage Changed Files To Commit. New files will also appear in the "Unstaged Changes" list an can be added similiarly. Enter a commit message (following the [guidelines](https://github.com/sillsdev/FwDocumentation/wiki/Coding-Standard)) and click Commit to commit the changes to your local repository.

![Screenshot of commit in git gui](pics/screenshot-gitgui-commit.jpg)

It is possible to ignore certain files or directories by adding the names to a `.gitignore` file (which gets checked in) or `.git/info/exclude` (for files that only I have on my machine; not checked in). See [this page](https://help.github.com/articles/ignoring-files) or read the [git help](http://www.kernel.org/pub/software/scm/git/docs/gitignore.html) for details.

Alternatively on the command line:

    (feature/myfeature) $ git commit -a

### Incorporating a finished feature

When you finish fixing the bug or implementing the feature, you can push the changes to Gerrit for code review:

Open Git Gui and select Tools-->Feature-->Submit for Code Review.

![Screenshot of submitting for review](pics/screenshot-gitgui-review.jpg)

Alternatively on the command line (as argument pass the name of the branch that these changes should eventually end up on, in the main repo):

    (feature/myfeature) $ git review develop

**IMPORTANT:** Once you have submitted code for review, you need to appoint a reviewer, or your changes will just sit there.  Ask someone to do a code review of your changes, in person or via the Gerrit web page. [JohnT: under the second block of information listing reviewers, you should see a box with an Add Reviewer button. If not, make sure you are signed in.]

#### Squash commits by rebasing

Multiple commits will appear as separate entries on the Gerrit page. It’s not uncommon for a feature to be implemented using a series of smaller, self-contained commits, since this helps in tracking down problems (eg with `git bisect`) and generally understanding the history. However, sometimes it’s more useful to “squash” all the commits into one big commit. This can be done with the following command before pushing to Gerrit:

Start Git Gui, select Tools-->Interactive Rebase. In the “Interactive Rebase” dialog select Local Branch: develop and press OK:

![Screenshot of rebase dialog](pics/Screenshot-gitguid-rebase.jpg)

This brings up your favorite editor with the list of the commits. Leave the first commit as “pick” and change all others to “squash” (or “fixup”). Save and close the editor window.

![Screenshot of editor after starting rebase](pics/Screenshot-gitgui-rebase2.jpg)

After a few moments the editor opens again and allows you to massage the commit message to your heart’s content. Be sure to leave exactly one Change-Id line in the commit message:

![Screenshot of editor with commit message](pics/Screenshot-gitgui-rebase3.jpg)

Interactive rebase is a very powerful feature of git, and allows you to make almost any change imaginable in your local branch before pushing to Gerrit or the main repo. This provides the confidence to commit things incrementally and early to your local branch, knowing that you can rearrange and restructure the commits later to provide a more sensible picture of your changes.

**NOTE:** after squashing commits you need to re-submit your feature for code review.

Alternatively on the command line:

    (feature/myfeature) $ git rebase -i develop

This brings up an editor with the list of the commits. Leave the first commit as “pick” and change all others to “squash”. After saving you get the commit editor where you can modify the commit message to your heart’s content. Be sure to leave exactly one Change-Id line in the commit message.

#### The review process

When you are appointed as the reviewer of a project, you should get an email with a link to the Gerrit page. The second-last block ("File Path...") lists the changes. Hot links offer ways to view the diffs. 
Very non-obviously, when you click a line NUMBER in one of the diff windows, you have the opportunity to insert an in-line comment. Other reviewers and the author will then be able to see your comments on the code in context. This is usually a good way to comment on particular issues. (Note that your comments are drafts until you publish them. This is done as part of the process of finalizing a review, as described below. If you want to publish comments without expressing a definite opinion on the change as a whole, the Review screen offers an option to just "Publish comments".)

When you have done commenting on code, click the Review button on the left just above the change list. The bottom block in the page that appears allows you to express your opinion of whether this change should proceed, be further reviewed, or be rejected (at least until problems are fixed). You should also write an overall comment if appropriate giving your reasons.

Todo: might be helpful to describe how to submit a modified change after fixing a problem pointed out by a reviewer.

Todo: what process do we follow if the reviewer and author disagree?

Todo: might be helpful to describe the recommended procedure for working on another issue while waiting for review (a) if it depends on the change just submitted for review, (b) if it does not (does it make a difference?)

#### Finishing feature

Jenkins verifies that the changes build and the tests pass. When the review is complete, click the button in Gerrit to submit the changes to `develop` in the main repo. Submitting is only possible if building the changes succeeded and code was approved by the reviewer. 

**Note:** Gerrit might say "Please rebase the change locally and upload again for review." This may be because there is a conflict it cannot resolve automatically. In Git Gui, select Tools => Rebase. That will then highlight any conflict. If there is a conflict, you can resolve it in various ways; and if you right-click on the conflicting text the context menu should help. When you have resolved the conflict, in Git Gui select Tools => Interactive Rebase (Continue). Finally, you will have to resubmit your feature for code review again, even if there was no conflict.

**Questions:**  
1. Is there a Command Line equivalent to the Gui Tools => Rebase?  
2. Is there a benefit to using the Gui Tools => Rebase (and Continue) over trying the Gerrit Rebase button?  
3. Once recently I had a 'hanging feature'. I submitted through Gerrit successfully, but when I did Finish, git didn't seem to recognize my feature branch name. I eventually had to do cmd line 'git branch -d {featurebranchname}'. Then that feature was no longer available in the Gui Branch => Checkout dialog (as expected). Any idea why that happened?  

Once the feature has been merged successfully into `develop`, you can finish the feature branch. This merges `feature/myfeature` into `develop`, deletes the `feature/myfeature` branch and syncs with the remote repo.

Open Git Gui. If necessary switch to the feature branch (Branch-->Checkout), then select Tools-->Feature-->Finish.

Alternatively on the command line:

    (feature/myfeature) $ git featfin myfeature

### Sharing a Feature

To share a feature so that others can contribute, you can publish the feature. This pushes the `feature/myfeature` branch to the remote repo.

Open Git Gui. If necessary switch to the feature branch (Branch-->Checkout), then select Tools-->Feature-->Publish.

Alternatively on the command line:

    $ git flow feature publish myfeature

Note: depending on the permissions in Gerrit, publishing a feature might not be possible until an administrator first creates the feature branch in Gerrit (Branch Name: `feature/myfeature`, Initial Revision: `develop`).

### Joining Work on a Feature

If someone else started work on a feature and you want to join working on it, the other person has to publish the feature first (see above). Then you can track the feature. Doing so will pull the `feature/myfeature` branch from the remote repo and set it up as tracking branch.

Open Git Gui. If necessary switch to the feature branch (Branch-->Checkout), then select Tools-->Feature-->Track and enter the name of the feature as argument.

Alternatively on the command line:

    $ git flow feature track myfeature

## Cutting a Release <a id="release"/>

### Creating a Release Branch

When it’s time to prepare a new release we create a new release branch. This creates a new branch `release/1.1`.

Open Git Gui, select Tools-->Release-->Start. As argument pass the name of the release: 1.1

Alternatively on the command line:

    $ git flow release start 1.1

Note: Before anyone can submit changes on this branch for code review on Gerrit, someone in Gerrit’s Administrator group needs to create the `release/1.1` branch on Gerrit (Branch Name: `release/1.1`, Initial Revision: `develop`).

### Sharing a Release Branch

To share a release branch so that others can contribute, you can publish the release branch. This pushes the branch `release/1.1` to the remote repo.

Open Git Gui. If necessary switch to the release branch (Branch-->Checkout), then select Tools-->Release-->Publish.

Alternatively on the command line:

    $ git flow release publish 1.1

Note: Depending on the permissions in Gerrit publishing a release might not be possible until an administrator first creates the release branch in Gerrit (Branch Name: `release/1.1`, Initial Revision: `develop`).

### Joining work on a Release Branch

If someone else already started a release branch and you want to join development on the release branch, you need to track the release branch on the remote repo. This pulls the branch `release/1.1` from the remote repo and sets it up as tracking branch.

Open Git Gui, select Tools-->Release-->Track. As argument pass the name of the release: 1.1

Alternatively on the command line:

    $ git flow release track 1.1

### Fixing Bugs in Release Branch

Then work on any necessary bug fixes in the release branch. When your changes are ready for code review push them to Gerrit. (If you get an error message “remote rejected” then probably the release branch hasn’t been created in Gerrit.)

Open Git Gui, select Tools-->Release-->Submit for Code Review.

Alternatively on the command line:

    (release/1.1) $ git review release/1.1

### Releasing the New Version

When you’re ready for release, the changes from the release branch need to be merged into the `master` and `develop` branches. First, make sure all pending changes for the release branch are either merged or abandoned in Gerrit. Then do the following:

Open Git Gui. If necessary switch to the Release branch (Branch-->Checkout), then select Tools-->Release-->Finish.

Alternatively on the command line:

    (release/1.1) $ git release 1.1

This syncs the `develop` and `master` branches with the remote repo, merges `release/1.1` into `master` and `develop`, creates a tag `1.1` on `master` and eventually pushes the branches and tag to the remote repo.

## Hotfixes <a id="hotfix"/>

Sometimes it is necessary to fix bugs for the latest already released version (1.1). The fixed version will be called 1.1.1. The expectation is that only few people work on this hotfix over a fairly short amount of time. Therefore we don’t create a separate branch on the remote repo. A hotfix is always for the latest released version.

### Creating a Hotfix Branch

Open Git Gui, select Tools-->Hotfix-->Start. As argument pass the name of the fixed version: 1.1.1

Alternatively on the command line:

    $ git flow hotfix start 1.1.1

This will create a new branch `hotfix/1.1.1` based on `master`.

### Fixing Bugs in Hotfix Branch

Then work on the bug fixes in the hotfix branch. When your changes are ready for code review push them to Gerrit:

Open Git Gui, select Tools-->Hotfix-->Submit for Code Review.

Alternatively on the command line:

    (hotfix/1.1.1) $ git review master

### Releasing the Patched Version

When the hotfix is ready, the changes from the hotfix branch need to be merged into both `master` and `develop`:

Open Git Gui. If necessary switch to the Hotfix branch (Branch-->Checkout), then select Tools-->Hotfix-->Finish.

Alternatively on the command line:

    (hotfix/1.1.1) $ git hotfin 1.1.1

This syncs the `develop` and `master` branches with the remote repo, merges `hotfix/1.1.1` into `master` and `develop`, creates a tag `1.1.1` on `master` and eventually pushes the branches and tag to the remote repo.

## Fixing Older Versions <a id="support"/>

When it becomes necessary to fix a bug in an older released version, we can create a Support branch. For example, suppose we recently released version 1.1 but then it’s decided that we also have to re-release 1.0 with a bugfix. The re-release will be 1.0.1.

### Creating the Support Branch

The support branch will be named after the base version we’re fixing, so in this case `support/1.0`. We base it on the tagged version `1.0`.

Open Git Gui, select Tools-->Support-->Start. As argument pass the name of the support branch (1.0) and the tag it is based on (1.0)

Alternatively on the command line:

    $ git flow support start 1.0 1.0

This will create a new branch `support/1.0` based on the tag `1.0`.

We also need to create a new branch in Gerrit for the support branch `support/1.0` (Branch Name: `support/1.0`; Initial Revision: `1.0`)

### Fixing Bugs in the Support Branch

Then work on the bug fixes in the support branch. When your changes are ready for code review push them to Gerrit:

Open Git Gui, select Tools-->Support-->Submit for Code Review.

Alternatively on the command line:

    (support/1.0) $ git review support/1.0

### Releasing the Patched Version

When the bugs are fixed and we can release a new version of 1.0, we have to tag the support branch and merge the changes onto the `develop` branch.

Open Git Gui. If necessary switch to the Support branch (Branch-->Checkout), then select Tools-->Support-->Finish. Pass the name of the new version (1.0.1) as argument.

Alternatively on the command line:

    (support/1.0) $ git supfin 1.0.1

This syncs the `develop` branch with the remote repo, creates a tag `1.0.1` on the `support/1.0` branch, merges `support/1.0` into `develop`, and eventually pushes the branches and tag to the remote repo.