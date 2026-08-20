# Current Documentation

is available in the [ReadMe](https://github.com/sillsdev/FieldWorks/blob/main/ReadMe.md) in https://github.com/sillsdev/FieldWorks/.

# Likely outdated documentation

This document describes the steps necessary to setup for development for a core developer. Unless you know that you fall into that category you may want to follow the steps in [Contributing to FieldWorks Development](Contributing to FieldWorks Development) instead.

The FieldWorks project consists of several git repos. To make setup easier we created several scripts in the `fwmeta.git` repo. Besides cloning the repos you'll also have to register with some services we use if you want to actively contribute to the project.

Any core developer should follow the steps in [Contributing to FieldWorks Development](https://github.com/sillsdev/FwDocumentation/wiki/Contributing-to-FieldWorks-Development) first and then perform the following steps:

1. [Register with services](#1-register-with-services)
2. [Request Permissions](#2-request-permissions)
3. [Upload ssh key](#3-upload-ssh-key)
4. [Rerun initrepo](#4-rerun-initrepo)

# 1. Register with services

## GitHub

FieldWorks development now takes place in https://github.com/sillsdev/FieldWorks/.

# 2. (Re)run `initrepo`

**Important:** `initrepo` in `fwmeta` is still tied to the decommissioned Gerrit server as of 2026-08-20, so it will not work. You're welcome to manually browse the repo for useful git hooks.

**Important:** before starting this step you MUST register your SSH key and obtain permission to be part of the project in Gerrit.

You will need to clone a copy of fwmeta. The easiest way to do this is:

    cd /c
    git clone https://github.com/sillsdev/fwmeta.git fwrepo

Start by running the `initrepo --reset` script. On Windows, open a Git Bash window. Then run the following commands:

    cd /c/fwrepo
    fwmeta/initrepo --reset

This will ask several questions and give the opportunity to specify the repos that you want to clone, as well as the branches you want to clone.

(If you get an immediate "permission denied" message you may not have uploaded your SSH key successfully. Another possibility is that the GitHub server has gone down, or your internet connection. Apparently "permission denied" is a generic message covering all cases where the server does not respond. If you get it at the "Installing Hooks" stage this may be because you failed to upload your public key to Gerrit. Installing hooks should ask for your SSH passphrase.)

(If you later need to get more projects or branches, you can execute `initrepo --modify` to make it give you a chance to change your answers. `initrepo --help` gives full details.) In order to see which branches you can get run the following commands in Git Bash:

    cd /c/fwrepo/fw
    git ls-remote     (this lists all branches and tags)
    cd ..
    fwmeta/initrepo --modify  (put in the branch you want to get, eg hotfix/8.1.3)
    cd fw
    git branch -a   (This will show 8.1.3 on remote)
    git checkout hotfix/8.1.3   (This will produce a local copy)

This did not allow bug fixes to be performed on hotfix/8.1.3 so resulted in the following error:

    git start task hotfix TryAnIssue
        fatal: Cannot setup tracking information; starting point 'origin/hotfix/8.1.3' is not a branch

To correct the problem the following commands were performed:
    
    git config --add remote.origin.fetch +refs/heads/hotfix/*:refs/remotes/origin/hotfix/*

and

    git config --add remote.origin.push +refs/heads/hotfix/*:refs/for/hotfix/*

If initrepo gets deleted which happens sometimes when it is run, then run the following:

    cd /c/fwrepo/fwmeta
    git checkout initrepo
    
    