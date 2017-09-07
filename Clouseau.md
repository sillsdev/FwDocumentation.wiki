## What is Clouseau?

**Clouseau** is a homegrown code analysis tool to make sure everything gets disposed that needs to It analyses the compiled (binary) code; therefore, it is possible that it will produce different results on Windows (.NET) than on Linux (Mono).

It is similar to Microsoft's [FxCop](http://msdn.microsoft.com/en-us/library/bb429476%28v=vs.80%29.aspx), but in contrast to FxCop, it works cross-platform. It is similar to Mono's [Gendarme](http://www.mono-project.com/Gendarme), but in contrast to Gendarme, it works for our needs without a mountain of false positive results.

In **FieldWorks** development it is run as part of the build process (before running tests), currently to identify potential dispose problems as well as certain potential cross-platform issues.

## Why?

In the past we had several occasions where missing [[Dispose]] calls caused the application or tests to hang. Finding the exact spots that were causing the hangs were very tedious and took several months. It became apparent that we need a tool that helps identify potential problems early on when new code gets introduced rather than trying to find the trouble spots when problems arise. Clouseau requires all types that implement `IDisposable` to log an error if they are not disposed properly; if any of these errors appear in our unit test logs, the build is marked as unstable.

## What do I need to do?

Clouseau gets called automatically as part of the msbuild/xbuild build process. If it identifies any problems, it will log them to the console (build log) and the build will stop.

### New Options for Build Process

* you can set the property _verifyFail_ to _false_ to allow the build to finish so that you can look at all problems identified by Gendarme at once, e.g.

    `build /t:remakefw /p:action=test /p:verifyFail=false`

## How to deal with problems Clouseau finds

If Clouseau reports any problems you should look at the source code for each problem it identifies. If there is a problem in the code you should fix it.
