# Set Up Visual Studio for FieldWorks Development on Windows #

`$FWROOT` in the text below simply stands for the root directory of the FieldWorks source tree.

## Visual Studio 2010 ##

Install Visual Studio 2010.

Install the components you want. Definitely install Visual C++, Visual C# and the .NET Framework SDK.

## Using shared settings for ReSharper ##
If you have ReSharper installed this description assumes that it is version 6.1.

You'll find a R# settings file in `$FWROOT\FW.sln.DotSettings`. If you save your solution in VS as `$FWROOT\FW.sln` the shared settings will automatically be picked up.

Alternatively you can copy the file and give it the same name as your solution with an extension of `.sln.DotSettings`.

Or you can import the settings (select "Resharper/Manage Options", Import/Export Settings/Import from file).

However, the first option has the advantage that ReSharper will pick up any changes that might be made to the shared settings file.

## Setup fonts needed for Non-Roman test data

Install the piglatin font (by right-clicking on `$FWROOT/DistFiles/Graphite/pl/piglatin.ttf` and selecting _Install_).

## Set "Keep tabs" in Visual Studio Text Editor
`Tools->Options`
`Text Editor->C#->Tabs`
Select the "Keep tabs" radio option. 
(Tab size & indent size should both be 4)

## Add Build Remakefw to External Tools
Click `Tools->External Tools...`
Click Add.
    
    Title: Build Remakefw
    Command: `$FWROOT\Build\build.bat`
    Arguments: `/t:remakefw`
    Initial directory: `$FWROOT\Build`

... more to come here ...