## For .NET Framework
### Initial Set
動作
- フォルダー内のすべての *.csproj および AssemblyInfo.cs が対象
  - ソリューション上 `$(SolutionDir)` でも可能

### Version 1up
動作
- フォルダー内のすべての AssemblyInfo.cs が対象
  - ソリューション上 `$(SolutionDir)` でも可能

### Zip Release
前提条件
- フォルダー内にプロジェクト ファイルは 1 つだけ

## For .NET Core
### Initial Set
動作
- フォルダー内のすべてのプロジェクト ファイルが対象
  - ソリューション上 `$(SolutionDir)` でも可能
- `<Version>` が存在しない場合、その項目を追加
- リリース ビルドに関するグループが存在しない場合、そのグループを追加
  - さらに `<OutputType>` が存在しない場合 (DLL の場合)、XML ドキュメントの項目を追加
    - `<AssemblyName>` が指定されていない場合はプロジェクト ファイルの名前

### Version 1up
前提条件
- `<Version>` などが存在する

動作
- フォルダー内のすべてのプロジェクト ファイルが対象
  - ソリューション上 `$(SolutionDir)` でも可能
- `<Version>` などが存在しない場合は更新されない

### Zip Release
前提条件
- フォルダー内にプロジェクト ファイルは 1 つだけ

動作
- フレームワークごとに `dotnet publish` を実行
  - ビルド出力フォルダーは `bin\publish`
- `<AssemblyName>` が指定されていない場合はプロジェクト ファイルの名前
- `<Version>` が指定されていない場合は `1.0.0`
