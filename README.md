# SCUM 物资点丧尸与 NPC 刷新

覆盖军事基地和营地、机场、城镇、村庄及地堡等指定物资点。野外零散小屋沿用原版遭遇配置。

> v1.0.1 修正了 SCUM 1.3.6 进档时触发的 NPC 资产格式错误和尸潮预设引用错误。使用下方修正版前请先移走 v1.0.0 的 PAK。

## 下载

每个 ZIP 含一个中文文件名的 PAK。按刷新规则和丧尸数量挑选一个版本。

| 刷新规则 | 原版丧尸数量 ×1 | 丧尸数量 ×2 |
|---|---|---|
| 击杀后 30 分钟 | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.1/scum-poi-respawn-1x-30m.zip) | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.1/scum-poi-respawn-2x-30m.zip) |
| 击杀后 60 分钟 | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.1/scum-poi-respawn-1x-60m.zip) | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.1/scum-poi-respawn-2x-60m.zip) |
| 离场 15 分钟 | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.1/scum-poi-respawn-1x-leave15m.zip) | [下载 ZIP](https://github.com/shisanliuli/scum-poi-respawn/releases/download/v1.0.1/scum-poi-respawn-2x-leave15m.zip) |

## 安装

1. 解压所选 ZIP，将其中的 PAK 放入 `SCUM\Content\Paks\~Mods`。
2. 使用带 `-fileopenlog` 的启动方式加载。六个版本覆盖相同资产，同时只装一个。切换版本时先移走原先安装的本模组 PAK。

## 刷新规则

- ×1 使用原版丧尸数量配置。×2 把丧尸的基础遭遇数量和每组尸潮规模乘以 2。两种版本都保留原版尸潮触发和 NPC 数量配置。最终出现数量仍受服务器上限和可用出生点影响。
- 丧尸和 NPC 可在室内外生成。进入物资点遭遇范围后，模组配置让游戏尽快检查生成条件。出生距离设为 80–150 米，并关闭随机备用出生点。游戏可能分批生成，墙后符合条件的地图出生点仍可能被选中。
- 30 和 60 分钟按角色被击杀后的补刷延时配置，实际计时受服务器的 `scum.EncounterCharacterRespawnTimeMultiplier` 影响。游戏内昼夜流速与这项设置分开。
- 离场版的 900 秒从游戏将遭遇转入虚拟化时开始。计时结束后，游戏仍按出生条件和调度生成。
- 本发布已验证 PAK 资产和 ZIP 内容。游戏内生成表现待实测。
