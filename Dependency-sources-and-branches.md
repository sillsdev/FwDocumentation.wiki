This page is under construction. The intent is to tell you all the related projects that FieldWorks depends on, where to get the source for each project, which branch of each project you should build if you need to work on it with a particular branch of FieldWorks, and where you should download the appropriate artifact if you just need to use it. Where possible, instead of duplicating the information here, the page will give straightforward directions for getting current information.
There is some information that may be helpful in the FLEx source at Build/Agent/dependencies.config.

## Build target for downloads
There is a build target, implemented in Build/mkall.targets, called CopyDlls. This downloads all the dependent DLLs that are not checked in to DistFiles somewhere. It is the most accurate source for knowing what version of the artifacts is being downloaded for the current build.
