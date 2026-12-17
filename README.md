# WillowTree# 2.3.5 简体中文汉化版

《无主之地 年度加强版》（Borderlands GOTY Enhanced）存档修改器 **WillowTree# 2.3.5** 的简体中文汉化版。

界面、菜单、提示框和 Data 目录里的名称表都已汉化为简体中文；译名对照了游戏官方中文/3DM 汉化补丁的本地化文本，修改器里看到的武器、装备、任务、地点名称与游戏内保持一致。厂商名（Dahl、Maliwan、Vladof 等）和部件代码（BLR、RF、PRO 等）保持英文，与游戏武器卡片一致。

## 下载与使用

1. 在 [Releases](../../releases) 下载最新 zip 并解压到任意目录。
2. 直接双击 **`WillowTree#.exe`** 启动（系统环境要求与原版相同）。
3. 文件 → 打开，选择存档：
   - 年度加强版：`文档\My Games\Borderlands Game of the Year\Binaries\SaveData\Save0001.sav`
   - 原版无主之地：`文档\My Games\Borderlands\savedata\`
4. 修改后 文件 → 保存。

> **改档之前请先备份存档文件**，修改器用错一样会坏档。

## 汉化内容

- **界面**：约 490 处界面文字全部汉化，并补译了约 45 条残留的英文提示（载入/保存失败提示、XML 导入导出提示、存档格式提示、文件类型名等）。下拉框选项（是/否、装备槽位等）也已汉化。
- **名称表**：对照游戏本地化文本重新校订约 4900 条显示名称（任务名与描述、回声日志、地点、武器部件与称号、护盾、手雷模组、职业技能等），其中 3360 条按游戏原文改写。
- **译名规则**：游戏里已有中文的一律用游戏写法；游戏里保留英文的专有名词（厂商名、部件代码、武器红字）保持英文。
- **Bug 修复**：
  - 修复汉化导致的默认任务名比较失效（程序按英文任务名 `Fresh Off The Bus` 判断默认任务，汉化后任务名变为「新人到境」，会导致保存时误删默认任务），已同步改为中文任务名。
  - 修复技能面板「已激活」下拉框打开存档后显示为空的问题。
- 未改动任何游戏内部数据：存档格式、字段名、部件代码、字节结构与原版修改器完全一致，汉化版改过的存档原版和游戏都能正常读取。

> 程序的唯一技术改动是把 Data 名称表转缓存 XML 时的编码从 ASCII 改成了 UTF-8（否则中文显示为问号）。缓存位于 `Data\Xml\`，每次启动自动重建，不需要手动提供。

详细说明见 [汉化说明.txt](汉化说明.txt)；英文原文与中文译名对照见 [术语对照表.csv](术语对照表.csv)。

## 想改译名？

用记事本 / Notepad++ 打开 `Data\` 下对应文本文件，只改等号后面引号里的中文，保存为 UTF-8 后重启程序即可。文件格式不变。

## 文件说明

| 文件 | 说明 |
|---|---|
| `WillowTree#.exe` | 主程序（汉化版） |
| `Aga.Controls.dll` / `X360.dll` | 原版依赖库，未改动 |
| `Data\` | 名称表与配置（txt / ini），汉化内容都在这里 |
| `汉化说明.txt` | 本汉化版的改动说明 |
| `术语对照表.csv` | 英文原文 ↔ 中文译名对照表 |
| `COPYING.TXT` / `X360.COPYING.TXT` / `AGA.Controls.license.txt` | 各组件许可证 |

## 修改声明与来源（GPL v3）

WillowTree# 是 GNU GPL v3 开源软件，原作者 **XanderChaos**，2.2/2.3 版修订 matt911、deathunt、JackSchitt、da_fileserver、DJ Shepherd 等；年度加强版支持来自 [WillowTreeBLDEnhanced](https://github.com/Nicolas-Constanty/WillowTreeBLDEnhanced) 项目。原始项目说明与完整致谢见 [README_EN.md](README_EN.md)。

本汉化版是**对上游 2.3.5 二进制与 Data 文本的修改版**，按 GPL v3 发布，不提供任何担保。相对上游的修改仅包括：
- 替换 `WillowTree#.exe` 内的字符串常量（界面文字、下拉框选项、任务名判断）；
- 修改 `Data\` 下的文本名称表（中文译名）；
- 将缓存 XML 的写出编码改为 UTF-8。

程序逻辑、方法、资源、入口点与上游一致，未重新编译。对应的上游源代码见上述 GitHub 仓库（以及 SourceForge 上的 willowtree 项目）；如需本汉化版改动的完整清单可提 Issue 索取。

## English

Simplified Chinese localization of **WillowTree# 2.3.5**, a save editor for *Borderlands: Game of the Year Enhanced*. UI, menus, tooltips and the item/quest/location name tables in `Data/` are translated to Simplified Chinese, matching the in-game Chinese localization where available. Manufacturer names and part codes stay in English as in the game. The save format is untouched; saves edited here remain compatible with the original tool and the game.

Original WillowTree# by XanderChaos and contributors; GOTY Enhanced support by the WillowTreeBLDEnhanced project. Licensed under GPL v3 — see `COPYING.TXT`.