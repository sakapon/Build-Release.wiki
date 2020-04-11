Try code such as the following:
```c#
var assembly = Assembly.GetAssembly(typeof(Class1));
```

## .NET Framework
### AssemblyInfo.cs
```c#
[assembly: AssemblyVersion("1.2.3.0")]
[assembly: AssemblyFileVersion("2.2.3")]
[assembly: AssemblyInformationalVersion("3.2.3-beta")]
```

## .NET Core
### .xxproj File
```xml
    <Version>1.2.3-beta</Version>
    <AssemblyVersion>2.2.3.0</AssemblyVersion>
    <FileVersion>3.2.3</FileVersion>
```
