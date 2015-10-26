Issues related to Send/Receive there is often require debugging and code changes to other repo's which FLEx uses.

Here are the branches that are currently (Jan 9, 2015) used to build FLEx
Palaso          FlexBridgeBeta
Chorus          FlexBridgeBeta
FlexBridge      Beta
ICU.net         ICU 50
L1IONSharp      default


Please add more notes that will help any developer who is doing this kind of work.

###1) Debugging:
- Open the project you want to debug in Visual Studio (If needed, you can load Chorus and Palaso projects into the FLExBridge solution)
- Start FLExBridge by choosing an item from the Send/Receive menu in FLEx
- In Visual Studio, choose Tools > Attach to Process...
Note: When debugging a problem that occurs before the UI appears, e.g. initting l10n, uncomment the first line of the FLExBridge Program.cs Main method to show a message box, giving an opportunity to attach the debugger before anything interesting happens.

###2) Steps to Build any of the products.
See the [FLExBridge ReadMe](https://github.com/sillsdev/flexbridge#readme)

###3) How and Where to get the repo's 
(They can be found on www.github.com)

Put Chorus, FlexBridge and LibPalaso in the same root folder, e.g. FwRelatedRepos or fwrepo

FlexBridge

    cd /c/FwRelatedRepos
    git clone https://github.com/sillsdev/flexbridge

Chorus

    cd /c/FwRelatedRepos
    git clone https://github.com/sillsdev/chorus

libPalaso

    cd /c/FwRelatedRepos
    git clone https://github.com/sillsdev/libpalaso

 
To Find things look here at TeamCity:
http://build.palaso.org/overview.html


###4) ???

###5) ???

