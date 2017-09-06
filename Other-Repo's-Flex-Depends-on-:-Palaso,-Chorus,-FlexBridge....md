Tasks related to the data model (LCM) or Send/Receive often require debugging and code changes to other repos which FLEx uses.

### How to find these repos

See [here (this page](https://github.com/sillsdev/FwDocumentation/wiki/Dependency-sources-and-branches) might could stand to be merged with this one

### Steps to Build

See the [FLExBridge ReadMe](https://github.com/sillsdev/flexbridge#readme)

### Debugging
- Open the project you want to debug in Visual Studio (If needed, you can load Chorus and Palaso projects into the FLExBridge solution)
- Start FLExBridge by choosing an item from the Send/Receive menu in FLEx
- In Visual Studio, choose Tools > Attach to Process...
Note: When debugging a problem that occurs before the UI appears, e.g. initting l10n, uncomment the first line of the FLExBridge Program.cs Main method to show a message box, giving an opportunity to attach the debugger before anything interesting happens.
