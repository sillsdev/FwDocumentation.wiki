# Debug native code
In Windows, in Visual Studio 2017,
1. Load the FieldWorks.csproj project into your solution.
1. Load the native project (eg views.vcxproj) into your solution.
1. Right-click the FieldWorks project and choose Properties.
1. Click Debug. Select Enable native code debugging.

# Debug Memory Corruption or suspected Buffer overflow problems
1. In Windows download and install the  [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk)
2. Build FieldWorks
3. From the output folder run [gflags](https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/gflags-and-pageheap) as follows `gflags /p FieldWorks.exe /full` to get exceptions thrown at the point of the memory error.
