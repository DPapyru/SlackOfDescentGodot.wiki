# Modding

## 包结构

一个 Mod 是独立目录，包含：

- `mod.json`：`formatVersion: 2`，声明 id、名称、入口与内容映射。
- `.csproj`：引用 `SlackOfDescent` 的 Mod SDK。
- 入口类型：实现 `IMod`，在加载时注册动作、角色、事件等。

`content` 可声明 `motions`、`characters` 等 ID 到包内文件的映射：

```json
{
  "formatVersion": 2,
  "id": "example.mod",
  "entry": "Example.ExampleMod",
  "content": {
    "motions": { "example.player": "motions/player.motion.json" },
    "characters": { "example.character": "characters/player.character.json" }
  }
}
```

## 加载

`NativeModManager` 校验包、编译/加载程序集、执行入口，并把贡献登记到 `ContentRegistry`。资源归属与卸载由 `NativeModOwnership` 管理；加载失败会回滚本次贡献。

## 示例

`Examples/Mods/` 下有 `DoubleDash`、`Movement`、`ResourceLifecycle`、`TestMod` 等参考实现。安装时把构建产物与 `mod.json` 放进游戏可读的 Mod 目录。

## 动作与角色

动作图使用 `.motion.json`（版本 1，60 Hz），角色使用 `.character.json`。动作图可在动作编辑器中制作并导出到 Mod 项目。
