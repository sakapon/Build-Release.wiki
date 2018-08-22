The following BAT file works.
```cli:build.bat
"C:\Program Files (x86)\Microsoft Visual Studio\2017\Enterprise\Common7\Tools\VsDevCmd.bat"

msbuild /p:Configuration=Release /t:Clean
msbuild /p:Configuration=Release /t:Rebuild
```
