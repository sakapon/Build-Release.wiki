## Error Check

```
if ($LASTEXITCODE -ne 0) { exit 100 }
```

Other options:
```
if ($Error) { exit 100 }
if ($?) { exit 100 }
```
