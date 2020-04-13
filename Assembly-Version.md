Try code such as the following:
```c#
var assembly = Assembly.GetAssembly(typeof(Class1));
```

## .NET Framework
### AssemblyInfo.cs
```c#
[assembly: AssemblyInformationalVersion("1.2.3-beta")]
[assembly: AssemblyVersion("2.2.3.0")]
[assembly: AssemblyFileVersion("3.2.3")]
```

## .NET Core
### .xxproj File
```xml
    <Version>1.2.3-beta</Version>
    <AssemblyVersion>2.2.3.0</AssemblyVersion>
    <FileVersion>3.2.3</FileVersion>
```

Specify only `<Version>` on .NET Core project format.
