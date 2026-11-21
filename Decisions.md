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
| 动作编辑器布局按参考稿 `action-edit.html` 重排：左两页（节点属性修改 / 原始数据）、右一页（动作设置）、底部时间轴、状态栏；删除左 4 页（状态 / 骨架节点 / IK 链 / 原版动作）与右 4 页（轨道 / 状态 / 状态机 / 事件） | 已定 | [#34 (2026-11-09 08:14Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735361853) |
| 源码视图为 TOML，落盘仍 `.motion.json`，TOML↔JSON 只在编辑器内转换 | 已定 | [#34 (2026-11-09 01:50Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6730332676)、[#34 (2026-11-09 08:14Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735361853) |
| TOML 帧块格式：`[[frame]]` + `index` + `骨骼.字段`（x / y / angle / scaleX / scaleY / picture），稀疏不补 0；验收比语义不比字符串 | 已定 | [#34 (2026-11-09 08:14Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735361853) |
| 源码编辑器：CodeEdit + 自研 TOML 高亮 + 骨骼 / 字段 / 片段补全，不引第三方 | 已定 | [#34 (2026-11-09 08:14Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735361853) |
| 底部时间轴与播放 1:1 对照参考稿（工具栏、120px 轨道头、刻度尺、playhead、逐骨轨道行与菱形关键帧、30 Hz 显示） | 已定 | [#34 (2026-11-09 08:14Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735361853) |
| 性能预算：打开 ≤ 1.2s、内存增量 ≤ 450MB；先探针后改 | 已定 | [#34 (2026-11-09 08:14Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735361853) |
| 首次打开导入当前目标预设 `motion_list` 的第一个注册动作 | 已定 | [#34 (2026-11-09 08:14Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735361853) |
| 四个 PR：布局 PR 后重写 #47、#48 同分支改写为默认导入、#49 / #50 补丁式；顺序：布局 PR → #47 → #48 → #49 / #50 | 已定 | [#34 (2026-11-09 08:14Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735361853)、[#34 (2026-11-09 08:21Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735475074) |
| 菜单归属：导入原版动作 → 文件；删除关键帧 / IK 绑定与解除 / 姿态根偏移 → 编辑 | 已定 | [#34 (2026-11-09 08:21Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735475074) |
| 状态机：动作编辑器主界面不提供状态 / 状态机编辑；`States / Transitions / Parameters` 数据保留、只在「原始数据」TOML 可编辑；运行时语义不变；可视化状态机等官方 MotionGraph 示例 Mod 落地后按需求评估 | 已定 | [#34 (2026-11-09 08:14Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735361853)、[#34 (2026-11-09 08:24Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735527644) |
| 官方 MotionGraph 示例 Mod 承载状态机语义，由维护者在编辑器稳定后实现 | 已定 | [#34 (2026-11-09 08:24Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735527644) |
| 术语：状态与片段分列；界面只出现「片段 / 动作」，「状态」只出现在 TOML 与 Wiki | 已定 | [#34 (2026-11-09 08:24Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/34#issuecomment-6735527644)、[状态与片段](状态与片段) |
| Runtime：`NativeEntityDefinition` 增加原生基对象（`BaseObject`），Mod 实体可声明继承原版对象；绳生物挂 `objEnemyDoll` 家族，命中、伤害与死亡走原版流程（若继承的原版事件产生不可控副作用，回滚为 Mod 侧命中检测） | 已定 | [#128 (2026-11-21 02:36Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/128#issuecomment-7056037762) |
| Runtime：在伤害结算处提供 Mod 可介入的修正接口，原生子弹命中也经过它（用于「跳跃中伤害 ×10」等规则），不在 Mod 侧用 `WEAK` 打补丁 | 已定 | [#128 (2026-11-21 02:50Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/128#issuecomment-7056195097) |
| Runtime：实体声明的原生基对象只贡献家族判定（`IsObject` / `Select` / `collision_line`），不继承也不执行原版 Create/Step/Destroy 事件（合成对象 events 清空、parent -100）；原版命中与伤害结算原样作用 | 待 ACK | [#129 (2026-11-21 03:55Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/129#issuecomment-7056914978) |
| Runtime：原生子弹伤害在 `objects/objBullet/3/1/0` 的 HP 减法右值处经宿主 `native_damage(...)` 回调 `combat.damage` 修正（Before：目标 / 攻击者(source 实例) / 原始伤害，返回值即最终伤害；无处理器或抛错原值透传；GML 结构不符启动 fail-fast）；`instance_create` 在 Mod 服务存在时记录 `creator` 供攻击者溯源 | 待 ACK | [#130 (2026-11-21 03:55Z)](https://github.com/DPapyru/SlackOfDescentGodot/issues/130#issuecomment-7056918897) |

## 术语

角色 = 可动对象；标签 = 一个角色及其唯一动作图（`CharacterDefinition.MotionGraph`）。状态与片段的区别见 [状态与片段](状态与片段)。
