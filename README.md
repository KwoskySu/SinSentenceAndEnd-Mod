# 罪与罚与终末 | Sin, Sentence, And End (`v0.80.26`)

> 七罪、预言、审判、冥界与终末交织而成的七章大型 **Terraria tModLoader (1.4.4)** 原创扩展模组——灵感源自 mothy 老师的《艾维里奥斯（Evillious Chronicles）七大罪与罚》。

- **当前发布版本**：`v0.80.26`（V0.80 测试发行版）
- **支持平台与 tML 版本**：Terraria 1.4.4 / tModLoader `2026.9+`（Windows / macOS / Linux / Steam Deck）
- **联机支持**：单人 / 多人（`Both`）
- **语言**：简体中文 / English

---

## 📥 下载与安装路径（必读）

由于模组包体超过 GitHub 普通分支单文件 100 MB 限制，本仓库仅提供说明文档，完整模组文件请前往右侧 **[Releases → `v0.80.26`](../../releases/latest)** 下载以下两个 `.tmod` 文件：

1. **主模组（必需，可独立运行）**：`SinSentenceAndEnd.tmod`
2. **官方音乐包（可选，建议搭配）**：`SinPunishmentMusic.tmod`

### 1. 各系统 tModLoader 模组放置路径

将下载到的 `.tmod` 文件**直接放入**对应系统的 `Mods` 文件夹（**无需解压、无需重命名**）：

