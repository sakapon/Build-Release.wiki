## For .NET Core
### Version 1up
動作
- `<Version>` などが存在ない場合は更新されない

### Zip Release
前提条件
- フォルダー内にプロジェクト ファイルは 1 つだけ
- ビルド出力フォルダーは bin\Release

動作
- `<AssemblyName>` が指定されていない場合はプロジェクト ファイルの名前
- `<Version>` が指定されていない場合は `1.0.0`
