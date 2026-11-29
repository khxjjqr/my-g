# Unity 2D 项目观察手册（维护用）

> **工程路径**：`E:\NEW GAME\My project (2)`
> **引擎版本**：6000.6.10f1（URP 2D，Input System 1.20.1）
> **生成时间**：2026-11-29 23:49（只读扫描工程文件生成，**未改动工程任何文件**）
> **配套文档**：[Unity2D-学习代码本.md](Unity2D-学习代码本.md) 讲"为什么/怎么踩坑"，本文件讲"**是什么 / 在哪 / 谁引用谁 / 怎么改**"。
> **用途**：接手维护时不必重新读代码，先看本文件定位；改完代码回来更新对应表格。

| 版本 | 日期 | 变更 |
|---|---|---|
| v1.0 | 2026-11-29 | 首次生成：树状图、19 个脚本清单、全 public 参数、9 条运行时流程、体检清单 |

---

## 目录

- [0. 怎么用这份文件](#0-怎么用这份文件)
- [1. 项目总览](#1-项目总览)
- [2. 树状图](#2-树状图)
  - [2.1 磁盘目录树](#21-磁盘目录树assets)
  - [2.2 SampleScene 对象树](#22-samplescene-对象树)
  - [2.3 hole 场景对象树](#23-hole-场景对象树)
  - [2.4 脚本引用关系图](#24-脚本引用关系图)
- [3. 脚本清单总表](#3-脚本清单总表)
- [4. public 类参数手册](#4-public-类参数手册)
  - [4.0 Player 参数总表（★重点）](#40-player-参数总表重点)
  - [4.1 PlayerRb2D](#41-playerrb2d)
  - [4.2 MapBounds](#42-mapbounds)
  - [4.3 CameraFollow](#43-camerafollow)
  - [4.4 PlayerHealth](#44-playerhealth)
  - [4.5 HealthBarUI](#45-healthbarui)
  - [4.6 InteractPrompt](#46-interactprompt)
  - [4.7 AutoFitBackground](#47-autofitbackground)
  - [4.8 DialogueTrigger](#48-dialoguetrigger)
  - [4.9 DialogueUI](#49-dialogueui)
  - [4.10 SceneDoor](#410-scenedoor)
  - [4.11 Chest](#411-chest)
  - [4.12 SpawnPoint](#412-spawnpoint)
  - [4.13 PersistentPlayer](#413-persistentplayer两个版本)
  - [4.14 LayerInfo](#414-layerinfo)
  - [4.15 CheckGround](#415-checkground)
  - [4.16 IInteractable](#416-iinteractable接口)
  - [4.17 模板/工具脚本](#417-模板工具脚本)
- [5. 运行时流程（进程）](#5-运行时流程进程)
- [6. 现状体检清单](#6-现状体检清单)
- [7. 维护操作手册](#7-维护操作手册)
- [8. 本文件怎么更新](#8-本文件怎么更新)
- [附录 A：本次扫描文件清单](#附录-a本次扫描文件清单)

---

## 0. 怎么用这份文件

| 你的问题 | 看哪一节 |
|---|---|
| 这个脚本挂在哪个物体上？ | [3. 脚本清单总表](#3-脚本清单总表) |
| 我想改角色速度 / 站位尺寸 / 血量 | [4.0 Player 参数总表](#40-player-参数总表重点) |
| 某个 public 字段是干嘛的、默认多少 | 第 4 章对应小节 |
| 为什么按 E 有反应 / 没反应 | [5.4 靠近交互](#54-p-04靠近交互)、[6. 体检清单](#6-现状体检清单) |
| 切场景后角色怎么没了 | [5.5 开门切场景](#55-p-05开门切场景)、体检 P0-3 |
| 哪些文件可以删 | [7.4 可安全删除清单](#74-可安全删除清单) |

**约定**：
- ⚠️ = 已知隐患，见第 6 章编号
- ★ = 高频改动点
- `SampleScene.unity:2370` 这种写法 = 场景 YAML 文件的行号，用于核对原始数据
- 「场景实际值」= 当前场景文件里存的值（不是代码默认值）

---

## 1. 项目总览

| 项目 | 值 | 位置 |
|---|---|---|
| 引擎版本 | 6000.6.10f1 | `ProjectSettings/ProjectVersion.txt:1` |
| 输入系统 | Input System 1.20.1（代码直接用 `Keyboard.current`） | `Packages/manifest.json:15` |
| 渲染管线 | URP 17.6.0 + 2D Renderer | `Assets/Settings/UniversalRP.asset`、`Renderer2D.asset` |
| 构建场景列表 | ① `Assets/Scenes/SampleScene.unity` ② `Assets/hole.unity` | `ProjectSettings/EditorBuildSettings.asset:7-13` |
| 自定义 Tag | 无（用内置 `Player` / `MainCamera`） | `ProjectSettings/TagManager.asset:6` |
| 物理层 | 5 = UI，6 = **UI2**（自定义名），其余默认 | `TagManager.asset:7-39` |
| **排序层** | **只有 `Default` 一个** ⚠️P1-2 | `TagManager.asset:40-43` |
| 平台 | Windows（当前工程无 platform 专用设置） | — |

**架构一句话**：每个场景各自带一个 `p1`（tag = Player），没有任何对象跨场景常驻；`PersistentPlayer` / `SpawnPoint` 脚本写好了但两个场景都没挂，所以"跨场景保留角色"目前**没有生效**。

---

## 2. 树状图

### 2.1 磁盘目录树（Assets）

标 `【在用】` = 被场景/代码引用；`【未用】` = 存在但没有任何引用；`【重复】` = 同名多份。

```
E:\NEW GAME\My project (2)\
├── Assets\
│   ├── PlayerRb2D.cs              【在用】角色移动（挂 p1）
│   ├── hole.unity                 【在用】构建场景②（空地图）
│   ├── Editor\
│   │   ├── FixBuildScenes.cs      【一次性】自动把 hole 加进 Build 列表，可删
│   │   └── PersistentPlayer.cs    【重复/未用】跨场景玩家（无 spawnId 的旧版）
│   │
│   ├── Fonts\
│   │   ├── zpix.ttf               【在用】像素中文字体
│   │   └── zpix SDF.asset         【在用】TMP 字体资产（UI 全靠它）
│   │
│   ├── NPC\
│   │   ├── DialogueTrigger.cs     【在用】挂在 Static Sprite 上（但 lines 为空）
│   │   └── DialogueUI.cs          【在用】挂在 Static Sprite 上（引用全空 ⚠️P0-4）
│   │
│   ├── player\
│   │   ├── PlayerHealth.cs        【在用】挂 p1
│   │   ├── HealthBarUI.cs         【在用】挂 Canvas/Panel
│   │   ├── InteractPrompt.cs      【在用】挂 Square（hole 里挂 Circle）
│   │   ├── AutoFitBackground.cs   【在用】挂 Canvas/PromptPanel
│   │   ├── 血条.aseprite           【在用】19 张血条帧
│   │   └── 交互键背景.aseprite     【在用】PromptPanel 的背景图
│   │
│   ├── Scenes\
│   │   ├── SampleScene.unity      【在用】主场景
│   │   ├── SampleScene.scenetemplate  【模板】可删
│   │   ├── 2dmap\
│   │   │   ├── New Palette.prefab     【palette】调色板
│   │   │   └── Unity 2D草地瓦片制作 (2)_0/_1.asset  【Tile 资产】
│   │   ├── SampleScene\
│   │   │   └── Box Volume Profile.asset   【未用】模板残留
│   │   ├── interactiable\
│   │   │   └── NewUXMLTemplate.uxml       【未用】UI Toolkit 模板残留
│   │   ├── Unity 2D草地瓦片制作 (2).png    【在用】Tile 贴图源
│   │   ├── Unity 2D草地瓦片制作 (2)_0.asset
│   │   ├── 地洞.aseprite / 地洞 (1).aseprite / 地洞 (2).aseprite  【素材备选】
│   │   ├── hole.unity             【重复】不是构建场景，可删
│   │   └── URP2DSceneTemplate.unity  【模板】
│   │
│   ├── Settings\
│   │   ├── CameraFollow.cs        【在用】挂 Main Camera（两个场景）
│   │   ├── MapBounds.cs           【未挂】地图边界查询器 ⚠️P0-2
│   │   ├── LayerInfo.cs           【未挂】图层鉴定，规则因排序层缺失失效 ⚠️P1-2
│   │   ├── CheckGround.cs         【未挂】Tilemap 地面判定（被 MapBounds 取代）
│   │   ├── Chest.cs               【未挂】宝箱交互，无实例
│   │   ├── SpawnPoint.cs          【未挂】出生点，无实例 ⚠️P0-3
│   │   ├── SceneDoor.cs           【在用】挂 Square
│   │   ├── InputSystem_Actions.inputactions   【定义用】代码未直接引用
│   │   ├── UniversalRP.asset / Renderer2D.asset / DefaultVolumeProfile.asset
│   │   ├── UniversalRenderPipelineGlobalSettings.asset
│   │   ├── Lit2DSceneTemplate.scenetemplate  【模板】
│   │   └── Scenes\
│   │       ├── IInteractable.cs   【在用】接口，被 3 个类实现
│   │       ├── PersistentPlayer.cs【重复/未挂】跨场景玩家（带 spawnId 的新版）
│   │       ├── hole.unity         【重复】可删
│   │       ├── first.unity        【未用】可删
│   │       └── URP2DSceneTemplate.unity  【模板】可删
│   │
│   ├── TextMesh Pro\              【在用】TMP 资源（LiberationSans + shader），勿删
│   ├── UI Toolkit\
│   │   └── PanelSettings.asset    【未用】UI Toolkit 残留
│   ├── Welcome\                   【模板】Unity 欢迎页，与玩法无关，可整目录删
│   │   ├── Welcome2DScript.cs     （namespace Unity.U2D.Welcome，internal 类）
│   │   └── Unity.2D.Welcome.asmdef
│   └── 素材\
│       ├── Slime.aseprite          【素材】怪物（代码里还没有怪物）
│       ├── 角色1 (1).png / (2).png  【素材】角色贴图
│       └── 红女角色1.aseprite / (1).aseprite  【素材】
│
├── Packages\manifest.json
├── ProjectSettings\
└── Library\        （缓存，不要手动改）
```

### 2.2 SampleScene 对象树

> 来自 `Assets/Scenes/SampleScene.unity`（2569 行）。7 个根对象 + 子对象。

```
SampleScene
├── Main Camera                        tag=MainCamera  pos(0,0,-10)  ortho size 5
│   ├── Camera
│   ├── AudioListener
│   ├── UniversalAdditionalCameraData
│   └── CameraFollow                 target → p1 的 RectTransform ★ smooth=5
│
├── Global Light 2D                    URP 2D 全局光（Sprite-Lit 材质依赖它，勿删）
│
├── Grid                               Cell Size (1,1,0)
│   └── Tilemap                        图层名 "Tilemap"，Ground 层的瓦片画在这里
│       ├── TilemapRenderer            sortingOrder = 0（比角色低，所以角色盖在上面）
│       ├── Tilemap
│       └── TilemapCollider2D          ⚠️ 没有 CompositeCollider2D，也没有 MapBounds
│
├── p1                                 ★玩家  tag=Player  layer=Default(0)
│   ├── RectTransform ⚠️P1-5           anchoredPos(-0.13, -2.91)  （本应是普通 Transform）
│   ├── SpriteRenderer                 sortingOrder=1 材质 Sprite-Lit
│   ├── CircleCollider2D  ⚠️P0-1        radius 0.5  Is Trigger = ✔（应为 ✘）
│   ├── Rigidbody2D      ⚠️P1-7        Dynamic / Gravity 1 / Constraints 无 / Interpolate 无
│   ├── PlayerRb2D       ★             MoveSpeed 5 / map = 空 ⚠️P0-2 / footSize (0.6,0.6)
│   ├── PlayerHealth                   maxHp 100 / hp 100 / debugKeys ✔
│   └── CanvasRenderer    ⚠️P1-6       残留组件
│
├── Square                             ★门（黑色方块占位）pos(-8.34, -1.54) sortingOrder 1
│   ├── SpriteRenderer
│   ├── CircleCollider2D               Is Trigger ✔（交互物就该是触发器）
│   ├── Animator                       有 controller（播放开门动画）
│   ├── InteractPrompt                 promptUI→Canvas/Text (TMP) / promptBg→Canvas/PromptPanel
│   │                                  / promptText→同上 TMP / interactRange 1.2 ★
│   └── SceneDoor                      targetScene "hole" / spawnId "semple" / prompt "按 E 进入" ★
│
├── Static Sprite                      ★对话 NPC（测试用，pos(0,0)）
│   ├── Rigidbody2D                    Kinematic
│   ├── BoxCollider2D                  Is Trigger ✘
│   ├── SpriteRenderer                 sortingOrder 1
│   ├── DialogueTrigger                speaker "村民" / lines = 空 ⚠️P0-4 / prompt "按 E 对话"
│   └── DialogueUI                     root/nameText/bodyText 全空 ⚠️P0-4
│
└── Canvas                             RenderMode ScreenSpace-Overlay  sortingOrder 1
    ├── CanvasScaler                   UiScaleMode = Constant Pixel Size ⚠️P2-6 (不随分辨率缩放)
    ├── GraphicRaycaster
    ├── RectTransform
    ├── PromptPanel     (inactive)     交互提示底板
    │   ├── Image                      精灵 = 交互键背景.aseprite
    │   └── AutoFitBackground          targetText→Canvas/Text (TMP) / padding(3.6,0.5)
    │                                  minWidth 19 / maxWidth 800 / minHeight 26
    ├── Text (TMP)      (inactive)     m_text "按e交互" / 字体 zpix SDF / 字号 13
    ├── EventSystem                    子物体（放 Canvas 下可用，但不规范）
    └── Panel                          ★血条底板 anchor(0,1) size(118.6, 10.3)
        ├── Image                      血条图（HealthBarUI 每帧换 sprite）
        ├── CanvasRenderer
        ├── Animator                   （残留，血条并不用 Animator）
        └── HealthBarUI                player→p1/PlayerHealth / frames[19] / fullPixels 19 ⚠️P1-8
                                       / drainSpeed 20
```

### 2.3 hole 场景对象树

> 来自 `Assets/hole.unity`（805 行）。**空地图**，只有 4 个根对象。

```
hole（构建场景②，由 Square 的 SceneDoor 进入）
├── Main Camera                       CameraFollow: target → hole 自己的 p1, smooth 5
├── Grid  Cell Size (1,1,0)
│   └── Tilemap                       ⚠️P2-4  m_Tiles 为空（一格瓦片都没画）
│       ├── TilemapRenderer
│       ├── Tilemap
│       └── TilemapCollider2D         有碰撞体但没瓦片 = 没有地面
├── Circle                            ★"返回门"占位（白色圆点）pos(-2.53, 0.40)
│   ├── SpriteRenderer                sortingOrder 1  size(1,1)
│   └── InteractPrompt                所有 UI 引用为空 ⚠️P1-1 / interactRange 1.2
│                                     ⚠️ 无 Collider2D、无 SceneDoor → 按 E 什么也不会发生（单向死路）
│                                     ⚠️ 场景里没有 MapBounds / SpawnPoint
└── p1                                ★另一个玩家实例 tag=Player
    ├── RectTransform ⚠️P1-5           anchoredPos(-0.13, -2.91)
    ├── SpriteRenderer                sortingOrder 1  size(0.2,0.2)
    ├── CircleCollider2D ⚠️P0-1        radius 0.5  Is Trigger = ✔
    ├── Rigidbody2D                   Dynamic / Gravity 1
    ├── PlayerHealth                  maxHp 100 / hp 100 / debugKeys ✔
    ├── PlayerRb2D                    MoveSpeed 5 / map 空 ⚠️P0-2 / footSize (0.6,0.6)
    └── CanvasRenderer ⚠️P1-6
```

### 2.4 脚本引用关系图

```
                        ┌──────────────── MapBounds（未挂任何物体）
                        │      ▲ map
                        │      │（当前为 null）
  Keyboard.current ──► PlayerRb2D ──► rb.linearVelocity
                        ▲
                        │ 挂在 p1 上（两场景各一份）
                        │
  p1 ── PlayerHealth ──OnHpChanged(int,int)──► HealthBarUI ──frames[0..18]──► 血条.aseprite
       （扣血/回血）                         （Canvas/Panel）

  Main Camera ── CameraFollow ──target──► p1

  Square ── InteractPrompt ──GetComponent<IInteractable>()──► SceneDoor
        │        │                                              │
        │        └──UI 引用──► Canvas/Text(TMP) + Canvas/PromptPanel
        │                                                       └──SceneManager.LoadScene("hole")
        └── Animator（占位动画）

  ★注意：InteractPrompt 是"每个可交互物一份"，不是挂在玩家身上。
        它自己用 GameObject.FindWithTag("Player") 找玩家。

  Static Sprite ── DialogueTrigger ──DialogueUI.Instance.Show()──► DialogueUI（同物体）
                                                                   ⚠️ 引用全空，且 Static Sprite
                                                                      没有 InteractPrompt，触发不到

  PersistentPlayer（未挂） ──SceneManager.sceneLoaded──► 重绑 CameraFollow.target
                                                          重绑 PlayerRb2D.map
                                                          移到 SpawnPoint（未挂 → 跳过）

  LayerInfo / CheckGround / Chest / SpawnPoint：脚本在，但没有任何物体挂它们。
```

---

## 3. 脚本清单总表

> 共 **19 个 .cs**，全部位于默认程序集 `Assembly-CSharp`（`Assets/Editor/` 两个进 `Assembly-CSharp-Editor`，`Assets/Welcome/` 进 `Unity.2D.Welcome`）。

| # | 文件 | 类 / 类型 | 挂载对象 | 状态 | 一句话职责 |
|---|---|---|---|---|---|
| 1 | `Assets/PlayerRb2D.cs` | `PlayerRb2D` | `p1`（两场景） | ★在用 | 八向移动 + 边界预判 |
| 2 | `Assets/Settings/CameraFollow.cs` | `CameraFollow` | `Main Camera`（两场景） | ★在用 | 平滑跟随玩家 |
| 3 | `Assets/Settings/MapBounds.cs` | `MapBounds` | **无** | ⚠️未挂 | 回答"这块地能站吗" |
| 4 | `Assets/Settings/LayerInfo.cs` | `ObjectKind`(枚举) + `LayerInfo` | **无** | ⚠️未挂 | 读排序层/物理层 → level |
| 5 | `Assets/Settings/CheckGround.cs` | `CheckGround` | **无** | 未挂 | 按 sortingOrder 判地面（旧方案） |
| 6 | `Assets/Settings/SceneDoor.cs` | `SceneDoor : IInteractable` | `Square` | ★在用 | 换场景 |
| 7 | `Assets/Settings/Chest.cs` | `Chest : IInteractable` | **无** | 无实例 | 开宝箱加物品 |
| 8 | `Assets/Settings/SpawnPoint.cs` | `SpawnPoint` | **无** | 无实例 | 标记出生点 |
| 9 | `Assets/Settings/Scenes/IInteractable.cs` | `IInteractable`(接口) | — | 在用 | 交互统一契约 |
| 10 | `Assets/Settings/Scenes/PersistentPlayer.cs` | `PersistentPlayer` | **无** | ⚠️未挂 | 跨场景玩家 + spawnId |
| 11 | `Assets/Editor/PersistentPlayer.cs` | `PersistentPlayer`（重名！） | 不能挂 | ⚠️死代码 | 旧版，缺 spawnId |
| 12 | `Assets/player/PlayerHealth.cs` | `PlayerHealth` | `p1` | ★在用 | 血量 + 事件广播 |
| 13 | `Assets/player/HealthBarUI.cs` | `HealthBarUI` | `Canvas/Panel` | ★在用 | 血条帧动画 |
| 14 | `Assets/player/InteractPrompt.cs` | `InteractPrompt` | `Square`、`Circle` | ★在用 | 靠近显示提示 + 按 E |
| 15 | `Assets/player/AutoFitBackground.cs` | `AutoFitBackground` | `Canvas/PromptPanel` | ★在用 | 底板跟随文字尺寸 |
| 16 | `Assets/NPC/DialogueTrigger.cs` | `DialogueTrigger : IInteractable` | `Static Sprite` | ⚠️半通 | 触发对话 |
| 17 | `Assets/NPC/DialogueUI.cs` | `DialogueUI` | `Static Sprite` | ⚠️半通 | 对话面板 + 单例 |
| 18 | `Assets/Editor/FixBuildScenes.cs` | `FixBuildScenes`(static) | — | 一次性 | 把 hole 加进 Build 列表 |
| 19 | `Assets/Welcome/Welcome2DScript.cs` | `Welcome2DScript`(internal) | — | 模板 | Unity 欢迎页按钮 |

---

## 4. public 类参数手册

> 每个字段标注：**默认值 → 场景实际值**、作用、改动影响。
> 改任何参数前先看 [4.0 Player 参数总表](#40-player-参数总表重点)。

### 4.0 Player 参数总表（★重点）

#### A. 脚本参数（Inspector 里能看到的）

| 参数 | 组件 | 类型 | 默认 | SampleScene | hole | 作用 | 改动影响 / 注意 |
|---|---|---|---|---|---|---|---|
| `MoveSpeed` ★ | PlayerRb2D | float | 5 | **5** | **5** | 每秒移动单位数（1 单位 = 1 格） | 改大后单帧 `step` 变大，边界试探的"斜角切角"更明显；>10 容易穿墙（无 Continuous） |
| `map` ⚠️P0-2 | PlayerRb2D | MapBounds | null | **空** | **空** | 边界查询器 | 为空 → 整段边界判定被跳过；修好后必须拖 MapBounds |
| `footSize` ★ | PlayerRb2D | Vector2 | (0.6,0.6) | **(0.6,0.6)** | **(0.6,0.6)** | 脚下矩形宽高，用于查格子 | 必须 < 1（否则窄道进不去）；改角色贴图尺寸后要重调 |
| `maxHp` ★ | PlayerHealth | int | 100 | **100** | **100** | 最大血量 | 改小不会自动补血，需同时调 `hp` |
| `hp` | PlayerHealth | int | 100 | **100** | **100** | 当前血量（Start 里 Clamp 到 0..maxHp） | 存档系统将来从这读 |
| `debugKeys` | PlayerHealth | bool | true | **✔** | **✔** | H 扣 10 / J 回 10 | 正式版本应关掉，否则误触 |

#### B. 组件参数（PlayerRb2D 不写、但直接决定手感的）

| 组件 | 参数 | SampleScene | hole | 说明 |
|---|---|---|---|---|
| Transform | 类型 | **RectTransform** ⚠️P1-5 | **RectTransform** | 非 UI 物体用 RectTransform，虽能跑但属历史遗留 |
| Transform | position | (-0.13, -2.91) | (-0.13, -2.91) | 出生位置（两个场景相同） |
| GameObject | Tag | `Player` | `Player` | `InteractPrompt` 靠它找玩家，**不能改** |
| GameObject | Layer | Default(0) | Default(0) | — |
| SpriteRenderer | sortingOrder | 1 | 1 | 与地图同层，靠 order 压住地面 |
| SpriteRenderer | 材质 | Sprite-Lit | Sprite-Lit | 依赖 `Global Light 2D` |
| CircleCollider2D | radius | 0.5 | 0.5 | 碰撞半径 |
| CircleCollider2D | **Is Trigger** | **✔** ⚠️P0-1 | **✔** | 应为 ✘，否则物理不阻挡 |
| Rigidbody2D | Body Type | Dynamic | Dynamic | — |
| Rigidbody2D | Gravity Scale | **1** ⚠️P1-7 | **1** | 代码 `Awake` 改成 0；场景看着是开着重力 |
| Rigidbody2D | Constraints | 无 ⚠️P1-7 | 无 | 代码 `Awake` 改成 FreezeRotation |
| Rigidbody2D | Interpolate | None ⚠️P1-7 | None | 代码 `Awake` 改成 Interpolate |
| Rigidbody2D | **Collision Detection** | **Discrete** ⚠️P1-7 | **Discrete** | 代码没设 → 高速会穿墙，建议 Continuous |
| Rigidbody2D | Mass | 1 | 1 | — |
| — | CanvasRenderer | 有 ⚠️P1-6 | 有 | 残留，无用途 |

> **数值自检**：`step = MoveSpeed × 0.02 = 0.1`，`half = footSize/2 = 0.3`，格子 = 1 单位。三者关系决定"一帧能不能跨格"，改任一个都要重算。

### 4.1 PlayerRb2D

- **位置**：`Assets/PlayerRb2D.cs`（**文件名必须 = 类名**）
- **挂载**：`p1`，`[RequireComponent(typeof(Rigidbody2D))]`
- **程序集**：Assembly-CSharp

| 成员 | 类型 | 默认 | 场景值 | 作用 / ⚠️ |
|---|---|---|---|---|
| `MoveSpeed` | float | 5 | 5 | 速度（单位/秒），★高频改 |
| `map` | MapBounds | null | **null** ⚠️ | 边界查询器 |
| `footSize` | Vector2 | (0.6,0.6) | (0.6,0.6) | 探测矩形 |

| public 方法 | 说明 |
|---|---|
| 无 | 全部逻辑在 `Awake / Update / FixedUpdate` 私有方法里 |

**生命周期行为**
- `Awake`：取 `rb`；`gravityScale=0`；`constraints=FreezeRotation`；`interpolation=Interpolate`
- `Update`：读 `Keyboard.current` 的 WASD / 方向键 → 写 `h, v`（**不在此移动**）
- `FixedUpdate`：`dir` 归一化 → `vel = dir*MoveSpeed` → `step = vel*fixedDeltaTime` → 逐轴问 `map.CanStandAt` → 清分量 → `rb.linearVelocity = vel`

### 4.2 MapBounds

- **位置**：`Assets/Settings/MapBounds.cs`
- **挂载**：**无**（建议挂 `Grid` 或 `Tilemap`）
- **设计位置**：查询器，不主动挡人

| 成员 | 类型 | 默认 | 作用 / ⚠️ |
|---|---|---|---|
| `walkable` | Tilemap[] | 空 | "可走"的 Tilemap 数组，一般拖 Ground |
| `CanStandAt(center, size)` | bool 方法 | — | 矩形覆盖的所有格子都存在瓦片 → true；数组为空直接 true（**静默失效**） |
| `GetLevelAt(worldPos)` | int 方法 | — | 单点查询，返回 1/0；目前无人调用 |

⚠️ 内部用 `walkable[0]` 做坐标换算：多个 Tilemap 必须在**同一个 Grid** 下；数组里有 null 元素会抛 NRE。

### 4.3 CameraFollow

- **位置**：`Assets/Settings/CameraFollow.cs`
- **挂载**：两个场景的 `Main Camera`

| 成员 | 类型 | 默认 | 场景值 | 作用 |
|---|---|---|---|---|
| `target` | Transform | null | **p1** | 跟随目标（切场景由 PersistentPlayer 重绑，但目前没人重绑） |
| `smooth` | float | 5 | **5** | 平滑度；0 ≈ 硬跟随 |
| `offset` | Vector3 | (0,0,-10) | **(0,0,-10)** | 2D 相机 z 必须 -10，**不要改成 0** |

`LateUpdate` 里用 `1 - exp(-smooth*dt)` 做帧率无关插值。⚠️ 没有地图边界夹紧（代码本里"带边界版"未落地）。

### 4.4 PlayerHealth

- **位置**：`Assets/player/PlayerHealth.cs`，挂 `p1`

| 成员 | 类型 | 默认 | 场景值 | 作用 |
|---|---|---|---|---|
| `maxHp` | int | 100 | 100 | 最大血量 |
| `hp` | int | 100 | 100 | 当前血量 |
| `debugKeys` | bool | true | ✔ | H 扣 10 / J 回 10 |
| `OnHpChanged` | `event Action<int,int>` | — | — | (当前, 最大)，UI 订阅 |
| `OnDied` | event Action | — | — | 血量归零时广播（**目前没人订阅**） |
| `Normalized` | float 属性 | — | — | hp/maxHp，0..1 |
| `TakeDamage(int)` | 方法 | — | — | 扣血 + 广播；hp<=0 或 amount<=0 直接返回 |
| `Heal(int)` | 方法 | — | — | 回血 + 广播，上限 maxHp |

⚠️ 没有无敌帧、没有受伤反馈、`OnDied` 无订阅者。

### 4.5 HealthBarUI

- **位置**：`Assets/player/HealthBarUI.cs`，挂 `Canvas/Panel`

| 成员 | 类型 | 默认 | 场景值 | 作用 / ⚠️ |
|---|---|---|---|---|
| `player` | PlayerHealth | null | **p1 的 PlayerHealth** | 数据源 |
| `barImage` | Image | null | **同物体 Image** | 显示用 |
| `frames` | Sprite[] | new Sprite[19] | **19 张（索引 0=空 … 18=满）** | 血条帧 |
| `fullPixels` | int | 18 | **19** ⚠️P1-8 | 满血对应帧索引；19 会被 Clamp 到 18，映射不均 |
| `drainSpeed` | float | 20 | **20** | 掉血动画速度（血/秒），0 = 瞬切 |

`OnEnable/OnDisable` 订阅/退订 `OnHpChanged`；`Update` 用 `MoveTowards` 追目标值。

### 4.6 InteractPrompt

- **位置**：`Assets/player/InteractPrompt.cs`
- **挂载**：**每个可交互物一份**（SampleScene 的 `Square`，hole 的 `Circle`）

| 成员 | 类型 | 默认 | 场景值（Square / Circle） | 作用 / ⚠️ |
|---|---|---|---|---|
| `promptUI` | GameObject | null | **Text (TMP) / 空** ⚠️P1-1 | 提示文字物体 |
| `promptBg` | GameObject | null | **PromptPanel / 空** | 提示底板 |
| `promptText` | TMP_Text | null | **Text (TMP) / 空** | 文字组件 |
| `defaultPrompt` | string | "按 E 交互" | 同 / 同 | ⚠️**代码从未使用**（Prompt 来自 IInteractable） |
| `interactRange` | float | 1.2 | 1.2 | 交互半径（格） |

`Start`：`FindWithTag("Player")` + `GetComponent<IInteractable>()`，取 `current.Prompt` 覆盖文字。
`Update`：比较平方距离；`DialogueUI.IsOpen` 时屏蔽；按 E → `current.Interact(gameObject)`。

### 4.7 AutoFitBackground

- **位置**：`Assets/player/AutoFitBackground.cs`，挂 `Canvas/PromptPanel`，`[ExecuteAlways]`（编辑期也生效）

| 成员 | 类型 | 默认 | 场景值 | 作用 |
|---|---|---|---|---|
| `targetText` | TMP_Text | 自动找子物体 | **Canvas/Text (TMP)** | 要跟随的文字 |
| `padding` | Vector2 | (28,14) | **(3.6, 0.5)** | 左右/上下内边距 |
| `minWidth` | float | 120 | **19** | 最小宽度 |
| `maxWidth` | float | 800 | **800** | 最大宽度 |
| `minHeight` | float | 48 | **26** | 最小高度 |

`LateUpdate`：`ForceMeshUpdate` → `preferredWidth/Height + padding` → Clamp → 向上取整 → 有变化才写 `sizeDelta`。
⚠️ 文字必须 `Wrapping = Off`，否则与面板互相限制形成循环。

### 4.8 DialogueTrigger

- **位置**：`Assets/NPC/DialogueTrigger.cs`，挂 `Static Sprite`

| 成员 | 类型 | 默认 | 场景值 | 作用 / ⚠️ |
|---|---|---|---|---|
| `speaker` | string | "村民" | 村民 | 说话人 |
| `lines` | string[] (`[TextArea]`) | 空 | **空** ⚠️P0-4 | 对话内容；为空时 Interact 什么都不做 |
| `prompt` | string | "按 E 对话" | 同 | 提示（经 `Prompt` 属性暴露） |
| `Interact(GameObject)` | 方法 | — | — | 调 `DialogueUI.Instance.Show(speaker, lines)` |

### 4.9 DialogueUI

- **位置**：`Assets/NPC/DialogueUI.cs`，挂 `Static Sprite`

| 成员 | 类型 | 默认 | 场景值 | 作用 / ⚠️ |
|---|---|---|---|---|
| `Instance` | static DialogueUI | — | — | 单例（`Awake` 里覆盖赋值，非严格单例） |
| `root` | GameObject | null | **null** ⚠️P0-4 | 对话面板根；`Show` 里 `root.SetActive(true)` 会 NRE |
| `nameText` | TMP_Text | null | **null** | 说话人文本 |
| `bodyText` | TMP_Text | null | **null** | 正文 |
| `IsOpen` | bool 属性 | — | — | `root != null && root.activeSelf`（root 空 → 永远 false） |
| `Show(speaker, lines)` | 方法 | — | — | 打开并渲染第 0 句 |
| `Close()` | 方法 | — | — | 关闭 |

翻页：`Update` 里按 E → `Advance()`；用 `openedFrame` 防止"开面板那一帧的 E 直接翻页"。

### 4.10 SceneDoor

- **位置**：`Assets/Settings/SceneDoor.cs`，挂 `Square`，`[RequireComponent(typeof(Collider2D))]`

| 成员 | 类型 | 默认 | 场景值 | 作用 / ⚠️ |
|---|---|---|---|---|
| `targetScene` | string | 空 | **"hole"** | 目标场景名（必须在 Build Settings 里） |
| `spawnId` | string | 空 | **"semple"** | 目标场景出生点 id（目前无人消费） |
| `prompt` | string | "按 E 进入" | 同 | 提示文字 |
| `Prompt` | string 属性 | — | — | `IInteractable` 实现 |
| `Interact(GameObject)` | 方法 | — | — | 找 PersistentPlayer 写 spawnId → `LoadScene` |

### 4.11 Chest

- **位置**：`Assets/Settings/Chest.cs`，**无实例**

| 成员 | 类型 | 默认 | 作用 |
|---|---|---|---|
| `itemName` | string | "金币" | 物品名（只用于 Debug.Log） |
| `amount` | int | 10 | 数量 |
| `openedSprite` | Sprite | null | 打开后的贴图 |
| `prompt` | string | "按 E 打开" | 提示 |
| `Interact` | 方法 | — | 只开一次；换图 + `Debug.Log` |

⚠️ 没有背包/计数系统，`opened` 状态不存档，切场景重置。

### 4.12 SpawnPoint

- **位置**：`Assets/Settings/SpawnPoint.cs`，**无实例**

| 成员 | 类型 | 默认 | 作用 |
|---|---|---|---|
| `id` | string | "default" | 出生点标识，**从未被读取** |

### 4.13 PersistentPlayer（两个版本）

| 文件 | 程序集 | 能否挂 | 差异 |
|---|---|---|---|
| `Assets/Settings/Scenes/PersistentPlayer.cs` | Assembly-CSharp | 能 | **有 `internal string spawnId`**；`OnSceneLoaded` 里重绑 `MapBounds` |
| `Assets/Editor/PersistentPlayer.cs` | Assembly-CSharp-Editor | 不能（编辑器程序集） | **没有 spawnId**；用 `Object.FindFirstObjectByType` 旧写法 ⚠️P1-3 |

| 成员 | 说明 |
|---|---|
| `Instance` | 静态单例（重复时 `Destroy(gameObject)`） |
| `spawnId` | 只在新版存在，`internal`，供 `SceneDoor` 写入 |
| `Awake` | 单例化 + `DontDestroyOnLoad` |
| `OnSceneLoaded` | 重绑 `CameraFollow.target`；重绑 `PlayerRb2D.map`；把玩家挪到 `SpawnPoint` |

⚠️ 两个场景都**没挂**它 → 这些"重绑/出生点"逻辑一条都没跑。

### 4.14 LayerInfo

- **位置**：`Assets/Settings/LayerInfo.cs`，**无实例**，`[DisallowMultipleComponent]`

| 成员 | 类型 | 默认 | 作用 / ⚠️ |
|---|---|---|---|
| `kind` | ObjectKind | None | 自动识别：Map / Character / None |
| `sortingLayerName` | string | "无" | 运行时读到的排序层名 |
| `sortingOrder` | int | 0 | 运行时读到 |
| `layerIndex` / `physicsLayerName` | int / string | 0 / "无" | 物理层 |
| `level` | int | 0 | 自定义层级 |
| `groundSortingLayer` | string | **"Ground"** ⚠️P1-2 | 工程里没有这个排序层 |
| `characterSortingLayer` | string | **"Characters"** ⚠️P1-2 | 同上 |
| `groundLevel` / `characterLevel` | int | 1 / 3 | level 映射 |
| `includeChildren` | bool | true | 子物体找 Renderer |
| `Refresh()` | 方法 | — | 重新识别（有 `[ContextMenu("重新识别")]`） |
| `IsMap` / `IsCharacter` / `IsGround` / `IsPlayerLayer` | bool 属性 | — | 查询 |
| `Get(GameObject)` / `TryGet(GameObject, out)` | static | — | 取或加组件 |

### 4.15 CheckGround

- **位置**：`Assets/Settings/CheckGround.cs`，**无实例**（被 MapBounds 取代的旧方案）

| 成员 | 类型 | 默认 | 作用 |
|---|---|---|---|
| `isGround` | bool | false | `sortingOrder >= 0` → true |
| `level` | int | 0 | 地面=1，否则 0 |

### 4.16 IInteractable（接口）

| 成员 | 说明 |
|---|---|
| `string Prompt { get; }` | 提示文字 |
| `void Interact(GameObject interactor)` | 交互时执行 |

实现者：`SceneDoor`、`Chest`、`DialogueTrigger`。**接口不能挂到物体上**（Inspector 里只会让你选具体 MonoBehaviour）。

### 4.17 模板/工具脚本

| 脚本 | 说明 |
|---|---|
| `Welcome2DScript` | `namespace Unity.U2D.Welcome`，**internal** 类；`static void Open2DLandingPage()` 打开 Unity 官网。属模板，可删 |
| `FixBuildScenes` | `[InitializeOnLoad]` 静态类，编辑器加载时把 `Assets/hole.unity` 加进 Build 列表；运行过一次即可删 |

---

## 5. 运行时流程（进程）

### 5.1 启动装配顺序

| 阶段 | 频率 | 参与的脚本 | 做什么 |
|---|---|---|---|
| `Awake` | 1 次 | PlayerRb2D / DialogueUI / LayerInfo / PersistentPlayer | 取 `rb`、改重力/约束/插值、设单例、隐藏对话面板 |
| `OnEnable` | 每次激活 | HealthBarUI / PersistentPlayer / AutoFitBackground | 订阅 `OnHpChanged`、订阅 `sceneLoaded`、取 `RectTransform` |
| `Start` | 1 次 | PlayerHealth / HealthBarUI / InteractPrompt | 血量 Clamp + 首次广播；血条初始化；找玩家 + 取 Interactable |
| `Update` | 每渲染帧 | PlayerRb2D / PlayerHealth / InteractPrompt / DialogueUI | 采样键盘 |
| `FixedUpdate` | **50 Hz** | PlayerRb2D | 算速度 + 边界试探 + 交给物理 |
| `LateUpdate` | 每渲染帧 | CameraFollow / AutoFitBackground | 相机跟随、底板尺寸 |
| `sceneLoaded` | 切场景后 | PersistentPlayer（**未挂**） | 重绑相机 / 地图 / 出生点 |

### 5.2 单帧时间线

```
[渲染帧开始]
 ├─ Update（顺序不保证）
 │   ├─ PlayerRb2D          读 WASD → h,v
 │   ├─ PlayerHealth        H 扣血 / J 回血（debugKeys 打开时）
 │   ├─ InteractPrompt      算距离 → 显示/隐藏提示 → E 触发 Interact
 │   └─ DialogueUI          面板打开时 E 翻页
 │
 ├─ FixedUpdate ×N（50Hz，可能 0 或 1 次/帧）
 │   └─ PlayerRb2D          vel = dir*speed；step；两轴试探；rb.linearVelocity
 │                          ↓
 │                       物理引擎解算碰撞、移动、插值
 │
 ├─ LateUpdate
 │   ├─ CameraFollow        Lerp 到玩家位置
 │   └─ AutoFitBackground   按文字尺寸改底板
 │
 └─ 渲染
```

> ⚠️ E 键被 `InteractPrompt` 和 `DialogueUI` **同时读取**：靠 `DialogueUI.IsOpen` 与 `openedFrame` 互斥，改交互键时两处都要动。

### 5.3 P-02：移动

```
Keyboard.current（W/A/S/D、方向键）
  → PlayerRb2D.Update 写 h,v
  → FixedUpdate: dir=(h,v)，|dir|>1 则归一化
  → vel = dir * MoveSpeed
  → step = vel * 0.02
  → [map != null ? 逐轴试探 : 跳过]
  → rb.linearVelocity = vel
  → 引擎移动 → 下一帧重复
```
失效点：`Keyboard.current == null`（没插键盘/输入系统没生效）、`rb` 为 null（脚本挂错物体，报 Error 并 `enabled=false`）。

### 5.4 P-04：靠近交互

```
InteractPrompt.Update
  ├─ player == null ? return          （tag 不是 Player 就永远不工作）
  ├─ delta² <= interactRange² ?
  ├─ DialogueUI.Instance?.IsOpen → 屏蔽
  ├─ Show(near)：promptUI.SetActive / promptBg.SetActive
  └─ E 按下 → current.Interact(gameObject)
                └─ SceneDoor / Chest / DialogueTrigger
```
前提：`GetComponent<IInteractable>()` 必须非空（同一个物体上要有实现类），否则 `current == null` 直接 return。

### 5.5 P-05：开门切场景

```
按 E
 → SceneDoor.Interact
   ├─ targetScene 为空 → return
   ├─ FindAnyObjectByType<PersistentPlayer>()  →  目前 = null（没人挂）
   └─ SceneManager.LoadScene("hole")
        ↓
     SampleScene 全部销毁（p1 也销毁）
        ↓
     hole 场景加载：自带的 p1 / Main Camera(CameraFollow) / Circle
        ↓
     sceneLoaded 事件（PersistentPlayer 未挂 → 无人响应）
```
结果：能进 hole；但 hole **没有返回门**（`Circle` 只有 InteractPrompt，没有 SceneDoor）→ 单向，只能停止运行回编辑器。

### 5.6 P-06：受伤 → 血条

```
PlayerHealth.TakeDamage(10)
  ├─ hp = max(0, hp-10)
  ├─ OnHpChanged?.Invoke(hp, maxHp)
  │     └─ HealthBarUI.OnHpChanged → targetHp = cur
  └─ hp == 0 → OnDied（无人订阅）
        ↓
HealthBarUI.Update（每帧）
  └─ shownHp 向 targetHp 逼近（drainSpeed 20/秒）
       └─ Apply：p = hp/max → px = round(p*19) → frames[px]
```

### 5.7 P-07：对话（当前走不通）

```
DialogueTrigger.Interact
  └─ lines 为空 → 直接不执行 ❌
     （即使有内容 → DialogueUI.Instance.Show → root == null → NullReferenceException）
另外 Static Sprite 上没挂 InteractPrompt → 连"按 E"都触发不到 ❌
```

### 5.8 P-08 / P-09：相机与底板

```
LateUpdate 顺序（不保证，但都是写入自己的 transform）
  ├─ CameraFollow: pos = Lerp(pos, target+offset, 1-exp(-5*dt))   → 无边界夹紧
  └─ AutoFitBackground: ForceMeshUpdate → sizeDelta = ceil(text+padding)（有变化才写）
```

---

## 6. 现状体检清单

> 以"打开工程就能验证"为准。证据里的行号是文件行号。

| 编号 | 优先级 | 问题 | 证据 | 现象 | 修法 |
|---|---|---|---|---|---|
| P0-1 | 🔴 | 玩家的 `CircleCollider2D` **Is Trigger = ✔** | `SampleScene.unity:2272`、`hole.unity:713` | 角色不是实体，物理完全不阻挡（配合 P0-2 就是"能走出地图"的根因） | Inspector 取消勾选 Is Trigger |
| P0-2 | 🔴 | 两个场景都**没有 MapBounds**，`PlayerRb2D.map` 为空 | `SampleScene.unity:2370`、`hole.unity:654` | 边界判定整段跳过 | Grid 或 Tilemap 上 `Add Component → MapBounds`，拖 Ground 的 Tilemap，再把该物体拖进 p1 的 `map` |
| P0-3 | 🔴 | 两场景都没挂 `PersistentPlayer`，也没有 `SpawnPoint`；hole 没有返回门 | `hole.unity` 全文无 SceneDoor/SpawnPoint | 切场景后状态不保留；hole 是死路 | 给 p1 加 `PersistentPlayer` + 各场景放 `SpawnPoint`；hole 的 `Circle` 加 `SceneDoor`（targetScene "SampleScene"） |
| P0-4 | 🔴 | 对话系统三处断链：`DialogueUI` 引用全空、`DialogueTrigger.lines` 空、`Static Sprite` 没有 InteractPrompt | `SampleScene.unity:1619`、`1633-1635` | 按 E 无反应；强行触发会 NRE | 建对话面板 → 拖 root/nameText/bodyText；填 lines；给 NPC 加 InteractPrompt 并拖 UI |
| P1-1 | 🟠 | hole 的 `InteractPrompt` 三个 UI 引用全空 | `hole.unity:438-440` | hole 里没有"按 E"提示 | 拖 hole 场景自己的提示 UI，或先删掉该组件 |
| P1-2 | 🟠 | **排序层只有 `Default`**，没有 Ground/Characters | `TagManager.asset:40-43` | `LayerInfo` 的规则永不匹配；分层靠 sortingOrder 硬凑 | Project Settings → Tags and Layers 加 Ground / Characters；再决定是否用 LayerInfo |
| P1-3 | 🟠 | 两个文件都叫 `PersistentPlayer.cs`（一个在 `Editor/`） | `Assets/Editor/PersistentPlayer.cs`、`Assets/Settings/Scenes/PersistentPlayer.cs` | 编辑器程序集版永远挂不上；改错文件会"改了没反应" | 删掉 `Assets/Editor/PersistentPlayer.cs`，只保留 `Settings/Scenes` 那份 |
| P1-4 | 🟠 | 场景/模板冗余：3 份 hole、first.unity、2 个 scenetemplate、URP2DSceneTemplate | 见 2.1 标【重复】【模板】 | 容易打开错场景、提交错文件 | 按 7.4 清单删除 |
| P1-5 | 🟠 | p1 用 **RectTransform** 而非 Transform | `SampleScene.unity:2339`、`hole.unity:780` | 能用，但后续加 UI/物理组件会踩坑 | 新建空物体 + 重挂组件迁移（**会丢引用**，先备份场景） |
| P1-6 | 🟠 | p1 上残留 `CanvasRenderer` | `SampleScene.unity:2414`、`hole.unity:618` | 无功能影响 | 右键 Remove Component |
| P1-7 | 🟠 | Rigidbody2D 场景值与代码不一致，且 **Collision Detection = Discrete** | `SampleScene.unity:2372-2398` | 场景里看着"开着重力"，排查时容易误判；高速可能穿墙 | 把 gravity 0 / FreezeRotation / Interpolate 直接存进场景；代码里加 `collisionDetectionMode = Continuous` |
| P1-8 | 🟠 | `HealthBarUI.fullPixels = 19` 但帧数组 19 项（0..18） | `SampleScene.unity:256` | 帧映射不均（会被 Clamp 到 18） | 改成 18 |
| P1-9 | 🟠 | `InteractPrompt` 每物一份，UI 引用要逐个拖 | 设计如此 | 新加交互物常忘拖 → 没提示但能按 E | 按 7.2 清单操作 |
| P2-1 | 🟡 | `Chest` / `SpawnPoint` / `LayerInfo` / `CheckGround` 全是空挂载 | 3. 表格 | 写了没人用 | 要么用，要么删 |
| P2-2 | 🟡 | hole 的 Tilemap `m_Tiles` 为空 | `hole.unity:220` | 进 hole 只有一片空白 | 画地图或复制 SampleScene 的 Tilemap |
| P2-3 | 🟡 | `InteractPrompt.defaultPrompt` 是死字段 | `InteractPrompt.cs:10` | 改了没效果（真值来自 IInteractable.Prompt） | 删字段或接上 |
| P2-4 | 🟡 | 物体名无语义：`p1` / `Square` / `Circle` / `Static Sprite` | 2.2、2.3 | Hierarchy 里认不出 | 重命名 Player / Door / NPC_村民 |
| P2-5 | 🟡 | `CanvasScaler` = Constant Pixel Size | `SampleScene.unity:2162` | 换分辨率 UI 会错位 | 改 Scale With Screen Size + 参考分辨率 |
| P2-6 | 🟡 | 玩家开着重力叠加 `gravityScale=1`，代码每帧改回 0 | — | 编辑器预览里角色会掉 | 无需修，知道即可 |
| P2-7 | 🟡 | `PlayerHealth.OnDied` 无订阅者 | — | 死亡没有任何表现 | 接 GameOver UI / 重生 |

---

## 7. 维护操作手册

### 7.1 改数值去哪改

| 想改什么 | 改哪里 | 关联参数 |
|---|---|---|
| 跑得快/慢 | `p1 → PlayerRb2D → MoveSpeed` | 同时看 `footSize`（切角）、`Collision Detection`（穿墙） |
| 角色卡墙 / 走不进水道 | `footSize`（0.55~0.7） | 改贴图尺寸后必须重调 |
| 血量 | `p1 → PlayerHealth → maxHp / hp` | `HealthBarUI.fullPixels` 要 = `frames.Length - 1` |
| 掉血动画速度 | `Canvas/Panel → HealthBarUI → drainSpeed` | 0 = 瞬切 |
| 相机跟得紧不紧 | `Main Camera → CameraFollow → smooth` | 0 ≈ 硬跟随 |
| 交互距离 | 各交互物的 `InteractPrompt → interactRange` | 以格为单位（1 = 一格） |
| 提示文字内容 | 交互物身上实现类的 `prompt` 字段 | `SceneDoor.prompt` / `Chest.prompt` / `DialogueTrigger.prompt` |
| 提示底板大小 | `PromptPanel → AutoFitBackground → padding / minWidth` | 文字 `Wrapping` 必须 Off |
| 去哪个场景 | `SceneDoor.targetScene` | 必须已加进 Build Settings |

### 7.2 新增一个"按 E 交互"的东西（5 步）

1. 建物体（Sprite + Collider2D，**勾 Is Trigger**）
2. 新建/复用实现 `IInteractable` 的脚本并挂上（或直接挂 `Chest`）
3. `Add Component → Interact Prompt`，**拖 3 个 UI 引用**（promptUI / promptBg / promptText）
4. 确认玩家 tag 是 `Player`（否则找不到玩家）
5. 试运行：走近 1.2 格，提示出现 → 按 E 生效

### 7.3 新增一个场景（6 步自检）

1. 场景加进 `Build Settings`（顺序无所谓，按名字加载）
2. 场景里要有 **tag=Player 的物体**（否则 `InteractPrompt` 找不到玩家）
3. 场景里 `Main Camera` 挂 `CameraFollow` 并拖 target
4. 场景里 `Grid`（或 Tilemap）挂 `MapBounds`，把该物体拖进玩家的 `map`
5. 放一个 `SpawnPoint`，并在玩家上挂 `PersistentPlayer`（如果要做跨场景）
6. 每个可交互物都要有自己的 `InteractPrompt` + UI 引用

### 7.4 可安全删除清单

| 文件 | 理由 |
|---|---|
| `Assets/Editor/FixBuildScenes.cs` | 一次性脚本，已把 hole 加进 Build 列表 |
| `Assets/Editor/PersistentPlayer.cs` | 重名死代码（P1-3） |
| `Assets/Scenes/hole.unity` | 构建用的是 `Assets/hole.unity` |
| `Assets/Settings/Scenes/hole.unity` | 同上 |
| `Assets/Settings/Scenes/first.unity` | 无引用 |
| `Assets/Settings/Scenes/URP2DSceneTemplate.unity`、`URP2DSceneTemplate` 相关 | 模板 |
| `Assets/Scenes/SampleScene.scenetemplate`、`Assets/Settings/Lit2DSceneTemplate.scenetemplate` | 模板 |
| `Assets/Scenes/interactiable/NewUXMLTemplate.uxml` | UI Toolkit 误建（代码本待办里也有） |
| `Assets/Scenes/SampleScene/Box Volume Profile.asset` | 模板残留 |
| `Assets/UI Toolkit/PanelSettings.asset` | UI Toolkit 残留（确认无 UIDocument 后可删） |
| `Assets/Welcome/` 整个目录 | Unity 欢迎页模板 |
| `Assets/Settings/CheckGround.cs` | 被 MapBounds 取代 |

> ⚠️ 删 `.cs` 前确认没有物体挂着它（上表已确认无实例）；删场景前确认 Build Settings 没引用。

---

## 8. 本文件怎么更新

1. **改了脚本的 public 字段/方法** → 更新第 4 章对应表格 + 第 3 章状态列。
2. **挂了新组件/新物体** → 更新 2.2 / 2.3 对象树，并在第 5 章补流程。
3. **修了第 6 章某条** → 该行加 ✅ 并写日期，不要删行（便于追溯）。
4. **重新扫描的方法**：读 `Assets/**/*.cs`、`Assets/**/*.unity`（用 `m_Name` / `m_Component` / `m_Script` / `EditorClassIdentifier` 定位）、`ProjectSettings/TagManager.asset`、`ProjectSettings/EditorBuildSettings.asset`、`Packages/manifest.json`。
5. 本文件与 `Unity2D-学习代码本.md` 分工：**代码本 = 踩坑与原理**，本文件 = **现状与地图**。两边同时改时，先改代码本再改这里。

---

## 附录 A：本次扫描文件清单

**脚本（19 个，全部通读）**

```
Assets/PlayerRb2D.cs                     56 行
Assets/Settings/CameraFollow.cs          20 行
Assets/Settings/MapBounds.cs             42 行
Assets/Settings/LayerInfo.cs             85 行
Assets/Settings/CheckGround.cs           25 行
Assets/Settings/SceneDoor.cs             24 行
Assets/Settings/Chest.cs                 24 行
Assets/Settings/SpawnPoint.cs             6 行
Assets/Settings/Scenes/IInteractable.cs  10 行
Assets/Settings/Scenes/PersistentPlayer.cs 37 行
Assets/Editor/PersistentPlayer.cs        36 行
Assets/Editor/FixBuildScenes.cs          41 行
Assets/player/PlayerHealth.cs            55 行
Assets/player/HealthBarUI.cs             57 行
Assets/player/InteractPrompt.cs          58 行
Assets/player/AutoFitBackground.cs       57 行
Assets/NPC/DialogueTrigger.cs            16 行
Assets/NPC/DialogueUI.cs                 64 行
Assets/Welcome/Welcome2DScript.cs        13 行
```

**场景（2 个，构建列表内）**

- `Assets/Scenes/SampleScene.unity`（2569 行）
- `Assets/hole.unity`（805 行）

**工程设置（4 个）**

- `ProjectSettings/ProjectVersion.txt`
- `ProjectSettings/TagManager.asset`
- `ProjectSettings/EditorBuildSettings.asset`
- `Packages/manifest.json`

**未扫描**：`Library/`（缓存）、`Assets/TextMesh Pro/`（第三方资源）、贴图/音频二进制内容。场景中 `m_Tiles` 的瓦片数据（只确认了非空/空）。