| 操作系统 | `Mods` 文件夹完整路径 |
|---|---|
| **Windows** | `%USERPROFILE%\Documents\My Games\Terraria\tModLoader\Mods\`<br>（即「文档 → My Games → Terraria → tModLoader → Mods」） |
| **macOS** | `~/Library/Application Support/Terraria/tModLoader/Mods/` |
| **Linux / Steam Deck** | `~/.local/share/Terraria/tModLoader/Mods/` |

> **提示**：你也可以先启动 **tModLoader** → 主菜单点击 **「工作坊（Workshop）→ 管理模组（Manage Mods）→ 打开模组文件夹（Open Mods Folder）」**，即可一键直达正确的 `Mods` 目录。

### 2. 启用顺序与联机说明

1. 放入 `.tmod` 后重启或刷新 tModLoader，在 **「管理模组」** 中启用：
   - **主模组**：`罪与罚与终末 | Sin, Sentence, And End`（**零强依赖，可单包独立运行**）
   - **音乐包（可选）**：`罪与罚与终末·音乐 | Sin, Sentence, And End - Music`（**仅前置依赖主模组 `SinSentenceAndEnd`**）
2. 点击 **「重新加载模组（Reload Mods）」** 即可进入游玩（建议新建世界以体验全部原创地形与建筑）。
3. **多人联机注意事项**：主模组与音乐包均为 **双端加载（`Both`）**。多人联机时，**房主（服务端）与所有加入的玩家（客户端）必须保持一致的启用状态**（若服务端开启音乐包，客户端也需同时放入并启用音乐包）。

---

## 📦 文件清单与 SHA-256 校验 (`v0.80.26`)

| 文件名 | 大小 | SHA-256 | 说明 |
|---|---:|---|---|
| `SinSentenceAndEnd.tmod` | `178.81 MiB` (`187,494,036` 字节) | `492568df73753c115bd8c42e7f9ed6e3f56123896524999c40727336de90adca` | 主模组本体（独立可玩） |
| `SinPunishmentMusic.tmod` | `70.76 MiB` (`74,192,149` 字节) | `c117ce40d900ab96d41d6b5960f5d22748920d669821e0ae9e7d8fc16c593e5e` | 官方可选配乐包（52 音轨 + 52 音乐盒） |

下载后可使用 Releases 中的 `SHA256SUMS.txt` 核对文件完整性。

---

## ✨ 模组核心特色与兼容联动

- **七章主线与 53 场 Boss / 事件遭遇**：原创 Boss 与原版机制强化，配备专属开场演出、主题血条边框、动作帧与差异化音效。
- **2,350+ 原创模组物品（含音乐包共 2,400+ 件）**：覆盖全职业装备、78+ 特殊武器与长矛、原版饰品升华、5 款主题钩爪与多款坐骑、30 幅 Boss 墙画、14 款食饮、3 套动态指针与封顶分色魔力星。
- **完整 1.4.4 世界与图鉴生态**：包含瘟疫海沟、云上宫殿、地狱双域等独立地形结构；12 位城镇居民配备 25 帧防顺拐步态、生态/邻居偏好及全套微光外观；248 项可见怪物图鉴与全覆盖生态旗帜；全物品旅途研究与 23 组同阶段微光转化。
- **多维难度与加冕纪念**：内置独立世界难度**「罪终四界」**与可随时调整的多档**「预言难度」**，实装三位加冕开发者 Boss 及专属纪念藏品。
- **一体化便捷工具**：大背包与 4 个可开关自动收集钱币专格（购物重铸直扣）、独立增益袋、储存/制作工坊网络、动态动画材料合成机与饰品复制机、自动钓鱼/矿物/宝石机、无限能源、一键建房法杖、万能晶塔、双语内置百科（9 阶段主线进度路线图）以及世界选择界面的**「一键生成导入 Mod 全物品地图」**。
- **官方可选音乐包**：52 首连续循环音轨（44 首原创 + 8 首变奏）与 52 款支持开合、演奏动画、机械声及音符粒子的主题音乐盒。
- **主流模组软兼容**：原生支持 `BossChecklist`（53 场首帧自适应肖像、双语退场提示与音乐盒收藏）、`Census`、`Munchies`（8 件永久属性消耗品）、`MusicDisplay`，自动避让 `ShopExpander / ShopExtender`，检测到 `SubworldLibrary` 时自动桥接（未装则启用内置引擎）。

---

## 💬 测试发行阶段与贡献纪念

> **本模组当前处于 V0.80 测试发行阶段**，非常欢迎玩家通过 **GitHub Issues** 或 **Steam 创意工坊评论区** 积极反馈 Bug、平衡性意见与改进建议！
> **制作组将视情况为提供有效反馈与建议的玩家添加专有的「测试发行贡献物品」！**

---

## ✦ 灵感来源与制作名单

- 主要灵感来源：mothy 老师的《艾维里奥斯（Evillious Chronicles）七大罪与罚》
- 主框架搭建：kwoskysu初寒溯
- 美术：ChatGPT 6.1sol + ChatGPT 6.2sol
- 主要代码：ChatGPT 6Astra
- 次要代码：kwoskysu初寒溯
- 文本校对：Gemini 4 hydrogen
- 审查：Gemini 4 Neon
- 测试：kwoskysu初寒溯

---

## 🌍 English Guide & Installation

**Sin, Sentence, And End (`v0.80.26`)** is a seven-chapter content & QoL expansion mod for **Terraria tModLoader (1.4.4)** inspired by **mothy's Evillious Chronicles (The Seven Deadly Sins)**.

### Installation Paths
Download `SinSentenceAndEnd.tmod` (standalone, zero required dependencies) and optionally `SinPunishmentMusic.tmod` (depends only on `SinSentenceAndEnd`) from **[Releases (`v0.80.26`)](../../releases/latest)**, then copy them directly (no extraction/renaming) into your tModLoader `Mods` directory:
- **Windows**: `%USERPROFILE%\Documents\My Games\Terraria\tModLoader\Mods\`
- **macOS**: `~/Library/Application Support/Terraria/tModLoader/Mods/`
- **Linux / Steam Deck**: `~/.local/share/Terraria/tModLoader/Mods/`

Or click **Workshop → Manage Mods → Open Mods Folder** in-game, then enable the mods and **Reload Mods**. Both packages are `Both`-sided — in multiplayer, server and clients must enable the same set of packages.

### Overview & Compatibility
- **Content Scale**: **53 Boss/event encounters**, **2,350+ original items** (2,400+ with music pack), 78+ distinct special weapons, 5 hooks, themed mounts, 30 paintings, V0.80 Coronation developer bosses, 12 town residents with 25-frame walks & Shimmer appearances, 248 Bestiary entries, full enemy banners, standardized Journey research & 23 Shimmer cycles.
- **Built-in QoL & Tools**: Expanded Backpack (4 auto-collect coin slots), Buff Bag, Storage/Crafting Workshops, animated machines, bilingual Wiki (9-stage chapter roadmap), 7-chapter Starter Guide, and One-Click All-Items Map generator.
- **Soft Integrations**: `BossChecklist` (frame-0 portraits, bilingual despawn messages, music collectibles), `Census`, `Munchies` (8 permanent stat consumables), `MusicDisplay`, `ShopExpander / ShopExtender`, and automatic `SubworldLibrary` bridge.
- **Test Release & Contributor Rewards**: This mod is currently in its **V0.80 test release phase**. Bug reports and suggestions are warmly welcomed via Issues — depending on the contribution, the dev team may add **exclusive test-release contributor items** for helpful contributors!
- **Credits**: Primary Inspiration: mothy's Evillious Chronicles | Lead Architecture: kwoskysu初寒溯 | Art: ChatGPT 6.1sol + ChatGPT 6.2sol | Lead Code: ChatGPT 6Astra | Secondary Code: kwoskysu初寒溯 | Proofreading: Gemini 4 hydrogen | Review: Gemini 4 Neon | Testing: kwoskysu初寒溯
