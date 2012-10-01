# Setup Visual Studio for FieldWorks Development on Windows #

`$FWROOT` in the text below simply stands for the root directory of the FieldWorks source tree.

## Visual Studio 2010 ##

Install Visual Studio 2010.

Install the components you want. Definitely install Visual C++, Visual C# and the .NET Framework SDK.

### Install FwNAntVSPackage ###

In `$FWROOT\Bin\VS Addins` you'll find the VS package `FwNantVSPackage.vsix` that will add a toolbar to Visual Studio allowing to do a NAnt build of FieldWorks within Visual Studio. Install the package by double clicking `FwNantVSPackage.vsix`.

This also includes an update mechanism - the first time you start Visual Studio some additional addins and templates for use with FieldWorks development will be installed.

After you install it, go to tools/customize and check the FwNant Toolbar to make it appear.

Then go to tools/Options/FwNant and make sure the top Base Directory is the correct one for the branch you are working on.
Also make sure that you set the "Path to Nant" to the directory that contains Nant.exe. (I think it defaults to c:\fw\bin\nant\bin; a null reference exception will be thrown when you try to build if there isn't a copy of Nant there.)

Note that the new FwNant has an options page for removing spurious commands! Very nice especially when it remembers one with the wrong case.

Note that many of the buttons are gone. Just type the nant arguments for whatever build you want.

### Configure Visual Studio ###

1. Setup team settings for FieldWorks development:  
Select "Tools/Options"
    * Environment/Import and Export Settings  
        Check "Use team settings file"  
        In the textbox below select file `$FWROOT\Bin\VS Addins\FwSettings2010.vssettings`

## Using shared settings for ReSharper ##
If you have ReSharper installed this description assumes that it is version 6.1.

You'll find a R# settings file in `$FWROOT\FW.sln.DotSettings`. If you save your solution in VS as `$FWROOT\FW.sln` the shared settings will automatically be picked up.

Alternatively you can copy the file and give it the same name as your solution with an extension of `.sln.DotSettings`.

Or you can import the settings (select "Resharper/Manage Options", Import/Export Settings/Import from file).

However, the first option has the advantage that ReSharper will pick up any changes that might be made to the shared settings file.

## Setup fonts needed for Non-Roman test data

Install the piglatin font (by right-clicking on `$FWROOT/DistFiles/Graphite/pl/piglatin.ttf` and selecting _Install_).


... more to come here ...
