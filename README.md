# Universe Adventure

**Windows x64 · Unity 2021.3 · 单人弹幕射击 / Single-player bullet hell**

[简体中文](#zh) · [English](#en) · [UML](#uml) · [素材署名 / Credits](CREDITS.md) · [使用条款 / Terms](LICENSE)

<a id="zh"></a>

## 简体中文

刚调到新基地，你的舰载系统还没来得及同步个人档案。先在训练场交一份成绩，再听听无线电里有什么新任务。飞行员，记得留意翻译栏。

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

### 发布范围

仅提供 Windows 可运行版本、必要运行文件和说明。部分脚本从付费教程逐步改写，**不公开 Unity 工程、C# 源文件或教程资料**。运行时包含编译后的程序集和 XML 数据。游戏仅供个人非商业试玩，请勿将本作或其中素材用于商业内容。独立许可的第三方素材按原条款处理，详见 [LICENSE](LICENSE)。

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

**Binary distribution only.** Parts of the code were developed from a paid tutorial. The Unity project, C# source and tutorial materials are not distributed. Personal, non-commercial play only. See [terms](LICENSE) and [asset credits](CREDITS.md).

<a id="uml"></a>

## 核心类图 / Selected class diagram

从左侧的菜单流程和战斗流程看起。实线表示持有引用，实心菱形表示由该类创建并管理，虚线表示调用或临时使用。图中省略了部分参数、Unity 基类和界面组件。

```mermaid
classDiagram
    direction LR
    MenuFlowController ..> GameFlowController : reads progress
    MenuFlowController --> DialogueSequencePlayer
    BossEncounterFlow --> DialogueSequencePlayer
    DialogueSequencePlayer *-- DialogueStage : stages portraits
    DialogueSequencePlayer ..> DialogueJournal : records visits
    DialogueSequencePlayer ..> SoundEffMgr : plays audio
    BossEncounterFlow *-- StageFlowController : reads steps
    BossEncounterFlow *-- EnemyWaveController : runs waves
    BossEncounterFlow *-- BossBattleController : runs formation
    BossBattleController ..> BossController
    EnemyWaveController ..> CombatPool : rents enemies
    Enemy ..> CombatPool : returns on despawn
    Player --> PlayerWeapon
    PlayerWeapon ..> CombatPool : rents shots
    PlayerWeapon ..> PlayerShot
    PlayerShot --> Enemy : verifies spawn version
    StageFlowController : Next()
    EnemyWaveController : Begin(id)
    EnemyWaveController : Tick()
    EnemyWaveController : End()
    BossBattleController : Begin(id)
    BossBattleController : End()
    DialogueSequencePlayer : Play(sceneId, finished)
    CombatPool : Rent(prefab, position, rotation)
    CombatPool : Return(instance)
```
