## What is Gendarme

**[Gendarme](http://www.mono-project.com/Gendarme)** is part of the Mono project but also runs on Microsoft's .NET code. It's an "extensible rule-based tool to find problems in .NET applications and libraries." It analyses the compiled (binary) code, therefore it is possible that it will produce different results on Windows (.NET) than on Linux (Mono).

It is similar to Microsoft's [FxCop](http://msdn.microsoft.com/en-us/library/bb429476%28v=vs.80%29.aspx) but in contrast to FxCop it works cross-platform.

In **FieldWorks** development it is run as part of the build process (before running tests), currently to identify potential dispose problems as well as certain potential cross-platform issues.

## Why?

In the past we had several occasions where missing [[Dispose]] calls caused the application or tests to hang. Finding the exact spots that were causing the hangs were very tedious and took several months. It became apparent that we need a tool that helps identify potential problems early on when new code gets introduced rather than trying to find the trouble spots when problems arise. Gendarme proofed to be flexible enough so that it can be extended with some additional custom rules and hooked into our build process. While it is not perfect it still helps to identify problems and forces to think through responsibilities and ownership of objects.

## What do I need to do?

The Gendarme gets automatically called as part of the msbuild/xbuild build process. If it identifies any problems the build will stop.

The problems Gendarme identifies are written to _Output/Debug/<dllname>-gendarme.html_.

### New Options for Build Process

* you can set the property _verifyFail_ to _false_ to allow the build to finish so that you can look at all problems identified by Gendarme at once, e.g.

    `build /t:remakefw /p:action=test /p:verifyFail=false`

## How to deal with problems Gendarme finds

If Gendarme reports any problems you should open the file `Output/Debug/<dllname>-gendarme.html` in a web browser and then look at the source code for each problem it identifies. If there is a problem in the code you should fix it.

If the code is legit and Gendarme reported a false positive, you should add an exception so that Gendarme ignores this location. There are two options to do that:

### 1. Gendarme exceptions in the source code

You can add a SuppressMessageAttribute to the method or class (Whether to add it to the method or the class depends on the type of the rule. You can find out which one it is by clicking on one of the links at the top of the Gendarme report file).

<pre>using System.Diagnostics.CodeAnalysis;
using System.Text;

...
[SuppressMessage("Gendarme.Rules.Portability", "MonoCompatibilityReviewRule", Justification="See TODO-Linux comment below")]
public string SomeMethod(EncodingInfo info)
{
	// TODO-Linux: EncodingInfo.DisplayName simply returns Name on Mono which doesn't work in this case.
	return info.DisplayName;
}
</pre>

The advantage of putting it in the source code is that it puts it close to the problem location. The justification comment serves as documentation.

### 2. Gendarme exceptions in an external file

The other option to add an exception is a file located in the same directory as your .csproj file and named `gendarme-<projectname>.ignore`. 

Example: file `Src/Common/COMInterfaces/gendarme-COMInterfaces.ignore`:
<pre>
# Gendarme filter file to suppress reporting of defects

#-----------------------------------------------------------------------------------------------
R: Gendarme.Rules.BadPractice.OnlyUseDisposeForIDisposableTypesRule

# interface exposes Dispose() for COM objects
T: SIL.FieldWorks.Common.COMInterfaces.IComDisposable
</pre>

The syntax of that file is pretty easy. **R:** specifies the rule, **T:** stands for rules that apply to types and **M:** for method rules.

It is possible to use the '*' character as wildcard - it'll match letters, numbers and underscore characters. This is especially useful for anonymous methods and lambda expressions that get compiler-generated names.

**NOTE:** Gendarme has some limitations in regards to anonymous methods and lambda expressions. If a problem is reported in one of those the only option is to put the exception in the external file.