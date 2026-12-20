# Universe Adventure

**Windows x64 · Unity 2021.3 · 单人弹幕射击 / Single-player bullet hell**

[简体中文](#zh) · [English](#en) · [UML](#uml) · [特别鸣谢 / Thanks](#crew) · [素材署名 / Credits](CREDITS.md) · [使用条款 / Terms](LICENSE)

<a id="zh"></a>

## 简体中文

新基地报到第一天，舰载系统连你的个人档案都没同步好，就催你去训练场交成绩。等到无线电里传来第一道出击命令，你得同时盯住两样东西。一样是迎面飞来的弹幕，另一样是舰载系统给出的翻译。

这是 oilmanCN 从付费 Unity 飞机大战教程逐步扩展的**非官方、非商业同人练习作品**，包含《东方 Project》二次创作及对《明日方舟》等作品的致敬。与原作权利方没有隶属关系，未获官方背书。

### 启动

1. 使用 GitHub Desktop 克隆本仓库，或按下方命令用 Git LFS 拉取完整文件。部分资源较大，下载源码 ZIP 可能只拿到指针文件。
2. 保持目录结构不变，运行 **`Universe Adventure.exe`**。请保留同级的 `Universe Adventure_Data`、`MonoBleedingEdge` 和 DLL 文件。无需安装 Unity。
3. 新档先设置音量、分辨率和窗口模式，点设置面板右上角的 **×** 保存并进入序章。按游戏内提示完成训练和选机。

在已安装 Git 和 [Git LFS](https://git-lfs.com/) 的电脑上，用普通权限打开 PowerShell，切换到准备存放游戏的目录后运行以下命令。访问受限时需先登录有权限的 GitHub 账号。

```powershell
git lfs install
git clone https://github.com/oilmanCN/UniverseAdventure_Release.git
Set-Location UniverseAdventure_Release
git lfs pull
& ".\Universe Adventure.exe"
```

### 飞行手册

| 操作 | 效果 |
| --- | --- |
| WASD 或方向键 | 移动。留意侧面来机，别只盯着正前方。 |
| 鼠标左键点中可消除的敌弹 | 训练场可连续使用。特殊模式成功后准星变灰，恢复亮色即可再用。 |
| 特殊模式按住 Shift | 减速并集中火力，机身中心亮点标出子弹判定位置。撞机仍按整个机身判定。 |
| 特殊模式松开 Shift | 恢复高速和分散火力，击毁得分更高。两种状态都会自动开火。 |
| 特殊模式按 Esc / 训练场点左上角 × | 暂停或打开退出确认。 |
| 对话中的 LOG | 回看通讯，带音频的条目可回放。已读快进会在战斗前停下。 |

**训练场**考验生存时间。八座炮台会逐步加压，消弹可以救急，也可以为下一步移动开路。

**特殊模式**有五架机体。先试试哪一架的射界最顺手，再面对编队与多阶段 Boss。首次以 Easy 出击，完整通关后可选择 Easy、Normal、Lunatic。各难度的本地榜单可按最短战斗时间或最高得分查看，读剧情不计入战斗时间。

### 工程设计

- **分开管理菜单和战斗。** `GameFlow.xml` 记录引导步骤和返回位置，`StageFlow.xml` 编排战斗与对话。两边共用一个对白播放器，玩家可以回看通讯，流程控制器负责决定何时恢复操作。
- **把数值和行为分开。** 机体、武器、弹幕、波次、难度分别配表。伤害按整数定点累计，保留不足一个单位的余量，避免多发低伤害弹被逐发取整吞掉。
- **对象复用时区分每一次出生。** 弹药、特效和道中杂兵使用对象池。导弹锁定时记住目标的出生版本。即使同一个对象被重新用作下一架敌机，原导弹也会沿最后方向飞走。
- **把战斗边界和屏幕分开。** 固定比例的战斗视口约束移动和点击，NGUI 锚点负责界面定位。额外屏幕空间用于背景与边界效果，剧情时收起战斗装饰。
- **让声音服从场景。** 音乐交叉淡化，通讯音频播放时压低背景音乐。需要静音的插播结束后，从暂停位置继续播放。

<a id="crew"></a>

### 特别鸣谢 · 地勤组交接班

> 飞行员只有一位。至于耳机里为什么这么热闹，请看本次出勤表。

| 岗位 | 当班成员 | 工作记录 |
| --- | --- | --- |
| 项目立项 | oilmanCN | 跟着教程做飞机大战，后来决定让这架飞机多飞一程。 |
| 程序与玩法设计 | 原教程、oilmanCN | 教程搭起最早的训练场。oilmanCN 负责部分架构与实现、玩法取舍和上机试飞。 |
| 技术示范 | 龙娘（ChatGPT / Codex） | 遇到还没学过的部分，先写一版能跑的示范，再陪机师拆开来看。顺带负责回答「这行为什么要这么写」。 |
| 架构参谋 | 大肥鱼（DeepSeek） | 参与部分架构设计，负责把零件之间的关系讲明白。 |
| 文案策划 | oilmanCN、哈基米（Gemini） | oilmanCN 写剧本大纲、做整体设计。哈基米发动鬼脑，往提案箱里塞鬼点子。 |
| 审阅校对 | 龙娘（ChatGPT）、大小姐（Claude） | 复核对白和前后逻辑，顺便检查舰载系统到底是在翻译，还是在自由发挥。 |

这些是作者给 AI 助手起的同人昵称。选用哪些建议、怎样实现以及最终发布的内容，都由 oilmanCN 决定。美术、音乐、教程与第三方素材另见[素材署名](CREDITS.md)。

### 发布范围

仅提供 Windows 可运行版本、必要运行文件和说明。部分脚本从付费教程逐步改写，**不公开 Unity 工程、C# 源文件或教程资料**。运行时包含编译后的程序集和 XML 数据。游戏仅供个人非商业试玩，请勿将本作或其中素材用于商业内容。独立许可的第三方素材按原条款处理，详见 [LICENSE](LICENSE)。

如有署名疏漏、错误或涉嫌侵权的内容，请[联系作者 oilmanCN](https://github.com/oilmanCN/UniverseAdventure_Release/issues)，方便我核实、更正或移除相关内容。

<a id="en"></a>

## English

You have just transferred to a new base. The ship computer still hasn't synced your profile. Put a score on the training board, keep an ear on the radio, and watch that translation line.

Universe Adventure is a **non-commercial, unofficial fan game** by oilmanCN, developed as a Unity learning project. It includes Touhou Project fan work and references to Arknights and other works. The original rights holders are not affiliated with this project and have not endorsed it.

**Run on Windows x64.** Clone with GitHub Desktop or use the PowerShell commands above with Git LFS installed. Keep the full folder together and run `Universe Adventure.exe`. Close the initial settings with **×** to begin. The game includes Chinese text and multilingual dialogue.

| Input | Action |
| --- | --- |
| WASD / arrow keys | Move |
| Left-click an eligible bullet | Cancel it. Unlimited in training. In Special, wait for the grey reticle to light up again. |
| Hold Shift in Special | Slow down and focus fire. The smaller hitbox applies to bullets only. |
| Release Shift in Special | Move faster and earn more points for kills. Weapons fire automatically. |
| Esc in Special / × in training | Pause or request an exit |
| LOG | Review messages and replay available audio |

Survive eight training turrets, then choose one of five aircraft for formation battles and a multi-phase boss. Your first run starts on Easy. A complete clear unlocks difficulty selection. Each difficulty has local rankings by combat time or score.

**Engineering.** XML separates progression from weapon and wave tuning. Menu and battle controllers share a dialogue player. Pooled enemies have spawn versions so a missile cannot follow a recycled instance. A fixed combat viewport keeps movement and aiming consistent across aspect ratios.

**Crew credits.** oilmanCN expanded a paid Unity tutorial, designed the game and outlined the story. Dragon Girl (ChatGPT / Codex) demonstrated unfamiliar programming techniques. Big Fish (DeepSeek) helped explain and plan parts of the architecture. Hachimi the Cat (Gemini) pitched story ideas. Dragon Girl and Lady Claude reviewed the writing. These are playful nicknames for AI assistants. The developer made the final calls.

**Binary distribution only.** Parts of the code were developed from a paid tutorial. The Unity project, C# source and tutorial materials are not distributed. Personal, non-commercial play only. See [terms](LICENSE) and [asset credits](CREDITS.md).

<a id="uml"></a>

## 全项目类图 / Project class diagrams

[按顺序浏览全部 16 张图](docs/uml/README.md) · 点击下表里的标题可单独放大。

覆盖项目运行与编辑器目录中 87 个脚本声明的 **149 个类、17 个枚举和 4 个结构体**。不展开 Unity、NGUI 或外部特效包。蓝色表示教程基础，橙色表示在教程职责上扩展，绿色表示项目新增。颜色按设计沿革划分，不代表源码逐行归属。

| 模块 | 阅读提示 |
| --- | --- |
| [01　主菜单与新手引导](docs/uml/01.svg) | 从首次设置到选择机体，菜单引导读取当前进度并安排下一步。 |
| [02　面板家族与战斗界面](docs/uml/02.svg) | 面板共用显隐与初始化约定。战斗中可以暂停、调整设置或退出。 |
| [03　本地记录与两套榜单](docs/uml/03.svg) | 训练榜比较生存时间。特殊榜先按难度筛选，再选择时间或得分排序。 |
| [04　对话播放与通讯记录](docs/uml/04.svg) | 演出计划决定可读范围。单局回看与跨局已读进度分开保存。 |
| [05　剧情数据与演出指令](docs/uml/05.svg) | 同一段通讯可混排文字、立绘、背景与声音。各类指令共用演出基类。 |
| [06　特殊模式与战斗流程](docs/uml/06.svg) | 关卡表描述步骤顺序。遭遇流程衔接对话、编队战、首领战与结算。 |
| [07　训练场与炮台](docs/uml/07.svg) | 训练压力按生存时间推进。炮台负责选择发射位置和发射子弹。 |
| [08　玩家机体与武装](docs/uml/08.svg) | 机型资料负责基础属性，独立武装表处理主副炮。导弹区分复用前后的目标。 |
| [09　敌机与编队](docs/uml/09.svg) | 波次表决定何时进场，敌机资料决定如何移动、何时开火。 |
| [10　首领阶段与难度](docs/uml/10.svg) | 同一场战斗可选用不同的生命、移动与阵容规则。路线和阶段单独配置。 |
| [11　弹幕配置与发射](docs/uml/11.svg) | 同一发射器读取不同招式。排列方式和瞄准模式分别选择。 |
| [12　编队弹、命中与回收](docs/uml/12.svg) | 先形成弹阵，再释放。弹药和爆炸特效在不同时间归还对象池。 |
| [13　音乐、音效与设置](docs/uml/13.svg) | 音乐负责切换和恢复曲目，音效负责播放与回放。两者共享玩家设置。 |
| [14　视口、边界与鼠标](docs/uml/14.svg) | 战斗范围和装饰区域分别处理。准星跟随可消弹状态更新。 |
| [15　数据服务与通用工具](docs/uml/15.svg) | 数据管理器连接配置与进度。独立工具卡片只列用途，省略分散的调用关系。 |
| [16　编辑器工具](docs/uml/16.svg) | 开发工具只标注各自用途。玩家无需使用这些工具。 |

### 阅读示例 · 从菜单走到选机

从左侧的菜单引导出发，沿虚线可以找到引导进度、机体预览和各个入口。实线空心三角指向基类，圈加号标明嵌套类型的外层。

[![主菜单与新手引导](docs/uml/01.svg)](docs/uml/01.svg)
