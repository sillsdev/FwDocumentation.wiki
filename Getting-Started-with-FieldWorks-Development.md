The FieldWorks project consists of several git repos. To make setup easier we created several scripts in the `fwmeta.git` repo. Besides cloning the repos you'll also have to register with some services we use if you want to actively contribute to the project.

The following steps are required for setting up for FieldWorks development:

1. [Register with services](#register)
2. [Request Permissions](#permissions)
3. [Install Required Software](#installation)
4. [Upload ssh key](#sshkey)
5. [Get the git repos](#clone)

# 1. Register with services <a id="register"/>

## Gerrit

You should register with our Gerrit [code review server](https://gerrit.lsdev.sil.org).

Gerrit uses OpenID for authentication; you can use your existing Google account for that, or create an account with another [OpenID](http://openid.net/get/) provider and enter the URL of your OpenID. If your OpenID provider supports it you should enter an **https** version of the URL otherwise you might get a warning from your browser.

Once you've registered an OpenID, you will be asked to choose a user name. It's preferable to use **firstname_lastname** in all lowercase characters. You should also set a real name, which is what other users will see in the UI.

You can also register a preferred email address (eg `@sil.org`) that's different from the one that may be associated with your OpenID. If you have problems with the link that you are sent for validating your email address, try viewing the email in webmail since some email client programs may mangle the long, cryptic URLs that are sent.

## GitHub (optional)

In order to be able to modify the documentation on the [wiki on GitHub](https://github.com/sillsdev/FwDocumentation/wiki) you need a GitHub account. 

## Jenkins (optional)

In order to be able to restart or kill stuck builds, you need to create an account on our Jenkins continuous integration server. Again, your username should be **firstname_lastname** in all lowercase characters. Further instructions will be sent on request by sending an email to _gerrit at sil.org_.

Alternatively, you can just contact a Jenkins administrator for help when the need arises. Build results can be viewed on our [public Jenkins server](http://jenkins.lsdev.sil.org) without being logged in.

# 2. Request Permissions <a id="permissions"/>

After creating accounts on Gerrit, GitHub, and Jenkins please send an email to _gerrit at sil.org_ telling your usernames on these three services so that you can be given the correct permissions.

# 3. Install Required Software <a id="installation"/>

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

#### Set Git Bash options
The first time you start Git Bash, you will want to enable paste. Click the icon in the upper-left corner of the window and choose **Properties**. In the **Options** tab, make sure the **Edit Options** checkbox on the right side labeled **QuickEdit Mode** is checked. Then when you are using Gerrit and you use the little clipboard icon to copy a git command to the Windows clipboard, you can enter it in Git Bash by _right-clicking_ in the window.

### Installation of git-flow

Download the [zip file](https://github.com/downloads/sillsdev/fwmeta/git-flow.zip) and extract it into `C:\Program Files\Git` (on Windows 7 64-bit: `C:\Program Files (x86)\Git`). **NOTE:** you might have to run the zip program as administrator.

Alternatively you can follow the instructions for msysgit on the [git-flow wiki](https://github.com/nvie/gitflow/wiki/Windows). You want the instructions in the middle section of the linked document, under the heading MsysGit...ignore the following section that gives variations for GitHub. They are not terribly clear, especially about how to get the required getopt.exe and libintl3.dll or where to put them. One place to get them is the [git-flow.zip package](https://github.com/downloads/sillsdev/fwmeta/git-flow.zip) mentioned above. For 64-bit Windows, just put these two files in C:\Program Files (x86)\Git\bin. Also for 64-bit windows, you need to modify the contrib command: use 

`contrib\msysgit-install.cmd "c:\Program Files (x86)\Git"`

In general, anything in the instructions that mentions "Program Files" needs to be changed to "Program Files (x86)" for 64-bit Windows. I (JohnT) don't recall an exception to this, but I may have missed one.

# 4. Upload ssh key <a id="sshkey"/>

Uploading changes to Gerrit is done through ssh. Gerrit needs to know your public key for identification. This means that you have to create and upload an ssh key. If you are setting up on more than one computer, it is OK (and more secure, Eberhard says) to make a new one for each computer.

When you have git installed run `git gui` (on the Windows Start Menu, choose Programs > Git > Git GUI, or run `git gui` in a terminal in Linux). Choose Help > Show SSH Key and click on the click the _Generate Key_ button. When the key is generated click on the _Copy To Clipboard_ button. Then log in to [Gerrit](https://gerrit.lsdev.sil.org) and go to `Settings`, `SSH Public Keys` tab. Click the `Add Key` button and paste your SSH key from the clipboard.

To verify your SSH key is working correctly, open a terminal window (on Windows: git bash window) and connect to Gerrit's SSHD port (replacing _firstname_lastname_ with your gerrit username):

    $ ssh -p 59418 firstname_lastname@gerrit.lsdev.sil.org

        ****    Welcome to Gerrit Code Review    ****

        Hi Firstname Lastname, you have successfully connected over SSH.
        
        Unfortunately, interactive shells are disabled.
        To clone a hosted Git repository, use:

        git clone ssh://firstname_lastname@gerrit.lsdev.sil.org:59418/REPOSITORY_NAME.git

    Connection to gerrit.lsdev.sil.org closed.

This might ask if you want to continue because it doesn't recognize Gerrit's public key (fingerprint of Gerrit's public key is `8c:66:e0:e9:f4:f2:ea:90:25:0e:05:76:2b:c1:03:6f`). Answer yes to add the key to the list of authorized keys.

# 5. Getting the git repos <a id="clone"/>

**Important:** before starting this step you MUST register your SSH key and obtain permission to be part of the project as described above.

Start by cloning the `fwmeta.git` repo and running the `initrepo` script. On Windows, open a Git Bash window. Then run the following commands. It is assumed that you will install the FieldWorks source code in subdirectories of `c:\fwrepo`. If you want to put it somewhere else or if you're running Linux you will have to adjust the commands accordingly:

    cd /c/
    git clone git://github.com/sillsdev/fwmeta.git fwrepo
    cd fwrepo
    fwmeta/initrepo

This will ask several questions and give the opportunity to specify the repos that you want to clone, as well as the branches you want to clone.

The following two repos are essential if you make any changes to the FW source code: `FieldWorks` and `FwSampleProjects`.

You need at least the branches `master` and `develop`.

(If you get an immediate "permission denied" message you may not have uploaded your SSH key successfully. Another possibility is that the GitHub server has gone down, or your internet connection. Apparently "permission denied" is a generic message covering all cases where the server does not respond. If you get it at the "Installing Hooks" stage this may be because you failed to upload your public key to Gerrit. Installing hooks should ask for your SSH passphrase.)

(If you later need to get more projects or branches, you can execute `initrepo --modify` to make it give you a chance to change your answers. `initrepo --help` gives full details.)
