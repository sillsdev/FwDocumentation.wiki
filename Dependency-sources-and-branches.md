This page is under construction. The intent is to tell you all the related projects that FieldWorks depends on, where to get the source for each project, which branch of each project you should build if you need to work on it with a particular branch of FieldWorks, and where you should download the appropriate artifact if you just need to use it. Where possible, instead of duplicating the information here, the page will give straightforward directions for getting current information.

There is some information that may be helpful in the FLEx source at Build/Agent/dependencies.config.

## Build target for downloads
There is a build target, implemented in Build/mkall.targets, called CopyDlls. This downloads all the dependent DLLs that are not checked in to DistFiles somewhere. It is the most accurate source for knowing what version of the artifacts is being downloaded for the current build. It uses targets downloadWindowsDlls and downloadLinuxDlls. Tracing through these you should be able to find the source. For example, in the current build, this line is part of downloadLinuxDlls:

    <DownloadFile Address="http://build.palaso.org/guestAuth/repository/download/bt267/.lastSuccessful/Chorus.exe"
        LocalFilename="$(fwrt)/Downloads/Chorus.exe"/>

There is also a comment (which you may or may not trust) saying that "bt267 specifies the chorus-precise64-WeSay1.4Mono build". (Most likely the comment is right, if it has been updated to describe the build actually used in the download.)

## Matching build targets to URLs

To check it, go to the page (e.g., http://build.palaso.org/viewType.html?buildTypeId=bt267). Near the top left of the page is the project name and branch.

To find one of the magic codes, go to http://build.palaso.org/overview.html. Select the project and then the branch. The string at the end of the page URL will be something like buildTypeId=bt267. The bt267 part is what you need to insert into an address like the above to get artifacts from that branch.

## Figuring out how TeamCity builds it.

### Repository and branch

If you have sufficient privileges on TeamCity (I don't think a guest login will show the link at all), then when you are on the page for a particular TC build there is a link in the top right called Edit Configuration Settings. This has all the details of the process used to build the artifacts. In particular, see section 2 Version Control Settings. Near the top left is "VCS root". There is an edit link. Click this. Here you will find all the basic information:

- Pull Changes from (e.g., http://hg.palaso.org/chorus)
- Default branch: (e.g., WeSay1.4Mono)

This tells you all you need to know to pull the source code used to build this set of artifacts and get on the right branch of that repository.

### Dependencies

Then next critical thing if you want to build it yourself is its dependencies (section 6). For example, among other things, chorus-precise64-WeSay1.4Mono build depends on  Palaso Library :: palaso-precise64-DefaultMono Continuous (last successful build). From that build, the Palaso.dll artifact (and several others) must be copied to lib/Release in the Chorus code. This tells you exactly which artifacts you need to download if you only need to build Chorus; if you want to build Palaso also, it tells you which TeamCity project to analyze to figure out how to get that.
