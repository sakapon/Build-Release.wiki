The following commands in cmd work.  
But the following .bat file does not work.
```
"C:\Program Files (x86)\Microsoft Visual Studio\2017\Enterprise\Common7\Tools\VsDevCmd.bat"

msbuild /p:Configuration=Release /t:Clean
msbuild /p:Configuration=Release /t:Rebuild
```

Open Developer Command Prompt:
```
cmd /k "C:\Program Files (x86)\Microsoft Visual Studio\2017\Enterprise\Common7\Tools\VsDevCmd.bat"
```
