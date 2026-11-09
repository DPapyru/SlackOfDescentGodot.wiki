# 设计决策

本页索引已确认的方向性决策与依据；论证细节在对应 issue 评论里，本页不复述。

状态说明：

- **已定**：维护者已给出方向，可直接据此实现。
- **待 ACK**：已提出方案，等维护者确认。

## 决策清单

| 决策 | 状态 | 依据 |
| --- | --- | --- |
| 动作选择：Mod 侧 C# 显式引用动作/状态，编辑器只做写侧（「文件 → 保存到… → Mod 项目」），不新增 manifest 格式 | 已定 | [#34 (2026-11-09 00:01Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6729013679) |
| 原版动作预览：只读，加载原版动作片段按当前状态循环播放，不提供切换 | 已定 | [#34 (2026-11-09 00:01Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6729013679) |
| 层级来源：不做 `.cs` 查看器；`MotionGraph` 增只读 `origin` 字段，加载路径写入 native / Mod id，编辑器据此分辨原版层与 Mod 层 | 已定 | [#34 (2026-11-09 00:28Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6729357871) |
| 示例 Mod 按「官方 Mod」维护，随包分发，质量与兼容性与其它官方内容同级 | 已定 | [#34 (2026-11-09 01:21Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6729993332) |
| 示例 Mod 拆两个：`Examples/Mods/SinkMud/`（[#5](https://github.com/DPapyru/SlackOfDescentGodot/issues/5) 路线，不写 `content.motions`）与 `Examples/Mods/MotionGraph/`（编辑器导出链路） | 已定 | [#34 (2026-11-09 01:21Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6729993332)、[#34 (2026-11-09 01:24Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6730020091) |
| 测试用示例 Mod 先隐藏、不删除（是否删除另议） | 待 ACK | [#34 (2026-11-09 01:21Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6729993332) |
| 后续工作由 issue 分发任务；功能 PR 目标为 `ai` | 已定 | [#34 (2026-11-09 01:28Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6730064011)、`AGENTS.md` |
| [#40](https://github.com/DPapyru/SlackOfDescentGodot/issues/40)：原版生物改用玩家式骨骼（legacy part → 具名骨骼映射），待 #34 优化完成后执行 | 已定 | [#40](https://github.com/DPapyru/SlackOfDescentGodot/issues/40) |

## 术语

角色 = 可动对象；状态 = 状态机节点；动作（片段）= 一个状态引用的关键帧轨道；骨骼 = 动作里被写关键帧的节点；标签 = 一个角色及其唯一动作图（`CharacterDefinition.MotionGraph`）。
