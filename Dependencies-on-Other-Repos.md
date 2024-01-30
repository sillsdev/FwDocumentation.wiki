Tasks related to the data model (LCM) or Send/Receive often require debugging and code changes to other repos which FLEx uses. This page intends to document which related projects that FieldWorks depends on, where to get the source (including the correct branch), and where to download the appropriate artifact if you just need to use it. Where possible, instead of duplicating the information here, the page will give straightforward directions for getting current information.

There is some information that may be helpful in the FLEx source at Build/Agent/dependencies.config.

## Build target for downloads
There is a build target, implemented in Build/mkall.targets, called CopyDlls. This downloads all the dependent DLLs that are not checked in to DistFiles somewhere. It is the most accurate source for knowing what version of the artifacts is being downloaded for the current build. It uses target downloadDlls, which in turn uses RestoreNuGetPackages. Tracing through these you should be able to find the source (ok, maybe not for the NuGet packages). For example, in the current build, this line is part of downloadDlls:

	<DownloadFilesFromTeamCity Address="http://build.palaso.org" BuildType="Chorus_Win32masterContinuous"
		VersionInfo="$(fwrt)/Src/MasterVersionInfo.txt" Artifacts="@(ChorusFiles)"
		DownloadsDir="$(DownloadsDir)" Condition="'$(UseLocalChorus)'!='Y'"/>

This downloads the artifacts from http://build.palaso.org/guestAuth/repository/download/Chorus_Win32masterContinuous/.lastSuccessful/<file name> or the latest pinned build for this version of FieldWorks, if any. Of course, a specified tag or query would take precedence.

There is also a comment (which you may or may not trust) saying that "bt267 specifies the chorus-precise64-WeSay1.4Mono build". (Most likely the comment is right, although it _is_ maintained by humans.)

## Matching build targets to URLs

