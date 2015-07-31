To build libraries you have to have .Net Framework 2.0 or higher (recommended .Net 4.0 or higher). Also you can use Visual Studio 2012 or newer.

1. Download a source code from [GitHub.com](https://github.com/sys27/xFunc), [CodePlex.com](https://xfunc.codeplex.com/SourceControl/latest), [SourceForge.net](https://sourceforge.net/p/xfunc/code/ci/master/tree/), [BitBucket.org](https://bitbucket.org/sys_27/xfunc/src) or clone via git.
2. Open an appropriate solution. Example: "xFunc (Libs for .Net 4.0).sln".
3. Create your own *.pfx file (it will be ignored by git). Or disable Assembly Signing, Project -> Properties -> Signing -> uncheck "Sing the assembly" or remove the following code from *.csproj files (see notes).
4. Build.

Notes:
```xml
<PropertyGroup>
  <SignAssembly>true</SignAssembly>
</PropertyGroup>
<PropertyGroup>
  <AssemblyOriginatorKeyFile>..\key.pfx</AssemblyOriginatorKeyFile>
</PropertyGroup>
```