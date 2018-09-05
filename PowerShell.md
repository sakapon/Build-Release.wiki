## How to publish the project (for ZIP files)
```
dotnet clean -c Release
dotnet publish -c Release -f netcoreapp2.0 -o bin\publish\netcoreapp2.0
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
