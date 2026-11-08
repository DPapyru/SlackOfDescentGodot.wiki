# 构建与导出

## 前置

- .NET SDK 8（`global.json` 固定 8.0.x）。
- Godot 4.7.2 .NET 版。
- 本机生成好的 `GameData/`（不入库）。

## 构建

```bash
dotnet build
dotnet run --project Tests/RuntimeTests.csproj
node Tools/verify.mjs
node Tools/gate.mjs
```

诊断构建：

```bash
dotnet build -p:IncludeDiagnostics=true
node Tools/diagnostics.mjs
node Tools/motion-audit.mjs --headless
```

## 导出

```bash
node Tools/export.mjs /path/to/Godot_v4.7.2-stable_mono_linux.x86_64 /path/to/output
```

脚本会：

1. 以 `ExportRelease` 构建主程序；
2. 按 `export_presets.cfg` 导出 Linux 与 Windows；
3. 复制 `GameData`、Mod 工具链与解析器；
4. 运行包审计并生成 `Linux.zip` / `Windows.zip`。

产物目录包含可执行文件、`SlackOfDescent.pck`、`data_SlackOfDescent_<platform>/` 与 `GameData/`。Windows 导出需要 `Tools/Extract/target/x86_64-pc-windows-gnu/release/slack-extract.exe`。
