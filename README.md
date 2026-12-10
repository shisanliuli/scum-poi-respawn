# SCUM 物资点丧尸与 NPC 刷新

覆盖军事基地和营地、机场、城镇、村庄及地堡等指定物资点。野外零散小屋沿用原版遭遇配置。

> v1.0.2 修复出生点过滤过严、尸潮服务器倍率为 0 的问题。保留原版灌木/树木/NPC 分组出生点，出生范围 20–100 米，视线检查 80 米。安装新版本前先移走旧 PAK 并重启游戏。

## 下载

每个 ZIP 含一个中文文件名的 PAK。按刷新规则和丧尸数量挑选一个版本。

| 刷新规则 | 原版丧尸数量 ×1 | 丧尸数量 ×2 |
|---|---|---|
| 击杀后 30 分钟 | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.2/scum-poi-respawn-1x-30m.zip) | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.2/scum-poi-respawn-2x-30m.zip) |
| 击杀后 60 分钟 | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.2/scum-poi-respawn-1x-60m.zip) | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.2/scum-poi-respawn-2x-60m.zip) |
| 离场 15 分钟 | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.2/scum-poi-respawn-1x-leave15m.zip) | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.2/scum-poi-respawn-2x-leave15m.zip) |

## 安装

1. 解压所选 ZIP，将其中的 PAK 放入 `SCUM\Content\Paks\~Mods`。
2. 使用带 `-fileopenlog` 的启动方式加载。六个版本覆盖相同资产，同时只装一个。切换版本时先移走原先安装的本模组 PAK。

## 刷新规则

- ×1 使用原版丧尸数量配置。×2 把丧尸的基础遭遇数量和每组尸潮规模乘以 2。两种版本都保留原版尸潮触发和 NPC 数量配置。最终出现数量仍受服务器上限和可用出生点影响。
- 丧尸和 NPC 可在室内外生成。进入物资点遭遇范围后，模组配置让游戏尽快检查生成条件。出生距离设为 20–100 米，视线检查距离 80 米，并保留各资产原版出生点类型与备用出生配置。游戏可能分批生成，墙后符合条件的地图出生点仍可能被选中。
- 30 和 60 分钟按角色被击杀后的补刷延时配置，实际计时受服务器的 `scum.EncounterCharacterRespawnTimeMultiplier` 影响。游戏内昼夜流速与这项设置分开。
- 离场版的 900 秒从游戏将遭遇转入虚拟化时开始。计时结束后，游戏仍按出生条件和调度生成。
- 尸潮基础数量、分组数量或触发倍率若有任一设为 0，服务器会抑制尸潮。需把 `scum.EncounterHordeBaseCharacterAmountMultiplier`、`scum.EncounterHordeGroupBaseCharacterAmountMultiplier` 和 `scum.EncounterHordeActivationChanceMultiplier` 设为大于 0。 尸潮出生距离还会受 `scum.EncounterHordeSpawnDistanceMultiplier` 缩放。为使尸潮在物资点附近生成，建议设为 1。
- v1.0.2 的 PAK 与 ZIP 已校验，当前游戏会话尚未重启，游戏内刷新待重测。
