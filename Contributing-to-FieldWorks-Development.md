Thanks for your interest in contributing to the FieldWorks development!

## Ways to Contribute
 
There are several ways you can contribute to the development of FieldWorks:

* [Contributing code](#code)
* Testing alpha and beta versions

## Getting started with contributing changes <a id="code"/>

The FieldWorks project consists of several git repos. To make setup easier we created several scripts in the `fwmeta.git` repo.

The following steps are required for setting up for FieldWorks development:

1. [Install Required Software](#install)
2. [Getting the git repos](#clone)
3. [Install dependencies](#dependencies)
4. [Set the Registry Key] (#registry)
5. [Build FieldWorks](#building)

### 1. Install Required Software <a id="install"/>

The following tools are required for FieldWorks development:

* git
* On Windows you also need Visual Studio 2010 (You might be able to use the Visual Studio Express editions). See [Set Up Visual Studio for FieldWorks Development on Windows](Set-Up-Visual-Studio-for-FieldWorks-Development-on-Windows).
* On Linux you need to install additional packages. That is easiest done with the included scripts (see below).

#### Linux

Please install a recent version of **git** (> 1.7.4) with your package manager.

#### Windows
##### Installation of Git

Download the latest version of msysgit (something like Git-1.7.11-preview20120710.exe). Install it including the git-cheetah extension (in "Select Components" dialog select **"Windows Explorer integration"/"Advanced context menu (git-cheetah plugin)"**).

On the dialog "Adjusting your PATH environment" you can select any option you want - "Use Git Bash only" is sufficient unless you want to run git commands from the windows command prompt.

On the dialog "Configuring the line ending conversions" select **"Checkout Windows-style, commit Unix-style line endings"**.

##### Set Git Bash options

The first time you start Git Bash (on Windows), you will want to enable paste. Click the icon in the upper-left corner of the window and choose Properties. In the Options tab, make sure the Edit Options checkbox on the right side labeled QuickEdit Mode is checked. Then when you are using Gerrit and you use the little clipboard icon to copy a git command to the Windows clipboard, you can enter it in Git Bash by right-clicking in the window.

If you are running with user access control enabled, you will need to run git bash as an administrator in order for it to be able to save this setting.

### 2. Getting the git repos <a id="clone"/>

Start by cloning the `fwmeta.git` repo and running the `fwmeta/initrepo` script. On Windows, open a Git Bash window. Then run the following commands. It is assumed that you will install the FieldWorks source code in subdirectories of `c:\fwrepo`. If you want to put it somewhere else or if you're running Linux you will have to adjust the commands accordingly:

    cd /c/
    git clone git://github.com/sillsdev/fwmeta.git fwrepo
    cd fwrepo
    fwmeta/initrepo

(Note that you must run `fwmeta/initrepo` from `fwrepo`, not `fwrepo/fwmeta`.) The initrepo script will ask several questions and give the opportunity to specify the repos that you want to clone, as well as the branches you want to clone.

The following two repos are essential if you make any changes to the FW source code: `FieldWorks` and `FwSampleProjects`.

You need at least the branches `master` and `develop`.

If you later need to get more projects or branches, you can execute `fwmeta/initrepo --modify` to make it give you a chance to change your answers. `fwmeta/initrepo --help` gives full details.

### 3. Install dependencies <a id="dependencies"/>

On Linux you'll have to install additional packages. You'll have to add some non-standard repositories:

    cd /tmp
    wget -O - http://packages.sil.org/sil.gpg | sudo apt-key add -
    wget -O - http://linux.lsdev.sil.org/downloads/sil-testing.gpg | sudo apt-key add -
    sudo add-apt-repository "deb http://packages.sil.org/ubuntu $(lsb_release -sc) main"
    sudo add-apt-repository "deb http://linux.lsdev.sil.org/ubuntu $(lsb_release -sc) main"
    sudo add-apt-repository "deb http://linux.lsdev.sil.org/ubuntu $(lsb_release -sc)-experimental main"

If you use Debian instead of Ubuntu then you'll have to replace `ubuntu` with `debian`, e.g.

    sudo add-apt-repository "deb http://packages.sil.org/debian $(lsb_release -sc) main"

The additional packages can be installed by running the provided script:

    cd fwrepo/fw/Build/Agent
    ./install-deps

While running `./install-deps`, a couple of times you will see a license agreement. Tab to highlight the `OK` button (it doesn't look much like a button... just OK surrounded by angle brackets...) and hit `Enter` to accept and continue.

See [linux.lsdev.sil.org/wiki/index.php/Set_up_new_FieldWorks_development_workstation](http://linux.lsdev.sil.org/wiki/index.php/Set_up_new_FieldWorks_development_workstation) for more information (e.g., on setting up MonoDevelop).

If you're new to Linux you might also want to install synaptic, a package manager. Get it by executing the command line

    sudo apt-get install synaptic

JohnT added the following notes after doing this once...sorry I didn't keep sufficiently detailed notes to do a good job of this, please enhance it if you can.

At some point in the process I needed the package at http://packages.sil.org/. Right-click to download the link...todo: do what with it?

### 4. Set the Registry Key <a id="registry"/>

#### Windows x64

If you have not installed FieldWorks using an installer, you will need to create the following registry keys for certain unit tests to pass and possibly for dialogs to work, and to access FlexBridge (bridge to Chorus, used for collaboration features):

    [HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\SIL\FieldWorks]
    
    [HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\SIL\Flex Bridge\8]
    "InstallationDir"="C:\path-to-flexbridge-repo\output\Debug"

#### Windows x86

The first key may not be required; for others, omit `Wow6432Node\` from all keys (I'm pretty sure--does anybody even use 32-bit machines anymore?)

#### Linux

Mono simulates a registry for FieldWorks installations at `~/.config/fieldworks/registry` (`~/fwrepo/fw/Output_x86_64/registry` for debug builds; wiped on remake).  Or, you can define an environment variable `FLEXBRIDGEDIR=/path-to-flexbridge-repo/output/DebugMono`; don't forget to export or add to your run configuration in MonoDevelop.

### 5. Build FieldWorks <a id="building"/>

#### Linux

On Linux you'll have to build mono and related projects first:

    sudo -v
    for repo in libgdiplus mono mono-basic gtk-sharp; do
      cd ~/fwrepo/mono/$repo
    
      # use ccache
      export PATH=/usr/lib/ccache:/usr/local/bin:$PATH
      MONO_PREFIX=/usr/local
    
      AUTOGEN_CMD="./autogen.sh"
      if [ $repo = "gtk-sharp" ]; then
        AUTOGEN_CMD="./bootstrap-2.12"
      fi
    
      [ -e configure ] || NOCONFIGURE=1 $AUTOGEN_CMD
      ./configure --prefix=$MONO_PREFIX
      make && sudo make install
    done

Create mono wrapper script. This helps debugging and running the app in MonoDevelop.

    cd $(mktemp -d)
    wget http://linux.lsdev.sil.org/downloads/fieldworks-dev/mono-fw
    sudo cp mono-fw /usr/local/bin
    sudo chmod +x /usr/local/bin/mono-fw
    TRASH=$(mktemp mono-real-trashed-XXXXX)
    echo If present, existing /usr/local/bin/mono-real file being preserved as $TRASH
    sudo mv /usr/local/bin/mono-real $TRASH || true
    sudo cp -a /usr/local/bin/mono{,-real}
    sudo cp -a /usr/local/bin/mono-fw /usr/local/bin/mono

For detailed instructions see [Set up new FieldWorks development workstation](http://linux.lsdev.sil.org/wiki/index.php/Set_up_new_FieldWorks_development_workstation).
#### Linux and Windows

See the [Building FieldWorks](Building-with-msbuild-or-xbuild) wiki page.

## Contributing Code
### General remarks

For developers we ask that you write NUnit tests for any new functionality and when modifying existing code - in other words: always. This will give you an insight beyond what the documentation states about the class. Then you should implement the code.

This is useful because once you submit the code it will help others not introduce problems in code that you depend on. And if the code needs to be maintained and extended it will assist us in not breaking existing functionality that is implemented.

You should make sure that all tests pass. Then these tests can be directly integrated into our build system.

Please also have a look at our [Coding Standard](Coding-Standard). Note that our coding format is different from the default style from Visual Studio.

### Contributing changes

We welcome any contribution. For new people we ask that you send your patch by email to _gerrit at sil dot org_ (patch should be prepared by running `git format-patch`), or by cloning the FieldWorks repo and submitting a pull request. This is so that we get to know you.

People we know well might be asked to join the core development team. They have to follow [some additional setup steps](Getting-Started-for-Core-Developers) and follow our [Git/Gerrit/Jenkins workflow](Workflow-Overview).

#### Workflow for sending patch by email

* make code changes and test locally
* do a full `remakefw` and make sure all tests pass (`build /t:remakefw /p:action=test`)
* commit the change locally
* format the patch (`git format-patch -1`)
* send email with the patch to _gerrit at sil dot org_