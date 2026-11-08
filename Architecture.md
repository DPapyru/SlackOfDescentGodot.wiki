# 架构

## 运行时模块

| 目录 | 职责 |
| --- | --- |
| `Runtime/Gml` | 原版 GML 求值、世界积分、碰撞、Motion 与资源兼容 |
| `Runtime/Sdk` | Mod 契约、输入、角色、事件、音频与服务入口 |
| `Runtime/Mods` | 包验证、编译加载、贡献注册与资源归属 |
| `Runtime/Content` | 地图、角色、动作图与持久化数据 |
| `Runtime/Gameplay` | 地图流程、角色预览、动作状态机与运动意图 |
| `Runtime/Host/Godot` | 场景、窗口、输入、音频、本地化与帧循环 |
| `Runtime/Host/Adapters` | 原版角色/骨架、地图安装、控制与战斗适配 |
| `Runtime/Host/Rendering` | 绘制命令、画布、角色呈现与图形资源 |
| `Runtime/Editors` | 地图、角色、动作与 Mod 编辑界面 |
| `Runtime/Diagnostics` | 可选审计、采样场景与探针，仅诊断构建编译 |

## 数据流

`GameData/` 提供 `manifest.json`、`code.json`、`media.json` 与资源文件。`GmWorld` 加载并持有房间、对象、实例与资源；`GmEvaluator` 执行事件；`GmGraphics` 收集绘制命令；`GameHost` 驱动固定步进并把输入、音频和渲染接到 Godot。

没有逻辑步时不会因为刷新重跑 Draw；每个逻辑步在 End Step 后、动画推进与换房前执行 Draw。

## 测试与工具

- `Tests/RuntimeTests.csproj`：运行时与 SDK 回归（`PASS <n> assertions`）。
- `Tests/Architecture`：程序集类型与诊断入口隔离检查。
- `Tests/Map`、`Tests/CharacterEditor`：独立领域测试，当前不在 gate 内。
- `Tools/gate.mjs`：build + tests + verify。
- `Tools/verify.mjs`：数据完整性、文档白名单与注释规则。
- `Tools/diagnostics.mjs`、`Tools/motion-audit.mjs`：诊断构建与动作审计。
