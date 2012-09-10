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

Alternatively you can follow the instructions for msysgit on the [git-flow wiki](https://github.com/nvie/gitflow/wiki/Windows). 

[JohnT: Instructions did not work well. It's not clear in any case whether we are supposed to follow the instructions in the MySysGit block, in the GitHub block, or all three blocks. I started trying to follow the MySysGit block. Says to install getopt.exe and gives a link, but the link doesn't lead to anywhere you can obviously download just that file. Tried downloading the main binary setup program but it doesn't seem to produce a getopt.exe. Found various getopt.exes in various places including the git-flow zip. But then it says to copy "libintl3.dll from the Dependencies package". I can't find any dependencies package anywhere. Aargh! Again, found several copies of libintl3.dll already floating around my disk...so tried copying both from git-flow/bin to C:\Program Files\Git\bin. For a wonder, this seemed to work: I was able to clone the git-flow repo. Then tried the contrib\msysgit-install.cmd. This fails, saying it can't find the MsysGit installation directory. The error message says to try giving the directory name on the command line. Tried adding "c:\Program Files (x86)\Git" to the command line. Now it says it didn't find getopt.exe. Tried copying the two files to C:\Program Files (x86)\Git\bin and executed contrib\msysgit-install.cmd "c:\Program Files (x86)\Git" again. This time it thinks it succeeded, and fwmeta/initrepo seems to get a little further...maybe I have it right...]

# Getting the git repos

Start by cloning the `fwmeta.git` repo and running the `initrepo` script. On Windows, open a Git Bash window. Then run the following commands. It is assumed that you will install the FieldWorks source code in subdirectories of `c:\fwrepo`. If you want to put it somewhere else or if you're running Linux you will have to adjust the commands accordingly:

    cd /c/
    git clone git://github.com/sillsdev/fwmeta.git fwrepo
    cd fwrepo
    fwmeta/initrepo

This will ask several questions and give the opportunity to specify the repos that you want to clone, as well as the branches you want to clone.

[JohnT: failed for me. After asking several questions this conversation followed:
> Initializing project fwmeta  
> Reinitialized existing Git repository in c:/fwrepo/.git/  
> Installing hooks:  
> The authenticity of host '[gerrit.lsdev.sil.org]:59418 ([172.16.1.6]:59418)' can't be established.  
> RSA key fingerprint is 8c:66:e0:e9:f4:f2:ea:90:25:0e:05:76:2b:c1:03:6f.  
> Are you sure you want to continue connecting (yes/no)? yes  
> Warning: Permanently added '[gerrit.lsdev.sil.org]:59418,[172.16.1.6]:59418' (RSA) to the list of known hosts.  
> Permission denied (publickey).  

I have no idea what to try next.

EB: This looks like you didn't upload your ssh key to Gerrit. See end of "[Contribute](https://github.com/sillsdev/FwDocumentation/wiki/Contribute)" document.]

The following two repos are essential if you make any changes to the FW source code: `FieldWorks` and `FwSampleProjects`.

You need at least the branches `master` and `develop`.