To check it, go to the page (e.g., http://build.palaso.org/viewType.html?buildTypeId=bt267). Near the top left of the page is the project name and branch.

To find one of the magic codes, go to http://build.palaso.org/overview.html. Select the project and then the branch. The string at the end of the page URL will be something like buildTypeId=bt267. The bt267 part is what you need to insert into an address like the above to get artifacts from that branch.

## Figuring out how TeamCity builds it.

### Repository and branch

If you have sufficient privileges on TeamCity (a guest login will not show the link at all), then when you are on the page for a particular TC build there is a link in the top right called Edit Configuration Settings. This has all the details of the process used to build the artifacts. In particular, see section 2 Version Control Settings. Near the top left is "VCS root". There is an edit link. Click this. Here you will find all the basic information:

- Pull Changes from (e.g., https://github.com/sillsdev/chorus)
- Default branch: (e.g., WeSay1.4Mono)

This tells you all you need to know to pull the source code used to build this set of artifacts and get on the right branch of that repository.

### Dependencies

Then next critical thing if you want to build it yourself is its dependencies (section 6). For example, among other things, chorus-precise64-WeSay1.4Mono build depends on  Palaso Library :: palaso-precise64-DefaultMono Continuous (last successful build). From that build, the Palaso.dll artifact (and several others) must be copied to lib/Release in the Chorus code. This tells you exactly which artifacts you need to download if you only need to build Chorus; if you want to build Palaso also, it tells you which TeamCity project to analyze to figure out how to get that.

## Building Dependencies Locally

Normally, these libraries are downloaded as part of the FieldWorks build process, but if you are working on them, you can set up the FieldWorks build to use your local artifacts. 

### Clone

Clone all dependency libraries. It doesn't matter where you put them.

* https://github.com/sillsdev/liblcm branch master
* https://github.com/sillsdev/libpalaso branch master
* https://github.com/sillsdev/chorus branch master

### Setup to use local Nuget packages

1. Set up local Nuget repo
    * Create a folder <local_nuget_path> (for example `C:\localnugetpackages`) where locally-built nuget packages will be published
    * In Visual Studio click Tools > Options > Nuget Package Manager > Package Sources and add the folder created above as another source. (https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-visual-studio#package-sources)

2. Create an environment variable `LOCAL_NUGET_REPO` and set it equal to your <local_nuget_path> 

3. In each of the dependency libraries (palaso, chorus, lcm), check for the following target in the file Directory.Build.Targets. If it is not already there, add it:
   
 ```
    <Target Name="CopyPackage" AfterTargets="Pack" Condition="'$(LOCAL_NUGET_REPO)'!='' AND '$(IsPackable)'=='true'">
      <Copy SourceFiles="$(PackageOutputPath)/$(PackageId).$(PackageVersion).nupkg"
        DestinationFolder="$(LOCAL_NUGET_REPO)"/>
    </Target>
```

4. Create an external tool in Visual Studio (Tools > External Tools…) to pack and publish nuget packages:
    * Title: `Pack NuGet Packages`
    * Command: Path to MSBuild.exe inside Microsoft Visual Studio (The path is likely to be: `C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe`)
    * Arguments: `/t:pack`
    * Initial directory: `$(SolutionDir)`

### Build using local Nuget packages

After the initial local nuget packages setup, the following steps are needed each time you build. Note that is is important to handle palaso, chorus, lcm in the order listed:

1. Begin with clearing the cache.
    * Delete palaso, chorus, lcmodel files from:
      * `C:\Users\<username>\.nuget\packages\`
      * `<fieldworks_root>\packages\`
      * `<local_nuget_path>` – the folder you created for local nuget packages to be published

2. Handle libpalaso.
    * Pull latest libpalaso
    * Create a local branch called ‘localcommit’
    * Edit Readme.md and commit it locally (this ensures the version number increases)
    * Build palaso
    * Run Pack Nuget Packages tool
    * Confirm that libpalaso packages are published to <local_nuget_path>
      * e.g., SIL.Core.13.0.0-localcommit0070.nupkg
      * There should be 25 packages added

3. Handle chorus and lcm.
    * Pull latest chorus and lcm
    * Create local branches called ‘localcommit’
    * For both chorus and lcm, edit Readme.md and commit it locally (this ensures the version number increases)
    * Do a ‘Replace in Files’ for the libpalaso files (needed if the major version number has changed)
      * Replace: `12.0.0-*` (or whatever the major version number for libpalaso is in chorus/lcm)
      * With: `13.0.0-*` (or whatever the major version number for libpalaso is in the new palaso version; the * tells it to use the newest minor version associated with that major version number)
      * Look in: `<chorusroot>\src\` and `<lcmroot>\src\`
      * File type: `*.csproj`
    * Build chorus; build lcm
    * Confirm that the version number of palaso package SIL.Core[...] in `c:\Users\<username>\.nuget\packages\` matches the version number of the palaso nuget packages published in <local_nuget_path>.
    * Run Pack Nuget Packages tool for chorus and for lcm
    * Confirm that chorus and lcm packages are published to <local_nuget_path>
      * e.g., SIL.Chorus.App.6.0.0-localcommit0040.nupkg
      * There should be 6 packages added for chorus
      * e.g., SIL.LCModel[...].nupkg
      * There should be 9 packages added for lcm

4. Handle FieldWorks.
    * Pull latest fieldworks
    * In mkall.targets change from: 
      * `<ChorusNugetVersion>OLD_VERSION_NUMBER</ChorusNugetVersion>`
      * `<PalasoNugetVersion>OLD_VERSION_NUMBER</PalasoNugetVersion>`
      * `<LcmNugetVersion>OLD_VERSION_NUMBER</LcmNugetVersion>`
    * To:
      * `<ChorusNugetVersion>NEW_VERSION_NUMBER</ChorusNugetVersion>`
      * `<PalasoNugetVersion>NEW_VERSION_NUMBER</PalasoNugetVersion>`
      * `<LcmNugetVersion>NEW_VERSION_NUMBER</LcmNugetVersion>`
    * In packages.config do an Edit -> Find and Replace -> Quick Replace to update the old version numbers with the new version numbers
    * Build Fieldworks

_NOTE: For subsequent builds, when clearing the cache, if you delete ALL files related to palaso, chorus, lcmodel from the folders listed in Step 1, you should be able to build without needing to make new commits to change the version numbers_

***
## Previous local build process 

### Specify locations

The first time you build FieldWorks, the build will ask whether you would like to use local artifacts and, if so, where to find them (e.g. `C:\fwrepo\liblcm\artifacts\Debug`). You can always change your mind by running `build /t:UpdateDevelopmentPropertiesFile` or by editing or deleting `$(fwrt)/Build/LibraryDevelopment.properties`. See the [FLExBridge ReadMe](https://github.com/sillsdev/flexbridge#readme) also.

Paths to specify will be something like

* C:\fwrepo\liblcm\artifacts\Debug
* C:\fwrepo\libpalaso\output\Debug (or DebugMono)
* C:\fwrepo\chorus\output\Debug (or DebugMono)



### Built-in Local Dependency Build Process
Building and using dependencies can be mostly automated and used for building FieldWorks.

* Install XML::Simple for Perl.

      Windows: Strawberry Perl includes XML::Simple (http://strawberryperl.com/)
      Linux: Use the CPAN shell through a shell:
        shell> perl -MCPAN -e shell
        cpan> install XML::Simple

* Download dependency dependencies. To download build dependencies for liblcm, libpalaso, and chorus: in the FieldWorks Build directory, run

      OBSOLETE: perl DownloadLibraryDependencies.pl (this file no longer exists)

* Build your local dependency repositories

      Windows:
        build /t:LocalLibrary /p:Platform=x64
      Linux: (with Mono 5 and .NET Core SDK)
        msbuild /t:LocalLibrary

### Debugging
- Open the project you want to debug in Visual Studio (If needed, you can load Chorus and Palaso projects into the FLExBridge solution)
- Start FLExBridge by choosing an item from the Send/Receive menu in FLEx
- In Visual Studio, choose Debug > Attach to Process...
Note: When debugging a problem that occurs before the UI appears, e.g. initting l10n, uncomment the first line of the FLExBridge Program.cs Main method to show a message box, giving an opportunity to attach the debugger before anything interesting happens.
- If your breakpoints aren't breaking in library projects (Palaso, Chorus, LibLCM, etc.) because "no symbols are loaded", choose Debug > Options... and disable `Enable Just My Code`.

## Example

As an example, here's what I deduced on August 16, 2013 about how to build the right version of FlexBridge to go with the develop branch of FieldWorks on Linux. First, Randy told me I need the default branch of FlexBridge. (Where could I have determined that??). I'm using a 64-bit version of Precise (telling my age here, I know), so that means the FLEx Bridge-develop-Precise64-Continuous TC task. Configuration of that tells me to get the FlexBridge code from https://github.com/sillsdev/flexbridge and check out the develop branch.

Next, it tells me I need to get several things from FLEx Bridge-default :: Flex Bridge-Alpha-Chorus-Precise64 Continuous: Autofac.dll, Mercurial-i686.zip, Mercurial-x86_64.zip  (to lib/common); Chorus.exe, LibChorus.dll, ChorusMerge.exe, and LibChorus.TestUtilties.dll to llib/{Release/Debug}Mono.
Also, from  FLEx Bridge-default :: Flex Bridge-Alpha-Palaso-Precise64 Continuous I need Palaso.dll, Palaso.TestUtilities.dll, PalasoUiWindowsForms.dll, and Palaso.Lift.dll to lib/{ReleaseDebug}Mono.

Helpprovider :: Helpprovider provides Vulcan.Uczniowie.HelpProvider.dll=>lib/common

IPC Library :: IPC-Precise64 provides IPCFramework.*=>lib/ReleaseMono

L10NSharp :: L10NSharp Mono continuous provides L10NSharp.dll=>lib/common

Libraries :: icucil-win32-default Continuous provides icu*.dll=>lib/ReleaseMono

Now, I very likely need to debug into Chorus, also. Following the link to FLEx Bridge-default :: Flex Bridge-Alpha-Chorus-Precise64 Continuous and the same process shows me that this code comes from https://github.com/sillsdev/chorus branch FlexBridgeAlpha. It needs the same Palaso, HelpProvider, L10NSharp, and ICU stuff as FlexBridge itself.

When I make changes to FLExBridge or Chorus, I can commit them to my own branch or fork, then submit a pull request for others to review.

# Alternatives

Dependent libraries can also be built, and have their artifacts copied over to FW, via other means. C# files from these projects can then be opened in VSCode, have breakpoints set, and they should break when VSCode debugs FW.

## libpalaso

    cd ~/projects/libpalaso

    # Determine appropriate output artifacts to copy to FW and FB
    # by considering .csproj filenames.
    projects=$(for csproj in $(find -name \*csproj); do 
      basename $csproj \
        | perl -p -e 's/\.csproj$//' \
        | perl -p -e 's/\.Tests$//'
    done | sort -u )

    # Build and copy the artifacts to FW and FB.
    build/build \
      && for target in \
        ~/fwrepo/fw/Output/Debug \
        ~/fwrepo/flexbridge/output/DebugMono \
        ~/fwrepo/flexbridge/lib/DebugMono; do
        for projectName in ${projects}; do
          cp output/DebugMonoStrongName/${projectName}* "${target}"
        done
      done

***
