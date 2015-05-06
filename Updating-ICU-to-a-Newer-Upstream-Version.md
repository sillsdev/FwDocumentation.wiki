FieldWorks uses a custom fork of ICU. This document details the steps for updating the the version of ICU that FW uses to a newer version. FW's custom fork of ICU is hosted on [GitHub](https://github.com/sillsdev/icu4c). ICU's original repo is hosted using SVN. Git-Subversion Bridge is used to keep to mirror ICU's repo to the FW ICU repo on GitHub. The custom changes are contained in the *FieldWorks* branch. The ICU repo is a submodule in the FW's repo. In the following steps, all file paths are relative to the root of the FW repo.

##Steps for updating ICU
1. Update the ICU submodule in the FW repo:

	`git submodule update --init Lib/src/icu`
2. Navigate to the *Lib/src/icu* directory and checkout the *FieldWorks* branch:

	`git checkout FieldWorks`
3. Rebase the custom changes on top of the new ICU version branch. In the following example, the old version that FW is based on is 50.1 and the version that we are updating to is 54.1:

	`git rebase --onto release-54-1 release-50-1`
4. Resolve any conflicts that result from the rebase.
5. Register the submodule changes so they will be included in the commit:

	`git add Lib/src/icu`
6. Update the *IcuVersion* property in *Build/SetupInclude.targets*.
7. Update the version in the directory name of the *ICU_DATA* variable in *environ*.
8. Update the *ICU_VERSION* define in the *Include/IcuCommon.h* header file. This file should also be updated to include all ICU header files.
9. Update the *Version* constant in *Src/Common/COMInterfaces/IcuWrappers.cs*.
10. Update the *ICU_VERSION* variable in *Makefile*.
11. Create the *DistFiles/Icu<new ICU version\>* directory.
12. Generate *DistFiles/Icu<new ICU version\>/data/UnicodeDataOverrides.txt*. This is based on the overrides at http://scripts.sil.org/SILPUAassignments. Save the overrides to a text file and perform regex substitutions to get rid of the sample character column and make the delimiters semi-colons. There should be 13 or 14 semi-colons in each line; verify that UnicodeCharEditor, which customizes this file and does some format checking, can work with it successsfully.
13. Copy *nfc.txt* and *nfkc.txt* from *Lib/src/icu/source/data/unidata/norm2* to *DistFiles/Icu<new ICU version\>*.
14. If *UnicodeDataOverrides.txt* has not changed, then copy *nfcOverrides.txt* from *DistFiles/Icu<old ICU version\>/data* to *DistFiles/Icu<new ICU version\>/data*. If the *UnicodeDataOverrides.txt* file has changed, then this file needs to be regenerated. This can be done by copying *UnicodeDataOverrides.txt* file and performing a *Find and Replace* in *Visual Studio* using "^{[^;]*};[^;]*;[^;]*;{[^;]*};.*$" as the search pattern and "\1:\2" as the replace pattern. The *Find and Replace* should be performed using the regular expression option. Delete all blank lines or lines with zero after the colon.
15. If *UnicodeDataOverrides.txt* has not changed, then copy *nfkcOverrides.txt* from *DistFiles/Icu<old ICU version\>/data* to *DistFiles/Icu<new ICU version\>/data*. If the *UnicodeDataOverrides.txt* file has changed, then this file needs to be regenerated. This can be done by copying *UnicodeDataOverrides.txt* file and performing a *Find and Replace* in *Visual Studio* using "^{[^;]*};[^;]*;[^;]*;[^;]*;[^;]*;{[^;]*};.*$" as the search pattern and "\1:\2" as the replace pattern. The *Find and Replace* should be performed using the regular expression option. Delete all lines with nothing after ">;" then replace "\<.*\> " with nothing.
16. Delete the *DistFiles/Icu<old ICU version\>* directory.
17. All of the files in the *DistFiles/Icu<new ICU version\>/data* should be added to the commit.
18. Inform the person responsible for the overnight build machine, and the FW installer, about the filename changes, and about any changes to the list of executables. The build and installer will break if they are not similarly updated.  (The installer may pick up on the list of executables automatically.)  There may be additional changes needed for the Linux version of FieldWorks as well.