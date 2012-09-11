The FieldWorks project consists of several git repos. To make setup easier we created several scripts in the `fwmeta.git` repo.

# Requirements
The following tools are required for FieldWorks development:
* git
* git-flow

## Linux
Please install a recent version of **git** (> 1.7.4) with your package manager.

You can use your package manager to install **git-flow** as well if a package is provided. Otherwise you might be able to download the Precise package if you're on Ubuntu/Debian. Or you can follow the instructions on the [gitflow wiki](https://github.com/nvie/gitflow/wiki/Installation).

## Windows
### Installation of Git
Download the latest version of [msysgit](http://code.google.com/p/msysgit/downloads/list) (something like [Git-1.7.11-preview20120710.exe](http://code.google.com/p/msysgit/downloads/detail?name=Git-1.7.11-preview20120710.exe&can=2&q=)). Install it including the git-cheetah extension (in "Select Components" dialog select **"Windows Explorer integration"/"Advanced context menu (git-cheetah plugin)"**).

On the dialog "Adjusting your PATH environment" you can select any option you want - "Use Git Bash only" is sufficient unless you want to run git commands from the windows command prompt.

On the dialog "Configuring the line ending conversions" select **"Checkout Windows-style, commit Unix-style line endings"**.


### Installation of git-flow

Download the [zip file](https://github.com/downloads/sillsdev/fwmeta/git-flow.zip) and extract it into C:\Program Files\Git. 

[JohnT: Did not work for me (on Windows 7 64 bit). Default zip program will not extract to Program files. Extracting elsewhere and copying also does not work. The files end up there but fwmeta/initrepo does not find them. Copying to program Files (x86) also did not work.]

Alternatively you can follow the instructions for msysgit on the [git-flow wiki](https://github.com/nvie/gitflow/wiki/Windows). You want the instructions in the middle section of the linked document, under the heading MsysGit...ignore the following section that gives variations for GitHub. They are not terribly clear, especially about how to get the required getopt.exe and libintl3.dll or where to put them. One place to get them is the [git-flow.zip package](https://github.com/downloads/sillsdev/fwmeta/git-flow.zip) mentioned above. For 64-bit Windows, just put these two files in C:\Program Files (x86)\Git\bin. Also for 64-bit windows, you need to modify the contrib command: use 

contrib\msysgit-install.cmd "c:\Program Files (x86)\Git"

In general, anything in the instructions that mentions "Program Files" needs to be changed to "Program Files (x86)" for 64-bit Windows. I (JohnT) don't recall an exception to this, but I may have missed one.

# Getting the git repos

Important: before starting this step you MUST register your SSH key and obtain permission to be part of the project as described [in the Contribute page](https://github.com/sillsdev/FwDocumentation/wiki/Contribute).

Start by cloning the `fwmeta.git` repo and running the `initrepo` script. On Windows, open a Git Bash window. Then run the following commands. It is assumed that you will install the FieldWorks source code in subdirectories of `c:\fwrepo`. If you want to put it somewhere else or if you're running Linux you will have to adjust the commands accordingly:

    cd /c/
    git clone git://github.com/sillsdev/fwmeta.git fwrepo
    cd fwrepo
    fwmeta/initrepo

This will ask several questions and give the opportunity to specify the repos that you want to clone, as well as the branches you want to clone.

The following two repos are essential if you make any changes to the FW source code: `FieldWorks` and `FwSampleProjects`.

You need at least the branches `master` and `develop`.

(If you get an immediate "permission denied" message you may not have uploaded your SSH key successfully. Another possibility is that the GitHub server has gone down, or your internet connection. Apparently "permission denied" is a generic message covering all cases where the server does not respond.)
