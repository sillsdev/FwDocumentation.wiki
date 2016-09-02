`$FWROOT` in the text below simply stands for the root directory of the FieldWorks source tree.

## Visual Studio 2013 ##

Install Visual Studio 2013.

Install the components you want. Definitely install Visual C++, Visual C# and the .NET Framework SDK.

## Using shared settings for ReSharper ##
If you have ReSharper installed this description assumes that it is version 6.1. You can download ReSharper from the Visual Studio Gallery: Open Visual Studio and choose Tools > Extensions and Updates...; then, click Online in the left navigation pane and search for ReSharper. ReSharper requires a license.

You'll find a R# settings file in `$FWROOT\FW.sln.DotSettings`. If you save your solution in VS as `$FWROOT\FW.sln` the shared settings will automatically be picked up.

Alternatively you can copy the file and give it the same name as your solution with an extension of `.sln.DotSettings`.

Or you can import the settings (select "Resharper/Manage Options", Import/Export Settings/Import from file).

However, the first option has the advantage that ReSharper will pick up any changes that might be made to the shared settings file.

## Set up fonts needed for Non-Roman test data

Install the piglatin font (by right-clicking on `$FWROOT/DistFiles/Graphite/pl/piglatin.ttf` and selecting _Install_).

## Set "Keep tabs" in Visual Studio Text Editor
`Tools->Options`
`Text Editor->All Languages->Tabs`
Select the "Keep tabs" radio option. 
(Tab size & indent size should both be 4)

## Create a solution to run FieldWorks
Open `C:\fwrepo\fw\Src\Common\FieldWorks\FieldWorks.csproj` in Visual Studio, and add existing projects to the solution. You will probably want the following, along with their associated Tests projects:
- `C:\fwrepo\fw\Src\Utilities\BasicUtils\BasicUtils.csproj`
- `C:\fwrepo\fw\Src\Utilities\BasicUtils\BasicUtilsTests\BasicUtilsTests.csproj`
- `C:\fwrepo\fw\Src\Common\COMInterfaces\COMInterfaces.csproj`
- `C:\fwrepo\fw\Src\Common\CoreImpl\CoreImpl.csproj`
- `C:\fwrepo\fw\Src\FDO\FDO.csproj`
- `C:\fwrepo\fw\Src\Common\Controls\FwControls\FwControls.csproj`
- `C:\fwrepo\fw\Src\FwCoreDlgs\FwCoreDlgControls\FwCoreDlgControls.csproj`
- `C:\fwrepo\fw\Src\FwCoreDlgs\FwCoreDlgs.csproj`
- `C:\fwrepo\fw\Src\Common\FwUtils\FwUtils.csproj`
- `C:\fwrepo\fw\Lib\src\SilUtils\SilUtils.csproj`
- `C:\fwrepo\fw\Src\TestUtils\TestUtils.csproj`
- `C:\fwrepo\fw\Src\Common\Controls\Widgets\Widgets.csproj`
- `C:\fwrepo\fw\Src\XCore\xCore.csproj`
- `C:\fwrepo\fw\Src\XCore\xCoreInterfaces\xCoreInterfaces.csproj`
- Any projects and dependencies you are working on, along with their Tests

Unfortunately, Visual Studio does not run well with all of our projects loaded, and will therefore be unable to successfully build your solution. You will need to build from the command line (see the [Building FieldWorks](Building-with-msbuild-or-xbuild) wiki page) or add the build script to your External Tools in Visual Studio.

## Add Build to External Tools (optional)
Click `Tools -> External Tools...`
Click Add.
    
    Title: Build FW RemakeFW
    Command: `\fwrepo\fw\Build\build.bat`
    Arguments: `/t:remakefw`
    Initial directory: `\fwrepo\fw\Build`

Select "Use Output window".

Click Add.

    Title: Build FW All
    Command: `\fwrepo\fw\Build\build.bat`
    Arguments: `/t:mkall`
    Initial directory: `\fwrepo\fw\Build`

Select "Use Output window".

Click Add.

    Title: Build FW Current Project
    Command: `\fwrepo\fw\Build\build.bat`
    Arguments: 
    Initial directory: `$(ProjectDir)`

Select "Use Output window".

You can also add `/property:action=test` to your External Tools, if you desire.