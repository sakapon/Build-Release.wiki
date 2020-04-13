## C# Version
4

## How to publish the project (for ZIP files)
```
dotnet clean -c Release
dotnet publish -c Release -f netcoreapp2.0 -o bin\publish\netcoreapp2.0
```

## How to create a NuGet package
```
dotnet clean -c Release
dotnet build -c Release --no-incremental
dotnet pack -c Release -o pkg
```

## How to execute a .ps1 file on command line
```
powershell.exe -ExecutionPolicy Unrestricted "C:\scripts_folder\xxx.ps1"
```

## Here Document
```
﻿$source = @'
'@
```

or
```
# Embeds variables.
﻿$source = @"
  $filePath
"@
```

## Error Check
```
if ($LASTEXITCODE -ne 0) { exit 100 }
```

Other options:
```
if ($Error) { exit 100 }
if ($?) { exit 100 }
```
