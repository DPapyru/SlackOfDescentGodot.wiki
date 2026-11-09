# Slack of Descent

Slack of Descent 的 Godot 4 / C# 运行时与编辑器重实现。仓库不包含原游戏资源；`GameData/` 由本机资源生成，不入库。

## 分支

- `main`：稳定/发布分支。
- `ai`：集成分支，功能 PR 的目标。
- 功能分支从 `ai` 切出，PR 合并回 `ai`；每个里程碑发一次 `ai -> main` 的发布 PR。
- 合并由维护者执行；agent 只提交分支、开 PR，不合并。

## 文档

- [Architecture](Architecture)
- [Build and Export](Build-and-Export)
- [Modding](Modding)
- [Action Editor](Action-Editor)
- [状态与片段](状态与片段)
- [设计决策](Decisions)

## 门禁

```bash
dotnet build
dotnet run --project Tests/RuntimeTests.csproj
node Tools/verify.mjs
node Tools/gate.mjs
```

诊断构建与动作审计按需另跑，命令见 [Build and Export](Build-and-Export)。
