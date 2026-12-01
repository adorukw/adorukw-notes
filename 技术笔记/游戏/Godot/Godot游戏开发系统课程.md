# Godot 游戏开发系统课程

> **从零基础到独立开发自己的游戏**
> 适用版本：Godot 4.x（推荐 4.2 及以上）
> 课程结构：12 章 × 3 讲，共 36 讲，每讲包含「概念 → 原理 → 例子 → 总结」四个部分

---

## 课程总览

- **总讲数**：36 讲（12 章，每章 3 讲）
- **课程定位**：Godot 是一个功能完整的开源游戏引擎，知识体系横跨引擎概念、编程语言、2D/3D 渲染、物理模拟、UI 设计、音频、着色器与工程发布，属于复杂主题，因此采用系统化长课程设计。
- **适用人群**：零基础爱好者、想转入独立游戏开发的程序员、Unity/其他引擎使用者、游戏设计专业学生。

**学习目标**——完成本课程后，你将能够：

1. 深刻理解 Godot「节点—场景」核心思想，掌握 GDScript 编程；
2. 独立完成一款 2D 平台跳跃游戏的完整开发（角色、敌人、UI、音效、存档）；
3. 具备 3D 场景搭建、光照环境与第一/第三人称角色控制能力；
4. 理解游戏架构模式：单例、状态机、场景管理、事件驱动；
5. 掌握音频、粒子、着色器等进阶系统；
6. 会用 Profiler 定位性能问题，并将游戏导出发布到主流平台。

**学习路径**：基础篇（第 1-9 讲）→ 2D 核心篇（第 10-21 讲）→ 架构篇（第 22-27 讲）→ 3D 与进阶篇（第 28-36 讲）

**学习方法建议**：

- 每讲例子务必亲手在编辑器中跑一遍，Godot 是「做中学」的技能；
- 每章结束后做一次小练习：不看讲义，凭记忆重写核心代码；
- 遇到 API 疑问，编辑器内按 `F1` 搜索类文档，或查阅官方文档（docs.godotengine.org，提供中文版）。

## 详细章节目录

**第 1 章　初识 Godot（第 1-3 讲）**
- 第 1 讲　游戏引擎与 Godot 全景
- 第 2 讲　环境搭建与编辑器导览
- 第 3 讲　第一个项目：Hello Godot

**第 2 章　核心基石：节点与场景（第 4-6 讲）**
- 第 4 讲　节点（Node）：万物皆节点
- 第 5 讲　场景（Scene）：组件化的积木
- 第 6 讲　场景树与节点生命周期

**第 3 章　GDScript 编程基础（第 7-9 讲）**
- 第 7 讲　变量、数据类型与运算符
- 第 8 讲　流程控制与函数
- 第 9 讲　类、继承与节点脚本

**第 4 章　信号与输入系统（第 10-12 讲）**
- 第 10 讲　信号（Signal）：节点间的对话
- 第 11 讲　输入系统与动作映射
- 第 12 讲　组、实例化与节点通信全景

**第 5 章　2D 渲染基础（第 13-15 讲）**
- 第 13 讲　Sprite2D 与纹理资源
- 第 14 讲　坐标系、变换与 Node2D
- 第 15 讲　Camera2D 摄像机与视口

**第 6 章　2D 动画系统（第 16-18 讲）**
- 第 16 讲　帧动画：AnimatedSprite2D
- 第 17 讲　关键帧动画：AnimationPlayer
- 第 18 讲　补间动画：Tween

**第 7 章　2D 物理系统（第 19-21 讲）**
- 第 19 讲　物理基础：碰撞形状与物理体
- 第 20 讲　CharacterBody2D：平台角色控制
- 第 21 讲　RigidBody2D、Area2D 与射线检测

**第 8 章　UI 系统与交互（第 22-24 讲）**
- 第 22 讲　Control 节点与容器布局
- 第 23 讲　常用 UI 控件实战
- 第 24 讲　主题（Theme）与多分辨率适配

**第 9 章　游戏架构与工程化（第 25-27 讲）**
- 第 25 讲　Autoload 单例与全局状态
- 第 26 讲　状态机模式与敌人 AI
- 第 27 讲　场景切换与游戏流程管理

**第 10 章　3D 游戏开发（第 28-30 讲）**
- 第 28 讲　3D 基础：网格、材质与光照
- 第 29 讲　3D 物理与角色控制
- 第 30 讲　3D 环境、摄像机与视觉技巧

**第 11 章　进阶系统（第 31-33 讲）**
- 第 31 讲　音频系统：从音效到背景音乐
- 第 32 讲　粒子系统：GPUParticles2D
- 第 33 讲　着色器（Shader）入门

**第 12 章　数据、优化与发布（第 34-36 讲）**
- 第 34 讲　保存与加载：JSON 与 Resource
- 第 35 讲　性能优化基础
- 第 36 讲　多平台导出与课程总结

---
## 第 1 章　初识 Godot

> 本章目标：理解 Godot 是什么、为什么值得学，搭好环境并跑通第一个项目，建立「节点 → 场景 → 脚本 → 运行」的最小闭环。

### 第 1 讲　游戏引擎与 Godot 全景

#### 概念

- **游戏引擎（Game Engine）**：把游戏开发中反复出现的通用功能——渲染、物理、音频、输入、资源管理、脚本、编辑器——封装成一套可复用的开发框架。你只需要专注于「你的游戏有什么不一样」。
- **Godot**：一款 **完全开源（MIT 协议）、完全免费、无任何抽成** 的一体化 2D/3D 游戏引擎，由社区与 Godot 基金会维护，自带编辑器、脚本语言与导出工具链。

#### 原理

任何电子游戏在底层都跑着同一个循环：**输入 → 更新逻辑 → 渲染画面**，每秒重复 30~240 次。如果不用引擎，你需要自己写窗口管理、GPU 调用、碰撞检测、音频混音……引擎的价值就在于把这些「轮子」造好并暴露成好用的 API。

Godot 与 Unity/Unreal 相比的差异化设计：

| 维度 | Godot | Unity | Unreal |
|---|---|---|---|
| 授权 | MIT 开源，零抽成 | 个人版免费，营收抽成 | 免费，营收抽成 5% |
| 体积 | 编辑器约 100 MB，免安装 | 数 GB | 数十 GB |
| 脚本语言 | GDScript（自研，类 Python） | C# | C++ / 蓝图 |
| 2D 能力 | 专门的 2D 渲染器（像素为单位） | 3D 模拟 2D（后来补 2D 包） | 较弱 |
| 学习曲线 | 平缓 | 中等 | 陡峭 |

Godot 的架构哲学是「**一切皆节点，场景即组件**」：任何复杂游戏都是一棵节点树的组合（第 2 章深入）。这一哲学加上轻量体积，使它成为独立开发者与学习者的优选。

#### 例子

用 Godot 开发的知名商业游戏（可在 Steam 查证）：

- **Brotato**（土豆兄弟）——俯视角射击 roguelike；
- **Dome Keeper**（穹顶守护者）——挖矿防御；
- **Cassette Beasts**（磁带怪兽）——像素 RPG；
- **Halls of Torment**——复古弹幕生存。

**版本选择**：本课程基于 **Godot 4.x**（当前主线）。3.x 已进入维护模式，API 与 4.x 差异很大，学习资料务必认准 4.x。

#### 总结

- 游戏引擎 = 通用轮子的集合，让你专注游戏本身的设计；
- Godot 核心卖点：开源免费、轻量免安装、2D 专项优化、GDScript 易学；
- 学习任何 Godot 教程前先确认版本是 4.x；
- 引擎只是工具，游戏好不好玩取决于设计——但好工具能让你更快验证想法。

---

### 第 2 讲　环境搭建与编辑器导览

#### 概念

- Godot 是**绿色软件**：官网下载一个压缩包，解压即用，无需安装；
- 编辑器界面分为五大区域：**场景面板**（左上）、**文件系统**（左下）、**视口**（中央）、**检查器**（右侧）、**底部面板**（输出/调试器/音频等）。

#### 原理

一个有趣的细节：Godot 编辑器本身就是用 Godot 引擎开发的（自举），所以你用编辑器的体验和你将来做游戏工具的体验完全一致。

- **项目（Project）** = 一个文件夹 + 一个 `project.godot` 文本配置文件。没有注册表、没有缓存目录绑定，整个项目拷贝到任何机器都能打开（这让团队协作和版本管理非常干净）；
- Godot 通过**虚拟文件系统**访问资源：
  - `res://` —— 项目根目录，运行时只读（打包进游戏）；
  - `user://` —— 系统为游戏分配的可写目录（存档、配置），第 34 讲会用到。

#### 例子

**安装步骤**：

1. 访问官网 `godotengine.org/download`；
2. 选择 **Godot Engine 4.x 标准版**（.NET 版仅在你要用 C# 时才需要）；
3. 下载 zip 解压到任意**纯英文路径**（避免中文/空格路径引发奇怪问题）；
4. 双击可执行文件启动，出现「项目管理器」。

**新建项目**：新建 → 项目名 `hello_godot` → 渲染器保持默认（Forward+，若目标平台是 Web/旧移动端可选 Compatibility）→ 创建并编辑。

**设置中文界面**（可选）：`Editor → Editor Settings → Interface → Editor → Language` 选择 `zh_CN`，重启编辑器生效。建议同时保留英文记忆，因为社区文档与报错信息多为英文。

**编辑器导览**（对照操作一遍）：

| 区域 | 作用 | 高频操作 |
|---|---|---|
| 场景面板 | 当前场景的节点树 | 「＋」新建节点、拖拽排序 |
| 文件系统 | 项目资源目录 | 右键新建脚本/场景/文件夹 |
| 视口 | 可视化编辑舞台 | 左上工具切换「选择/移动/旋转/缩放」 |
| 检查器 | 选中节点的属性 | 改数值、拖资源进属性槽 |
| 底部面板 | 输出、调试器、音频、动画 | `print()` 输出在「输出」页 |

快捷键三件套先记牢：`F5` 运行游戏、`F6` 运行当前场景、`Ctrl+S` 保存场景。

#### 总结

- 解压即用，项目即文件夹，这两点让 Godot 的环境管理几乎零负担；
- `res://`（项目只读）与 `user://`（可写存档）是贯穿全程的两个路径概念；
- 五大面板各司其职，现在混个脸熟即可，后面每讲都在用；
- 项目路径用纯英文是避免 90% 环境问题的第一守则。

---

### 第 3 讲　第一个项目：Hello Godot

#### 概念

- **主场景（Main Scene）**：游戏启动时加载的第一个场景，相当于程序的 `main()` 入口；
- **开发循环（Iteration Loop)**：加节点 → 挂脚本 → `F5` 运行 → `print()` 调试 → 修改。Godot 的设计目标就是把这一循环做到最快。

#### 原理

按下 `F5` 后发生的事：引擎启动 → 从 `project.godot` 读取主场景路径 → 加载该 `.tscn` → 逐个初始化节点（触发 `_ready` 回调）→ 进入主循环开始每帧更新。你写的大部分代码都是对这些「回调时机」的响应——这是游戏编程与普通程序最大的思维差异。

本讲还会用到**信号连接**：按钮被点击时，Button 节点会发出 `pressed` 信号，我们把它连接到自己的函数上，实现「用户操作 → 游戏响应」。这是 Godot 事件驱动的基石（第 10 讲深入）。

#### 例子

**目标：点击按钮，统计点击次数并更新文字。**

1. 新建场景：`其他节点 → Node2D` 作为根节点，命名 `Main`；
2. 场景面板「＋」添加 `Label` 子节点，检查器中把 `Text` 设为 `Hello Godot!`；
3. 再添加 `Button` 子节点，`Text` 设为 `点我`，拖动摆放到 Label 下方；
4. 选中 Button，右侧检查器切到 `节点 → 信号` 页，双击 `pressed` → 连接到 `Main` → 自动生成回调签名；
5. 给根节点挂脚本（右键 → 附加脚本），编写：

```gdscript
extends Node2D

var click_count := 0

func _on_button_pressed() -> void:
	click_count += 1
	$Label.text = "你点了 %d 次！" % click_count
```

6. `Ctrl+S` 保存为 `main.tscn`，弹出「设为主场景」时选 `是`；
7. 按 `F5` 运行，点击按钮观察文字变化。

**关键语法解读**：

- `$Label` 是 `get_node("Label")` 的语法糖，用于访问子节点；
- `%d` 是字符串格式化占位符，`% 变量` 完成插值；
- 运行快捷键：`F5` 运行主场景，`F6` 只运行当前场景，`Ctrl+Shift+F5` 停止。

**再加一个退出按钮**（练习）：

```gdscript
func _on_quit_pressed() -> void:
	get_tree().quit()
```

`get_tree()` 返回场景树对象，它是节点与引擎服务之间的桥梁，后面会反复出现。

#### 总结

- 主场景是游戏入口；`F5` 一键运行是 Godot 高速迭代的核心体验；
- 信号连接：节点的 `pressed` 信号 → 你的回调函数；
- `$节点名` 访问子节点；`%d`、`%s` 做字符串格式化；
- 调试第一步永远是 `print()`，输出显示在底部「输出」面板；
- 你已经完成了「节点 → 场景 → 脚本 → 信号」的最小闭环——接下来两章把这个闭环的理论补全。

---
## 第 2 章　核心基石：节点与场景

> 本章目标：吃透 Godot 最重要的两个抽象——节点与场景，理解场景树的组织方式和节点生命周期，这是后续一切知识的地基。

### 第 4 讲　节点（Node）：万物皆节点

#### 概念

- **节点（Node）**：Godot 中最小的功能单元，每个节点只做一件事：`Sprite2D` 显示一张图片、`AudioStreamPlayer` 播放一段声音、`CollisionShape2D` 描述一个碰撞范围；
- 一个节点 = **属性**（可调参数）+ **信号**（能发出的事件）+ **生命周期回调**（你挂脚本后可以重写的函数）。

#### 原理

Godot 的设计哲学是「**组合优于继承**」：不做万能的巨型类，而是提供上百种各司其职的小节点，让开发者像搭积木一样组合它们。

同时节点之间存在**继承链**（类的继承），例如：

```
Node → CanvasItem → Node2D → Sprite2D
```

`Sprite2D` 继承了 `Node2D` 的位置/旋转/缩放，继承了 `CanvasItem` 的绘制能力，又叠加了自己的「显示纹理」功能。理解这条链，你就能推断出「Node2D 有的属性 Sprite2D 都有」。

节点按树组织，父子关系带来两个重要性质：

1. **变换继承**：父节点移动/旋转/缩放，子节点跟随（2D/3D 通用）；
2. **树遍历**：引擎按深度优先遍历整棵树，依次调用回调（下一讲展开）。

#### 例子

**搭建一个典型的「玩家」节点树**（跟着做一遍）：

```
CharacterBody2D        ← 根：物理体，负责移动与碰撞
├── Sprite2D           ← 外观
├── CollisionShape2D   ← 碰撞范围（内含 CapsuleShape2D）
├── AnimatedSprite2D   ← 动画（如果用帧动画可替代 Sprite2D）
└── Camera2D           ← 跟随相机
```

同一个「玩家」，在 Unity 里可能是挂在 GameObject 上的一堆 Component，在 Godot 里是一棵节点树——效果等价，但组织方式是「父子结构」而非「平铺组件」。

**代码中访问节点**：

```gdscript
extends CharacterBody2D

func _ready() -> void:
	# 四种等价或常用的访问方式
	var sprite = $Sprite2D                  # 语法糖（最常用）
	var sprite2 = get_node("Sprite2D")      # 完整写法
	var cam = $Camera2D                     # 直接子节点
	var root = get_parent()                 # 父节点
	print(sprite, sprite2, cam, root)
```

**常用节点家族速查**（浏览一遍建立印象即可）：

| 家族 | 代表节点 | 用途 |
|---|---|---|
| Node2D 系 | Sprite2D、AnimatedSprite2D、Camera2D、TileMap | 2D 世界中的一切可见物 |
| Control 系 | Label、Button、VBoxContainer | UI 界面 |
| Node3D 系 | MeshInstance3D、DirectionalLight3D | 3D 世界 |
| 物理系 | CharacterBody2D、RigidBody2D、Area2D | 碰撞与运动 |
| 资源播放系 | AudioStreamPlayer、Timer | 播声音、计时 |
| 逻辑系 | Node、PathFollow2D、AnimationPlayer | 组织与驱动 |

#### 总结

- 节点 = 单一职责的积木；复杂对象 = 积木的组合树；
- 父节点变换会影响子节点——这是关卡组织、UI 布局的基础；
- `$` 语法糖访问子节点，是 GDScript 最高频的写法之一；
- 按 `F1` 打开类搜索，输入节点名可查完整属性/信号文档，这是自学的核心技能；
- 思维转变：从「一个脚本管一切」转向「小节点组合、各司其职」。

---

### 第 5 讲　场景（Scene）：组件化的积木

#### 概念

- **场景（Scene）**：以树状结构组织并保存（`.tscn` 文件）的节点集合，是 Godot 的「组件/预制体」方案；
- 场景既可以作为完整游戏运行，也可以作为「零件」被嵌入其他场景，后者称为**实例化（Instancing）**。

#### 原理

- `.tscn` 文件本质是**文本格式**，可以直接用文本编辑器打开、可以做 git diff——这让版本管理异常友好；
- 每个场景有一个**根节点**，它是场景对外的「接口」：外界实例化你时，只与根节点打交道；
- 实例化的复用模型：制作一个 `enemy.tscn`，可以在多个关卡里拖入 N 个实例；修改原始场景，所有实例同步更新（实例中单独覆盖的属性除外）；
- **场景继承（Inherit Scene）**：以某场景为父派生变体，如 `enemy.tscn` → 继承出 `fast_enemy.tscn`，只改速度属性。适合「一族同类敌人」。

Godot 官方把「场景」称为 Godot 最强大的概念——它同时承担了 Unity 中 Prefab、组件、GameObject 三种角色。

#### 例子

**编辑器中实例化**：把文件系统里的 `enemy.tscn` 直接拖进 `Main` 场景的节点树——出现一个带「场景图标」的节点，这就是实例。

**代码中实例化**（刷怪的标准姿势）：

```gdscript
extends Node2D

const EnemyScene := preload("res://enemies/enemy.tscn")

func spawn_enemy(pos: Vector2) -> void:
	var enemy := EnemyScene.instantiate()   # 创建实例（尚未进树）
	enemy.position = pos                    # 设置属性
	add_child(enemy)                        # 关键：必须加入场景树才生效
```

三个要点：

1. `preload` 在**编译期**加载（写死路径时用），`load` 在**运行时**加载（路径是变量时用）；
2. `instantiate()` 只是创建对象，**没有 `add_child` 它不会出现在游戏里**——新手最常见错误之一；
3. 实例化得到的是根节点的引用，可以直接读写它的属性、调用它的方法。

#### 总结

- 场景 = 可复用的节点树零件；`.tscn` 是纯文本，天然适合 git；
- 复用三件套：实例化（多份拷贝）、场景继承（同族变体）、代码 `instantiate()`（动态生成）；
- 拆分场景的原则：**会被复用的、功能自洽的，都值得独立成场景**（玩家、敌人、子弹、UI 面板）；
- 命名惯例：文件名用 snake_case（`fast_enemy.tscn`），节点/类名用 PascalCase（`FastEnemy`）。

---

### 第 6 讲　场景树与节点生命周期

#### 概念

- **场景树（SceneTree）**：运行时所有节点的总容器，根节点是 `root`（Window 类型）；
- **生命周期**：节点从创建到销毁会依次触发一组回调函数，你在正确的时机做正确的事。

#### 原理

核心回调的时间线：

| 回调 | 时机 | 典型用途 |
|---|---|---|
| `_init()` | 对象创建（可能还没进树） | 初始化纯数据成员 |
| `_enter_tree()` | 进入场景树 | 订阅早期事件 |
| `_ready()` | **本人及所有子节点就绪**（只调一次） | 获取子节点引用、连接信号、初始化 |
| `_process(delta)` | 每渲染帧 | 视觉更新、动画 |
| `_physics_process(delta)` | 每物理帧（默认 60Hz 固定） | 移动、物理查询 |
| `_exit_tree()` | 被移出场景树 | 清理、退订 |

两个容易混淆的顺序规则：

- `_enter_tree`：**父先子后**（父进树后子才能进）；
- `_ready`：**子先父后**（父要等所有子就绪才算就绪）——所以 `_ready` 里访问子节点永远安全。

**`_process` 与 `_physics_process` 的区别**：

- `_process` 跟随渲染帧率，可能 30~240Hz 波动；
- `_physics_process` 固定步长（默认 1/60 秒），保证物理模拟稳定；
- 两者都接收 `delta` 参数（本帧耗时秒数），**任何按时间的变化都要乘 delta**，才能在不同帧率下表现一致。

#### 例子

**观察生命周期的顺序**（把此脚本同时挂到父节点和一个子节点上）：

```gdscript
extends Node2D

func _init() -> void:
	print("1. _init：对象在内存中创建，还没进树")

func _enter_tree() -> void:
	print("2. _enter_tree：进入场景树（父先子后）")

func _ready() -> void:
	print("3. _ready：我和所有子节点都就绪（子先父后）")

func _process(delta: float) -> void:
	pass  # 每渲染帧调用

func _physics_process(delta: float) -> void:
	pass  # 每物理帧调用

func _exit_tree() -> void:
	print("4. _exit_tree：被移出场景树")
```

**delta 的作用——帧率无关移动**：

```gdscript
extends Sprite2D

func _process(delta: float) -> void:
	position.x += 100.0 * delta   # 无论 30 帧还是 240 帧，每秒恒定移动 100 像素
```

若写成 `position.x += 100.0`（不加 delta），帧率越高移动越快——在 144Hz 显示器上会快 2.4 倍。

#### 总结

- 初始化子节点引用放 `_ready`，惯用写法 `@onready var sprite := $Sprite2D`；
- 移动与物理写 `_physics_process`，纯视觉写 `_process`，**两者都乘 delta**；
- 混用两个回调操作同一物体是「抖动」的常见来源（第 15 讲相机时再遇到一次）；
- 删除节点用 `queue_free()`（本帧结束后安全销毁），不要用 `free()`；
- 你现在理解了引擎「何时调用你的代码」——下一章开始，专注于「你在这些回调里写什么」。

---
## 第 3 章　GDScript 编程基础

> 本章目标：掌握 GDScript 的变量系统、流程控制与函数、面向对象写法。GDScript 是为 Godot 深度定制的语言，语法接近 Python，但与引擎节点系统无缝集成。

### 第 7 讲　变量、数据类型与运算符

#### 概念

- **GDScript**：Godot 自研脚本语言，语法风格接近 Python（缩进块、无分号），但**类型可选静态标注**，且能直接访问节点与引擎 API；
- **类型系统**：动态类型为底、静态标注为用——变量可以不写类型（底层是 Variant），但推荐始终标注。

#### 原理

GDScript 的类型哲学是「渐进式类型」：

- 不标注类型 → 灵活但容易运行时才报错；
- 标注类型 → 编辑器实时补全、编译期检查、性能更好。

因此团队项目的黄金法则是：**能标就标**。标注用 `:` + 类型，或用 `:=` 让编译器自动推断。

常用类型速览：

| 类别 | 类型 | 示例 |
|---|---|---|
| 基础 | `int` `float` `bool` `String` | `var hp := 100` |
| 向量 | `Vector2` `Vector2i` | `var pos := Vector2(3, 5)` |
| 集合 | `Array` `Dictionary` | `[1, 2]`、`{"hp": 10}` |
| 类型化集合 | `Array[String]` | 只能放字符串的数组 |
| 引擎类型 | 节点、资源等 | `var sprite: Sprite2D` |

两个引擎特有语法：

- `@export`：把变量**暴露到检查器**，策划/美术可直接在编辑器里调，无需改代码；
- `@onready`：把赋值推迟到 `_ready` 时机（常用于获取子节点引用）。

#### 例子

```gdscript
extends Node2D

@export var speed: float = 300.0          # 检查器中可调
@export_range(0.0, 1.0) var volume := 0.8  # 带滑块的范围限制
@export var weapon_name := "木剑"          # 任意字符串

var hp := 100                      # 推断为 int
var player_name := "勇者"
var inventory: Array[String] = ["剑", "药水"]
var stats := {"atk": 10, "def": 5}  # Dictionary

func _ready() -> void:
        # 字符串格式化：%d 整数、%s 通用、%.1f 保留一位小数
        print("HP: %d / 速度: %.1f / 武器: %s" % [hp, speed, weapon_name])

        # 字典与数组的日常操作
        stats["atk"] += 5
        inventory.append("盾牌")
        print("攻击力：", stats["atk"], " 背包：", inventory)

        # 逻辑运算符：and or not（也可写成 && || !）
        if hp > 0 and stats["atk"] >= 10:
                print("状态良好")

        # 向量直接参与运算（游戏开发高频操作）
        var pos := Vector2(10, 20)
        pos += Vector2.RIGHT * speed   # 向右平移
        print(pos)
```

**整数除法陷阱**：

```gdscript
print(5 / 2)        # 2   —— int / int 结果截断为 int！
print(5.0 / 2)      # 2.5 —— 任一方为 float 则结果为 float
print(5 % 2)        # 1   —— 取余
```

#### 总结

- 始终写类型标注（`var x: Type = ...` 或 `var x := ...`），受益的是三个月后的自己；
- `@export` 是程序与策划/美术协作的桥梁，属性即界面；
- `int / int` 会截断小数，涉及除法时确保至少一方是 float；
- Vector2 支持 `+ - * /`、`normalized()`、`length()` 等运算，是 2D 游戏的「万能数」；
- `%` 格式化与 `str()` 拼接都行，团队内统一风格即可。

---

### 第 8 讲　流程控制与函数

#### 概念

- **分支**：`if / elif / else` 与 Godot 特色的 `match`（比传统 switch 强大，可匹配常量、类型、带守卫的模式）；
- **循环**：`for`（遍历区间/数组/字典）与 `while`；
- **函数**：`func` 定义，支持类型标注、默认参数、返回值。

#### 原理

- GDScript 用**缩进表达代码块**（官方约定为 Tab，一个层级一个 Tab），行尾的冒号 `:` 开启代码块；
- `match` 的本质是「拿一个值依次与各模式比较」，`_` 是兜底分支；Godot 4 还支持 `match true` + `_ when 条件` 的守卫写法，等价于更清晰的 if-else 链；
- `range(n)` 生成 `[0, n)` 的整数序列；`for x in dict` 遍历的是**键**；
- 函数返回类型用 `->` 标注，无返回值标 `-> void`；
- **提前返回（early return）**优于深嵌套：先排除异常情况，让主逻辑保持扁平。

#### 例子

```gdscript
extends Node

var state := "idle"

func _ready() -> void:
        # ---- for 循环 ----
        for i in range(3):                    # 0, 1, 2
                print("第 %d 次循环" % (i + 1))

        for item in ["剑", "盾", "药水"]:      # 直接遍历数组
                print("获得：", item)

        var stats := {"atk": 10, "def": 5}
        for key in stats:                     # 遍历字典的键
                print(key, " = ", stats[key])

        # ---- while 循环 ----
        var hp := 30
        while hp > 0:
                hp -= 12
                if hp == 6:
                        break                      # 提前跳出
        print("循环结束，hp =", hp)

        # ---- match：按状态分发 ----
        match state:
                "idle":
                        print("站着发呆")
                "run":
                        print("全速奔跑")
                _:
                        print("未知状态")

        # ---- match 守卫：比嵌套 if 清晰 ----
        match true:
                _ when hp <= 0:
                        print("倒下了")
                _ when hp < 20:
                        print("重伤，快喝药！")
                _:
                        print("还能战斗")

        # ---- 函数调用 ----
        print(sum([1, 2, 3, 4]))            # 10
        greet()                              # 你好，勇者（默认参数）
        greet("魔王")                         # 你好，魔王


# 带类型标注与返回类型的函数
func sum(numbers: Array) -> int:
        var total := 0
        for n in numbers:
                total += n
        return total

# 默认参数
func greet(who := "勇者") -> void:
        print("你好，", who)
```

#### 总结

- 缩进即语法：全项目统一用 Tab，混用空格会直接报错；
- `match` 适合「一个变量多种取值」的分发，`_ when` 守卫适合区间判断；
- `for x in dict` 拿到的是键，取值要 `dict[x]`；
- 写函数的三个习惯：标注返回类型、参数给默认值、能用提前返回就不嵌套；
- `break` 跳出循环、`continue` 跳过本轮——与主流语言一致。

---

### 第 9 讲　类、继承与节点脚本

#### 概念

- GDScript 中**每个脚本默认就是一个类**：`extends` 指定继承的父类（通常是某类节点），脚本附着到节点上时即为该类的一个实例；
- `class_name`：把脚本注册为**全局类名**，此后在类型标注、新建节点对话框、`preload` 中都能直接使用；
- `super`：在子类中调用父类的同名实现。

#### 原理

- **节点脚本模型**：`extends CharacterBody2D` 的脚本挂到 CharacterBody2D 节点上，脚本就「成为」这个节点的行为定义——脚本与节点类型必须匹配（挂到别的类型会报错）；
- **继承复用**：把公共逻辑放进基类，子类只写差异。这是敌人/道具成族管理的标准做法；
- **类型检查**：`is` 关键字判断对象是否为某类（含父类链），如 `body is CharacterBody2D`；
- 组合与继承的取舍：Godot 的节点体系天然鼓励「组合」（用节点树拼装），继承只用于「行为变体」的场景。

#### 例子

**基类：所有可受伤角色的公共逻辑**（`entity.gd`）：

```gdscript
class_name Entity
extends CharacterBody2D

@export var max_hp := 100

var hp: int

func _ready() -> void:
        hp = max_hp

func take_damage(amount: int) -> void:
        hp = max(hp - amount, 0)
        print("%s 受到 %d 点伤害，剩余 %d" % [name, amount, hp])
        if hp == 0:
                die()

func die() -> void:
        queue_free()
```

**子类：哥布林，覆盖伤害逻辑**（`goblin.gd`）：

```gdscript
class_name Goblin
extends Entity

@export var dodge_chance := 0.5

func take_damage(amount: int) -> void:
        # 哥布林有概率闪避
        if randf() < dodge_chance:
                print("哥布林闪避了！")
                return
        super(amount)   # 调用父类 Entity.take_damage
```

**静态函数与文档注释**：

```gdscript
class_name MathUtil

## 计算两点距离（悬停 IDE 时可见此文档）
static func distance_sq(a: Vector2, b: Vector2) -> float:
        return (a - b).length_squared()   # 免开方，性能更佳

# 使用：无需实例化
# var d = MathUtil.distance_sq(Vector2.ZERO, Vector2(3, 4))
```

**类型判断**：

```gdscript
func _on_body_entered(body: Node2D) -> void:
        if body is Goblin:
                print("是哥布林！")
        if body is Entity:              # 父类判断也为真
                body.take_damage(10)
```

#### 总结

- 一个脚本一个类：文件名 snake_case，`class_name` 用 PascalCase；
- `extends` 的类型必须与所挂节点类型匹配，否则运行时报错；
- 覆盖父类方法后想复用父逻辑，显式调用 `super(参数)`；
- `is` 做类型判断，配合基类设计能写出优雅的多态代码；
- 警惕过度继承：三层以上的继承链通常说明该改用组合（拆节点）；
- `static func` 写工具函数，`##` 写悬停可见的文档注释——团队协作好习惯。

---
## 第 4 章　信号与输入系统

> 本章目标：掌握 Godot 两大「交互机制」——信号（节点间解耦通信）与输入系统（玩家操作的抽象）。学完本章，你的游戏就能「听懂玩家的手」并让各模块「低声细语地协作」。

### 第 10 讲　信号（Signal）：节点间的对话

#### 概念

- **信号（Signal）**：节点发出的事件广播——「我这里发生了某事，谁关心谁监听」；
- 本质是**观察者模式**的引擎内置实现：发送方不需要知道接收方是谁。

#### 原理

为什么需要信号？看两种写法的对比：

- **坏味道**：HUD 脚本每帧去 `get_node("../Player").hp` 轮询——耦合、低效、脆弱（路径一变就崩）；
- **信号式**：Player 在血量变化时 `health_changed.emit(hp)`，HUD 提前 `connect` 监听——发布订阅，天然解耦。

Godot 的推荐方向是「**子节点向父节点发信号，父节点向下直接调用**」（好莱坞原则：别打电话给我们，我们会打给你）。这让场景成为自带接口的黑盒。

信号的四个动作：

1. 声明：`signal health_changed(new_hp: int)`；
2. 发射：`health_changed.emit(80)`；
3. 连接：`player.health_changed.connect(hud._on_health_changed)`；
4. （可选）断开：`disconnect`——节点销毁时引擎会自动清理其连接。

Godot 4 的连接参数是 **Callable**（可调用对象），写法就是把方法名当值传递。

#### 例子

**玩家发出信号**（`player.gd`）：

```gdscript
class_name Player
extends CharacterBody2D

signal health_changed(new_hp: int)
signal died

var hp := 100

func take_damage(amount: int) -> void:
	hp -= amount
	health_changed.emit(hp)      # 广播事件
	if hp <= 0:
		died.emit()          # 无参数信号
```

**HUD 监听信号**（`hud.gd`）：

```gdscript
extends CanvasLayer

func _ready() -> void:
	var player := get_tree().get_first_node_in_group("player")
	player.health_changed.connect(_on_health_changed)
	player.died.connect(_on_player_died)

func _on_health_changed(new_hp: int) -> void:
	%HpBar.value = new_hp        # % 访问场景内唯一名称节点

func _on_player_died() -> void:
	%GameOverLabel.show()
```

**await：把信号当「未来事件」等待**（Godot 4 特色）：

```gdscript
func respawn_after_delay() -> void:
	await get_tree().create_timer(2.0).timeout   # 等 2 秒
	print("重生！")

	# 也可以等待任意信号：
	# await player.died
	# await animation_player.animation_finished
```

**小知识 `%`**：在场景面板中右键节点 →「作为唯一名称访问」，之后 `%节点名` 可在场景任意脚本中直取该节点，不怕层级变动（前提是脚本挂在同一场景内）。

#### 总结

- 信号解决「谁需要知道谁」的问题，是 Godot 解耦的标准答案；
- 记住通信礼仪：**子→父用信号，父→子用直调，跨场景用 Autoload（第 25 讲）**；
- 四步口诀：声明 signal → 发射 emit → 连接 connect → 回调处理；
- 信号参数可带类型标注，编译器会帮你检查回调签名；
- `await` 让异步流程（等待计时器/动画/信号）写得像同步代码一样直白。

---

### 第 11 讲　输入系统与动作映射

#### 概念

- **动作（Action）**：`InputMap` 中定义的逻辑输入名（如 `jump`），可绑定任意多个物理输入（空格、手柄 A 键、鼠标左键……）；
- 输入三层模型：**InputEvent（原始事件）→ Action（抽象动作）→ 查询 API（代码里问）**。

#### 原理

动作映射的核心价值是**解耦**：代码只认 `jump`，不关心它绑在空格还是 A 键。改键、支持手柄、做键位自定义，全部不用改代码。

代码侧的查询 API 家族：

| API | 语义 | 典型场景 |
|---|---|---|
| `Input.is_action_pressed(a)` | 按住中 | 持续移动 |
| `Input.is_action_just_pressed(a)` | 恰在本帧按下 | 跳跃、开火 |
| `Input.is_action_just_released(a)` | 恰在本帧松开 | 蓄力释放 |
| `Input.get_axis(neg, pos)` | -1~1 的轴向值 | 左右移动 |
| `Input.get_vector(l, r, u, d)` | 归一化 2D 向量 | 八方向移动 |
| `_unhandled_input(event)` | 原始事件回调 | 鼠标点击位置、滚轮 |

事件传播顺序（谁先抢到谁处理）：`_input()` → GUI（按钮等 Control）→ `_shortcut_input()` → `_unhandled_input()`。游戏逻辑放 `_unhandled_input`，可以避免「点 UI 按钮时角色也开火」的尴尬。

#### 例子

**第一步：在 `项目设置 → 输入映射` 中添加动作**（跟着配置）：

| 动作名 | 建议绑定 |
|---|---|
| `move_left` | A、← |
| `move_right` | D、→ |
| `jump` | Space、手柄 A |
| `attack` | 鼠标左键、手柄 X |

**第二步：代码中使用**：

```gdscript
extends CharacterBody2D

@export var speed := 300.0
@export var jump_force := -420.0

func _physics_process(delta: float) -> void:
	# 轴向移动：-1（左）~ 1（右），自动支持两个按键
	var dir := Input.get_axis("move_left", "move_right")
	velocity.x = dir * speed

	# 跳跃：just_pressed 只在按下的那一帧为真
	if Input.is_action_just_pressed("jump") and is_on_floor():
		velocity.y = jump_force

	move_and_slide()
```

**原始事件处理**（需要事件细节时）：

```gdscript
func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseButton and event.pressed:
		print("点击的世界坐标：", get_global_mouse_position())
	if event is InputEventMouseMotion:
		# 例如：拖拽旋转
		pass
```

**默认动作**：Godot 自带 `ui_left/ui_right/ui_accept/ui_cancel` 等 UI 导航动作，自己游戏玩法请自定义，不要挪用 `ui_*`。

#### 总结

- 永远不要硬编码 `KEY_SPACE`——所有玩法输入走自定义 Action；
- `just_pressed` 只在按下瞬间那一帧为真，适合离散动作；持续状态用 `pressed`；
- `get_axis/get_vector` 一次拿到方向，还能自动归一化斜向；
- 游戏玩法的事件回调放 `_unhandled_input`，与 UI 事件天然隔离；
- 手柄支持几乎是免费的：在 InputMap 里给动作多绑一个手柄按钮即可。

---

### 第 12 讲　组、实例化与节点通信全景

#### 概念

- **组（Group）**：给节点打的「标签」，一个节点可属于多个组；可按组批量查找与调用；
- 至此我们掌握了三种节点通信方式：**直接引用、信号、组**——本讲给出选型全表。

#### 原理

组的实现是一个全局字符串 → 节点列表的映射，代价极低，常见用途：

- 标记类别：`player`、`enemies`、`coins`、`destructible`；
- 批量操作：给所有敌人下暂停指令；
- 替代全局查找：`get_first_node_in_group("player")`。

**三种通信方式选型表**（重要，值得反复回看）：

| 场景 | 推荐方式 | 示例 |
|---|---|---|
| 父节点管理直接子节点 | `$` 直接调用 | `player.take_damage(10)` |
| 子节点通知父/外部 | 信号 | `coin.picked_up.emit()` |
| 一对多广播 | 组 / 信号 | `call_group("enemies", "alert")` |
| 跨场景全局状态 | Autoload 单例 | `GameState.score += 1`（第 25 讲） |
| 场景树全局查询 | `get_tree()` | `get_tree().paused = true` |

#### 例子

**加入组的三种途径**：

```gdscript
# 1. 编辑器：节点面板 → 组 → 添加 "enemies"
# 2. 代码（常在 _ready 中）：
func _ready() -> void:
	add_to_group("enemies")

# 3. 条件查询
if body.is_in_group("player"):
	print("撞到玩家了")
```

**批量操作**：

```gdscript
# 游戏开始：唤醒所有敌人
get_tree().call_group("enemies", "set_active", true)

# 关卡通关：清空所有金币
for coin in get_tree().get_nodes_in_group("coins"):
	coin.queue_free()

# 查找唯一对象（比 get_nodes_in_group(...)[0] 更快更清晰）
var player := get_tree().get_first_node_in_group("player")
```

**组名用常量管理**（防止拼写错误）：

```gdscript
# group_names.gd —— 常量集中管理
class_name Groups

const PLAYER := "player"
const ENEMY := "enemies"
const COIN := "coins"

# 使用：
if body.is_in_group(Groups.PLAYER): ...
```

#### 总结

- 组 = 轻量标签，适合「类别标记」与「一对多广播」；
- 通信选型口诀：**父子直调、对外发信号、广播用组、全局用单例**；
- 组名集中定义成常量，是中大型项目防低级错误的有效手段；
- `get_tree()` 是通往引擎服务的门：场景切换、暂停、计时器、组操作都从它出发；
- 通信的终极目标是低耦合：任何两个模块之间的依赖越少，后期改动越轻松。

---
## 第 5 章　2D 渲染基础

> 本章目标：让画面上「有东西」并且「看起来对」——纹理显示、坐标变换、摄像机跟随。这三讲完成 2D 游戏的视觉骨架。

### 第 13 讲　Sprite2D 与纹理资源

#### 概念

- **Sprite2D**：显示一张纹理（图片）的 2D 节点，是 2D 游戏最常见的可见物；
- **导入（Import）**：图片拖进文件系统面板后，Godot 自动生成导入配置（过滤方式、压缩等），可按图片单独调整。

#### 原理

**纹理过滤（Filter）**决定像素图形放大时的观感：

- `Linear`（默认）：像素之间平滑插值——照片、矢量感画风适用；
- `Nearest`：硬边像素——像素风（Pixel Art）必须选这个，否则画面「糊」。

**像素风项目的三件套设置**（缺一不可）：

1. 项目设置 → `rendering/textures/canvas_textures/default_texture_filter` = `Nearest`；
2. 项目设置 → 显示 → 窗口 → 拉伸：`模式 = canvas_items`、`纵横比 = keep`；
3. 美术基准分辨率低（如 640×360），靠整数倍放大显示。

**精灵图集（Sprite Sheet）**：把多帧/多个部件画在一张大图上，运行时只显示其中一格。好处：文件少、合批渲染快（第 35 讲性能篇再呼应）。Sprite2D 提供两种切法：

- `region_enabled + region_rect`：显示矩形子区域；
- `hframes / vframes + frame`：横向纵向等分取格。

#### 例子

**基础显示**：场景中添加 `Sprite2D`，把图片从文件系统拖到检查器的 `Texture` 属性——完成。

**代码切割精灵表**（一张 4×2 的行走图集）：

```gdscript
extends Sprite2D

func _ready() -> void:
	hframes = 4      # 横向切成 4 格
	vframes = 2      # 纵向切成 2 格
	frame = 1        # 显示第 2 格（从 0 开始计数）

func _process(delta: float) -> void:
	# 手动播放一个小动画（了解原理用，实战用第 16 讲的 AnimatedSprite2D）
	frame = (frame + 1) % 4 if Engine.get_frames_drawn() % 12 == 0 else frame
```

**编辑器中切图**：选中纹理 → 检查器底部「导入」页 → 若用图集可直接拖入 `AnimatedSprite2D` 的 SpriteFrames 让 Godot 自动切片（第 16 讲）。

**免费素材站**（练习必备）：Kenney.nl（CC0）、itch.io 免费资源区、OpenGameArt。

#### 总结

- Sprite2D = 一节点一纹理；`flip_h` 一键水平翻转；
- 像素风三件套：Nearest 过滤 + canvas_items 拉伸 + 低基准分辨率；
- 图集切格口诀：`hframes/vframes` 等分网格，`region` 任意矩形；
- 修改导入参数后记得点「重新导入（Reimport）」才生效；
- 素材先用免费资源练手，把时间花在学引擎而不是画图上。

---

### 第 14 讲　坐标系、变换与 Node2D

#### 概念

- **Node2D**：所有 2D 节点的「定位基类」，提供三大变换属性：`position`（位置）、`rotation`（旋转）、`scale`（缩放）；
- **局部坐标**（相对父节点）vs **全局坐标**（世界绝对位置）。

#### 原理

**Godot 2D 的坐标约定**（必须刻进肌肉记忆）：

- 原点在**左上角**；
- **X 向右为正**；
- **Y 向下为正**——这是屏幕坐标系传统，意味着「重力是正值」（+Y 落向地面）；
- `rotation` 单位是**弧度**，`rotation_degrees` 是角度版本；`deg_to_rad()` / `rad_to_deg()` 互转。

**变换的复合**：子节点的世界变换 = 父变换 × 子变换。直观结论：

- 父节点移动，子节点跟着走；
- 父节点旋转，子节点绕父节点公转；
- 子节点 `position` 永远是「在父节点坐标系里」的位置，跨层级定位请用 `global_position`。

#### 例子

**行星轨道**（变换继承的直观演示）：

```
SolarSystem (Node2D)          ← 每帧自转
└── Planet (Sprite2D)         ← position = (200, 0)，跟着公转
    └── Moon (Sprite2D)       ← position = (60, 0)，跟着行星转
```

```gdscript
# solar_system.gd
extends Node2D

func _process(delta: float) -> void:
	rotation += 0.5 * delta     # 父转，孩子全部公转
```

**朝向鼠标并前进**：

```gdscript
extends Sprite2D

@export var speed := 200.0

func _process(delta: float) -> void:
	look_at(get_global_mouse_position())          # 旋转朝向某点
	var direction := Vector2.RIGHT.rotated(rotation)  # 本地"前方"转向世界方向
	position += direction * speed * delta
```

**朝目标点匀速移动**：

```gdscript
var target := Vector2(500, 300)
var to_target := target - global_position       # 指向目标的向量
if to_target.length() > 5.0:                    # 未到达
	global_position += to_target.normalized() * speed * delta
```

#### 总结

- Y 轴向下：重力/下落速度用正数，新手最常在这里犯迷糊；
- 子随父动：关卡根 Node2D 移动 = 整个关卡移动；想要「不跟随」就别做子节点；
- `position` 相对父、`global_position` 绝对世界，跨层级交互一律用全局；
- 常用向量工具：`normalized()`（方向）、`length()`（长度）、`distance_to()`（距离）、`lerp()`（线性插值）；
- `z_index` 属性控制同层绘制顺序：背景 -10、默认 0、前景 +10。

---

### 第 15 讲　Camera2D 摄像机与视口

#### 概念

- **Camera2D**：定义 2D 世界「当前看到哪一块矩形区域」的节点；
- **Viewport（视口）**：渲染输出的目标，游戏窗口本身就是根视口；相机的作用是决定视口采样世界的哪个区域。

#### 原理

相机的两种经典跟随策略：

1. **硬跟随**：把 Camera2D 挂为玩家的子节点——完全同步，零代码，但生硬；
2. **平滑跟随**：独立相机 + `lerp` 插值（或勾选内置 `position_smoothing_enabled`）——有「跟手感」。

其他关键能力：

- **limit（边界）**：`limit_left/top/right/bottom` 把相机锁在关卡范围内，防止看到关卡外的空区；
- **zoom（缩放）**：`zoom = Vector2(2, 2)` 表示**放大** 2 倍（值越大看得越少）；
- **多相机**：后进入场景/启用的相机自动成为当前相机；`make_current()` 手动切换。

**抖动问题的根源**：相机跟随写在 `_process`（渲染帧）而角色移动写在 `_physics_process`（物理帧），两者频率不一致导致细微错位。解决方案：相机跟随也放 `_physics_process`，或使用 Godot 4.3+ 的物理插值。

#### 例子

**平滑跟随相机**（挂在与玩家同层的场景中）：

```gdscript
extends Camera2D

@export var target: Node2D
@export var smoothing := 5.0    # 越大跟得越紧

func _ready() -> void:
	make_current()

func _physics_process(delta: float) -> void:
	if target == null:
		return
	# 帧率无关的指数平滑（比单纯 lerp(a,b,0.1) 更稳）
	global_position = global_position.lerp(
		target.global_position,
		1.0 - exp(-smoothing * delta)
	)
```

**关卡边界限制**（初始化时设置一次）：

```gdscript
func _ready() -> void:
	limit_left = 0
	limit_top = 0
	limit_right = 3200     # 例如 20 屏宽的关卡
	limit_bottom = 720
```

**受击屏幕震动**（简单版）：

```gdscript
var shake_strength := 0.0

func _process(delta: float) -> void:
	shake_strength = maxf(shake_strength - 8.0 * delta, 0.0)
	offset = Vector2(
		randf_range(-shake_strength, shake_strength),
		randf_range(-shake_strength, shake_strength)
	)

func shake(power: float) -> void:
	shake_strength = power    # 受击时调用 shake(6.0)
```

**零代码方案**：检查器勾选 `Position Smoothing → Enabled` 并设置 `Speed`，适合大多数轻度需求。

#### 总结

- 相机子节点 = 硬跟随；独立相机 + lerp = 柔和跟手；
- 像素游戏记得开启项目的像素对齐（`snap_2d_transforms_to_pixel`），配合平滑移动防抖动；
- 抖动排查清单：相机与角色是否同一回调？是否用了 global_position？是否开了平滑却没限制边界？
- zoom 变大 = 放大画面；受击缩放震动（zoom 微调 + Tween）是廉价的高级感；
- 下一章开始让画面「动起来」——动画三件套登场。

---
## 第 6 章　2D 动画系统

> 本章目标：掌握 Godot 动画三件套——AnimatedSprite2D（帧动画）、AnimationPlayer（关键帧）、Tween（代码补间），并知道什么时候用哪一个。

### 第 16 讲　帧动画：AnimatedSprite2D

#### 概念

- **AnimatedSprite2D**：按顺序快速切换帧图片的节点，专精「精灵帧动画」（角色的走、跑、跳）；
- **SpriteFrames**：它使用的资源类型——一个可以容纳**多个命名动画**的帧集合。

#### 原理

动画的朴素原理：每秒换 N 张图（FPS），人眼便认为是连续动作。AnimatedSprite2D 把这件事标准化：

- 每个「动画」= 帧序列 + 播放速度（FPS）+ 是否循环；
- `play("名字")` 播放；正在播放同名动画时调用 `play` **不会**从头重播（天然幂等，很适合状态驱动）；
- 非循环动画播完会发出 `animation_finished` 信号。

**制作流程**（编辑器操作）：

1. 添加 AnimatedSprite2D 节点；
2. 检查器 `Sprite Frames` → 新建 SpriteFrames，底部出现动画面板；
3. 把整张精灵表拖入动画帧区——Godot 自动按网格切片成帧；
4. 默认动画名为 `default`，可重命名/复制出 `idle`、`run`、`jump` 等，分别拖入对应帧。

#### 例子

**与角色控制器联动的标准写法**：

```gdscript
extends CharacterBody2D

@onready var sprite: AnimatedSprite2D = $AnimatedSprite2D

func _physics_process(delta: float) -> void:
	# ...（第 20 讲的移动逻辑）...
	_update_animation()

func _update_animation() -> void:
	if not is_on_floor():
		sprite.play("jump")
	elif absf(velocity.x) > 10.0:
		sprite.play("run")
		sprite.flip_h = velocity.x < 0   # 面向左时水平翻转
	else:
		sprite.play("idle")
```

**播放一次性动画后接后续逻辑**（如攻击）：

```gdscript
func attack() -> void:
	sprite.play("attack")
	# 等动画播完再恢复
	await sprite.animation_finished
	sprite.play("idle")
```

**动态调整动画速度**（跑步加速时步频加快）：

```gdscript
sprite.speed_scale = clampf(absf(velocity.x) / 300.0, 0.6, 1.8)
```

#### 总结

- `play()` 幂等特性让「状态→动画」的映射代码非常干净，无需先 `stop()`；
- `flip_h` 翻转朝向比改 scale.x 更安全（scale 为负会破坏碰撞与子节点）；
- `await animation_finished` 是 Godot 4 处理「播完再继续」的惯用法；
- 帧动画只是「换图片」，移动/缩放/颜色等连续变化交给接下来两讲；
- 素材规范建议：所有动画放在同一张精灵表、同一行一个动画，切片与命名会轻松很多。

### 第 17 讲　关键帧动画：AnimationPlayer

#### 概念

- **AnimationPlayer**：通用的关键帧动画播放器，能对**任意节点的任意属性**（位置、缩放、颜色、音量……）做插值动画，还支持在时间轴上调用方法、播放音频、切换 Sprite 动画；
- **Animation**：一段动画的资源，内部由多条**轨道（Track）**组成。

#### 原理

你在时间轴上为某属性记录若干**关键帧**，引擎自动在相邻关键帧之间做**插值**补全过程。常用轨道类型：

| 轨道类型 | 作用 |
|---|---|
| 属性轨道 | 对属性插值（最常用） |
| 方法轨道 | 到达某时刻调用指定函数 |
| 音频轨道 | 时刻到了播放音效 |
| 动画轨道 | 切换 AnimatedSprite2D 的动画 |

每帧动画之间可单独设置缓动（右键关键帧 → 缓动），Tween 里的缓动概念在这里同样适用。

**播放控制**：`play("名字")`、`stop()`、`pause()`；`queue("下一段")` 排队连播；`speed_scale` 变速；`animation_finished` 信号收尾。

#### 例子

**编辑器制作「门打开」动画**（体会一次就懂）：

1. 场景：`Node2D` 根下放一扇 `Sprite2D`（门）和一个 `AnimationPlayer`；
2. 选中 AnimationPlayer，底部出现动画面板 → 「动画」按钮 → 新建，命名 `open`，时长设 0.5；
3. 时间指针拖到 0:00，选中门节点，把 `position` 设为初始值，点击钥匙图标「为所选属性插入关键帧」；
4. 时间指针拖到 0:50，把 `position` 上移 96，再次点钥匙；
5. 点击面板播放按钮预览——门平滑上移。

**代码播放并等待完成**：

```gdscript
extends Node2D

@onready var anim: AnimationPlayer = $AnimationPlayer

func open_door() -> void:
	anim.play("open")
	await anim.animation_finished
	print("门开完了，放行")
```

**连播 + 变速**：

```gdscript
anim.play("open")
anim.queue("close")     # open 播完自动接 close
anim.speed_scale = 2.0  # 两倍速
```

**方法轨道实战**：在 `open` 动画 0.3 秒处插入方法关键帧，调用本脚本的 `play_creak_sound()`——开门吱呀声与画面精准同步，无需计算时间。

#### 总结

- AnimationPlayer 是「编辑器侧」的动画中枢，凡是一次性编排好的演出（开场、转场、BOSS 技能）都归它；
- 属性轨道 + 关键帧缓动 = 90% 的需求；方法轨道负责精准的事件同步；
- `await animation_finished` + `queue()` 能编排连锁演出；
- 动画默认不循环，循环开关在动画资源面板；
- 它还能给 UI 做转场（透明度/位移轨道）——第 23 讲会用到。

### 第 18 讲　补间动画：Tween

#### 概念

- **Tween（补间）**：用**代码**在一段时间内把属性从 A 值平滑变到 B 值的工具；
- Godot 4 中通过 `create_tween()` 创建，返回一个轻量对象，用完即弃，无需挂节点。

#### 原理

Tween 的工作单位是 **Tweener**（一步动画）：

- `tween_property(对象, "属性名", 目标值, 时长)`——属性补间；
- `tween_interval(秒)`——纯等待；
- `tween_callback(函数)`——到点执行回调。

默认情况下多个 Tweener **依次执行**（链式）；调用 `parallel()` 则与上一步**同时**进行。

缓动由两个维度组成：`set_trans()`（过渡曲线：线性/正弦/弹性/回弹…）+ `set_ease()`（缓入/缓出/both）。同一曲线配上不同 ease，观感差异巨大——**弹出感常用 TRANS_BACK + EASE_OUT，呼吸感常用 TRANS_SINE + EASE_IN_OUT**。

#### 例子

**受击闪白**（几乎每个游戏都用）：

```gdscript
func flash() -> void:
	var tween := create_tween()
	tween.tween_property(self, "modulate", Color.RED, 0.05)
	tween.tween_property(self, "modulate", Color.WHITE, 0.15)
```

**金币上下漂浮（无限循环）**：

```gdscript
func _ready() -> void:
	var tween := create_tween().set_loops()
	tween.tween_property(self, "position:y", position.y - 8.0, 0.8)\
		.set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_IN_OUT)
	tween.tween_property(self, "position:y", position.y, 0.8)\
		.set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_IN_OUT)
```

**并行动画 + 回调销毁**（敌人死亡：变红、弹起、淡出、删除）：

```gdscript
func die() -> void:
	var tween := create_tween()
	tween.set_parallel(true)
	tween.tween_property(self, "modulate:a", 0.0, 0.4)
	tween.chain().tween_callback(queue_free)
```

**按钮弹出（UI 反馈）**：

```gdscript
func pop_in() -> void:
	scale = Vector2.ZERO
	var tween := create_tween()
	tween.tween_property(self, "scale", Vector2.ONE, 0.25)\
		.set_trans(Tween.TRANS_BACK).set_ease(Tween.EASE_OUT)
```

#### 总结

- 记忆口诀：**编辑器做演出用 AnimationPlayer，代码做反应用 Tween**；
- 弹出公式：`TRANS_BACK + EASE_OUT`；漂浮公式：`TRANS_SINE + IN_OUT + set_loops()`；
- Tween 依附于创建它的节点：节点被 `queue_free()` 后补间随之失效（通常正合心意）；
- 重复触发动画前先 `tween.kill()` 旧的，防止叠加打架；
- Godot 4 的 Tween 与 Godot 3 的节点式 Tween 完全不同，查资料时注意版本。

---
## 第 7 章　2D 物理系统

> 本章目标：理解 Godot 物理引擎的工作模型，学会用四种物理体搭建世界，并写出手感合格的平台跳跃角色控制器。

### 第 19 讲　物理基础：碰撞形状与物理体

#### 概念

- **物理引擎**：在固定节奏（默认每秒 60 步）中模拟移动、碰撞与力学响应的系统；
- **物理体**：参与物理模拟的节点家族，2D 共四种：

| 节点 | 受力方式 | 典型用途 |
|---|---|---|
| `StaticBody2D` | 完全不动 | 地面、墙壁、平台 |
| `CharacterBody2D` | 代码直接设速度 | 玩家、可控敌人 |
| `RigidBody2D` | 受力/冲量驱动 | 箱子、掉落物、弹球 |
| `Area2D` | 不实体碰撞，只检测 | 触发器、拾取、伤害范围 |

- **CollisionShape2D**：给物理体提供几何外形的**必配子节点**。

#### 原理

**视觉与碰撞分离**：Sprite 负责好看，Shape 负责好算。物理引擎从不关心图片，只对几何形状做相交运算，因此形状越简单越快：

`圆形 > 矩形 > 胶囊 > 多边形`（性能从优到劣）

角色常用胶囊（底部圆润不会卡台阶边缘），地面用矩形，弹丸用圆。

**物理层（collision_layer）与掩码（collision_mask）**——新手最容易懵的机制，用一句话记住：

- **layer 回答「我是什么」**（我在哪些层上）；
- **mask 回答「我关心谁」**（我要和哪些层发生碰撞/检测）。

两个物体是否相互作用，由**双方的 layer/mask 共同决定**：A 的 mask 包含 B 的 layer，且 B 的 mask 包含 A 的 layer（对实体碰撞而言；Area 检测只看 Area 的 mask）。

物理步进发生在 `_physics_process` 中，引擎每秒固定调用 60 次（可在项目设置调整），这与渲染帧率无关——**移动逻辑必须写在物理回调里**才能获得稳定的碰撞结果。

#### 例子

**搭建基础地形**：

```
StaticBody2D（命名 Ground）
├── CollisionShape2D   ← 新建 RectangleShape2D，拖大尺寸
└── Sprite2D           ← 也可以不要，纯色矩形也行
```

> 警告：若忘记添加 CollisionShape2D 或形状资源为空，编辑器会报「Shape 为空」警告，且该物体完全不参与碰撞——这是新手第一大坑。

**一套实用的分层方案**（项目设置 → 2D 物理）：

| 层号 | 名称 | 用途 |
|---|---|---|
| 1 | world | 地形 |
| 2 | player | 玩家 |
| 3 | enemy | 敌人 |
| 4 | pickup | 金币等拾取物 |
| 5 | hazard | 尖刺、伤害区 |

- 地形：layer = world，mask 留空（谁都不关心）；
- 玩家：layer = player，mask = world；
- 敌人：layer = enemy，mask = world + player；
- 金币 Area2D：layer 留空，mask = player（Area 只需关心玩家在哪层）。

#### 总结

- 四种物理体各司其职：**地墙 Static、主角 Character、道具 Rigid、触发 Area**；
- 视觉形状 ≠ 碰撞形状，碰撞形状永远选最简单的够用形状；
- layer = 我是什么，mask = 我关心谁——两个问题分开想就不再混乱；
- 物理体没有 CollisionShape2D 等于不存在，运行前留意编辑器警告；
- 下一讲把 CharacterBody2D 用起来，做出能跑能跳的角色。

### 第 20 讲　CharacterBody2D：平台角色控制

#### 概念

- **CharacterBody2D**：为「可控角色」定制的物理体——不受重力引擎摆布，由**你直接设置 `velocity`**，再调用 `move_and_slide()` 完成带碰撞的移动；
- `is_on_floor()` / `is_on_wall()` / `is_on_ceiling()`：移动后可查询的接地状态。

#### 原理

CharacterBody2D 的设计哲学：**帧率无关 + 完全可控**。

每一物理帧的流程：

```
读取输入 → 组合出目标速度（含重力累积）→ move_and_slide() → 查询接地状态
```

`move_and_slide()` 做了三件事：按 `velocity × delta` 位移、碰撞检测、以及自动沿斜坡/台阶滑动调整（所以名字里有 slide）。它**不会**让你弹开或受力——一切响应都由你的代码决定。

**手感三件套**（平台游戏设计师的常识）：

1. **土狼时间（Coyote Time）**：离开平台后约 0.1 秒内仍可跳跃，宽容玩家；
2. **跳跃缓冲（Jump Buffer）**：落地前 0.1 秒按跳，落地瞬间自动起跳；
3. **可变跳跃高度**：松开跳跃键提前截断上升速度——轻点小跳、长按大跳。

#### 例子

**完整的平台角色控制器**（建议逐行吃透）：

```gdscript
extends CharacterBody2D

const SPEED := 300.0
const JUMP_VELOCITY := -420.0
const COYOTE_TIME := 0.1
const JUMP_BUFFER := 0.1

var gravity := ProjectSettings.get_setting("physics/2d/default_gravity")
var coyote_timer := 0.0
var jump_buffer_timer := 0.0

func _physics_process(delta: float) -> void:
	# 1. 重力
	if not is_on_floor():
		velocity.y += gravity * delta
		coyote_timer = maxf(coyote_timer - delta, 0.0)
	else:
		coyote_timer = COYOTE_TIME

	# 2. 跳跃（含缓冲与土狼时间）
	if Input.is_action_just_pressed("jump"):
		jump_buffer_timer = JUMP_BUFFER
	jump_buffer_timer = maxf(jump_buffer_timer - delta, 0.0)

	if jump_buffer_timer > 0.0 and coyote_timer > 0.0:
		velocity.y = JUMP_VELOCITY
		jump_buffer_timer = 0.0
		coyote_timer = 0.0

	# 3. 可变跳跃高度：松键截断上升
	if Input.is_action_just_released("jump") and velocity.y < 0.0:
		velocity.y *= 0.5

	# 4. 水平移动（get_axis 返回 -1/0/1）
	var dir := Input.get_axis("move_left", "move_right")
	if dir != 0.0:
		velocity.x = dir * SPEED
	else:
		velocity.x = move_toward(velocity.x, 0.0, SPEED)

	move_and_slide()
```

**为什么 `JUMP_VELOCITY` 是负数**：2D 坐标系 Y 轴向下（第 14 讲），向上跳 = 负方向。

**手感调参建议**：起跳速度与重力配合决定跳跃弧线；「大重力 + 快起跳」比「小重力 + 慢起跳」手感更利落。可再引入加速度项（`move_toward` 过渡水平速度）让起步带点惯性。

#### 总结

- 记住流程：输入 → 算速度 → `move_and_slide()` → 查状态；
- 所有重力/位移都要乘 `delta`；`velocity` 的单位是「像素/秒」；
- 土狼时间、跳跃缓冲、可变跳跃高度——三行逻辑换「手感上一个档次」；
- `Input.get_axis` 是左右移动的规范写法，别手写两个 if 相加；
- Godot 4 的 `move_and_slide()` **不传参数**（Godot 3 传速度），旧教程直接照抄会报错。

### 第 21 讲　RigidBody2D、Area2D 与射线检测

#### 概念

- **RigidBody2D**：模拟真实力学的物体——受重力、被推动、会旋转翻滚，你不能（也不该）直接控制它的位置；
- **Area2D**：无实体的「感应区」，物体进出时发出信号，是拾取、触发、伤害判定的首选；
- **RayCast2D**：沿一条射线探测第一个命中物的节点，回答「这个方向上有东西吗、有多远」。

#### 原理

**RigidBody2D 的铁律**：它由物理引擎全权接管，直接改 `position` 会与模拟打架（穿墙、抽搐）。想影响它只有两种正规手段：

- `apply_impulse(冲量)`：瞬间的力（踢一脚、爆炸冲击）；
- `apply_force(力)`：持续的力（火箭推进）。

若必须「摆放」它（如重置位置），先设 `freeze = true`，摆完再解冻。

**Area2D 的信号对**：`body_entered / body_exited`（物理体进出）、`area_entered / area_exited`（其他 Area 重叠）。配合 mask 过滤，只响应关心的层。

**RayCast2D 的两要素**：`target_position`（射线终点，局部坐标）与 `get_collider()`（命中者，未命中为 null）。默认每物理帧自动更新，也可 `force_raycast_update()` 立即刷新。

#### 例子

**金币拾取（Area2D 标准用法）**：

```gdscript
extends Area2D

signal collected

func _ready() -> void:
	body_entered.connect(_on_body_entered)

func _on_body_entered(body: Node2D) -> void:
	if body.is_in_group("player"):
		collected.emit()
		queue_free()   # 金币消失
```

**视线检测（敌人 AI）**：

```gdscript
@onready var ray: RayCast2D = $RayCast2D

func can_see(target: Node2D) -> bool:
	# 把射线指向目标（to_local：世界坐标转局部）
	ray.target_position = to_local(target.global_position)
	ray.force_raycast_update()
	return ray.get_collider() == target   # 中途有墙则命中物不是目标
```

**踢箱子（冲量）**：

```gdscript
func _on_kick_pressed() -> void:
	var box: RigidBody2D = get_node("../Box")
	box.apply_impulse(Vector2(300, -150))   # 向右上踢飞
```

**即时射线（不建节点，物理查询）**：

```gdscript
func line_of_sight(from: Vector2, to: Vector2) -> bool:
	var query := PhysicsRayQueryParameters2D.create(from, to)
	query.exclude = [self.get_rid()]          # 排除自己
	var hit := get_world_2d().direct_space_state.intersect_ray(query)
	return hit.is_empty()                     # 没被挡住 = 看得到
```

> 注意：即时射线只能在 `_physics_process`（或 physics 回调）中调用。

#### 总结

- 选体口诀：**地墙 Static、主角 Character、道具 Rigid、触发 Area、探测 Ray**；
- RigidBody 别直接挪位置，用冲量/力说话；必须摆放时先 `freeze`；
- Area2D 检测靠信号 + layer/mask 过滤，几乎零成本；
- RayCast 节点适合持续探测（地面、视线），即时查询适合瞬发判定（射击命中）；
- 物理篇至此闭环：地形、角色、道具、感知全部就位，可以拼出一关完整的平台关卡了。

---
## 第 8 章　UI 系统与交互

> 本章目标：掌握 Godot 的 UI 体系——Control 节点、锚点与容器布局、常用控件、主题系统与多分辨率适配。学完能独立做出 HUD 与设置菜单。

### 第 22 讲　Control 节点与容器布局

#### 概念

- **Control**：所有 UI 控件的基类节点（Label、Button 都是它的子类），与 Node2D 平行的另一棵继承分支；
- **锚点（Anchor）**：控件的四个边「钉」在父容器哪个比例位置（0~1）；
- **容器（Container）**：自动排列子控件的 Control（HBoxContainer 横排、VBoxContainer 竖排等）。

#### 原理

2D 世界节点用 `position` 定位；UI 世界则用**锚点 + 偏移（offset）**组合：

- 四个锚点 `anchor_left/top/right/bottom` 决定参照比例；
- 四个偏移 `offset_left/top/right/bottom` 是相对锚点的像素距离；
- 窗口缩放时，锚点按比例跟随——**锚点设对，适配就成了一半**。

**两条布局路线**：

1. **手动布局**：非容器父节点下直接摆（HUD 挂在 CanvasLayer 下），适合固定位置的血条、准星；
2. **容器布局**：父节点是容器时，**子控件的 position 失效**，由容器接管排列。改内容、改分辨率都不乱。

**size_flags**：子控件告诉容器「我想要更多空间」（SIZE_EXPAND）或「按内容大小」（SIZE_SHRINK_BEGIN）——弹性布局的关键。

#### 例子

**典型 HUD 结构**：

```
CanvasLayer        ← UI 层：不受游戏相机移动影响
└── Control        ← 全屏根（锚点拉满四角）
    ├── HBoxContainer（顶部）
    │   ├── TextureProgressBar   ← 血条
    │   └── Label                ← 分数
    └── CenterContainer（居中）
        └── Label                ← 提示文字
```

**常用容器速查**：

| 容器 | 排列方式 | 典型用途 |
|---|---|---|
| HBoxContainer | 横向一行 | 血条 + 数字 |
| VBoxContainer | 纵向一列 | 菜单按钮列 |
| MarginContainer | 四周留白 | 页面外壳 |
| CenterContainer | 居中 | 标题、提示 |
| GridContainer | 网格 | 背包格子 |
| PanelContainer | 带背景填充 | 信息面板 |

**弹性分配**：三个按钮要平均分满一行——每个按钮 `size_flags_horizontal = SIZE_EXPAND` 即可（编辑器工具栏的「双手箭头」图标）。

**血条贴屏幕左上**：选中 Control，工具栏选择「锚点预设 → 顶部左侧」，或直接拖锚点。编辑器顶部还有「全矩形」一键铺满。

#### 总结

- UI 一律以 Control 为根、挂 CanvasLayer 下，与游戏世界隔离；
- 容器管排列，锚点管贴边——两招覆盖绝大多数布局需求；
- 子控件在容器里 position 失效不是 bug，是特性；
- `size_flags` 是 UI 的「弹性盒子」，EXPAND + FILL 是默认搭配；
- 排版乱先想「该用哪个容器」，而不是手动挪坐标——UI 一多手动布局必然崩。

### 第 23 讲　常用 UI 控件实战

#### 概念

Godot 内置 20 余种控件，覆盖常见需求。核心几类：

| 控件 | 用途 | 关键信号 |
|---|---|---|
| `Label` / `RichTextLabel` | 文本 / 富文本 | — |
| `Button` / `TextureButton` | 按钮 | `pressed` |
| `HSlider` / `VSlider` | 滑条 | `value_changed` |
| `LineEdit` | 单行输入 | `text_changed` / `text_submitted` |
| `OptionButton` | 下拉选择 | `item_selected` |
| `TextureProgressBar` | 图片进度条（血条/读条） | `value_changed` |
| `CheckBox` / `CheckButton` | 勾选/开关 | `toggled` |

#### 原理

**控件 = 属性 + 信号**：界面展示靠属性（文本、数值），交互逻辑靠信号回调。代码改 UI 就是改属性，UI 通知代码就是发信号——与第 10 讲的信号模型完全一致。

**血条的三种做法**（按效果排序）：

1. `TextureProgressBar`（nine_patch_stretch 模式）：美术给图，血量削边不变形，最专业；
2. 两个 `ColorRect`/`NinePatchRect` 叠放，改上层 `size.x`：零美术成本；
3. `ProgressBar`：系统自带样式，原型期最快。

**血条平滑下降技巧**：直接把 hp 赋给 value 会瞬间跳变；用 Tween 补间 value，再叠一层「延迟跟随的白条」，就是格斗游戏的经典效果。

#### 例子

**设置菜单：滑条联动音量**：

```gdscript
extends VBoxContainer

@onready var slider: HSlider = $VolumeSlider
@onready var label: Label = $VolumeLabel

func _ready() -> void:
	slider.value_changed.connect(_on_value_changed)
	slider.value = 80.0   # 会触发一次回调，完成初始同步

func _on_value_changed(value: float) -> void:
	label.text = "音量：%d%%" % value
	var bus_idx := AudioServer.get_bus_index("Master")
	AudioServer.set_bus_volume_db(bus_idx, linear_to_db(value / 100.0))
```

**血条平滑 + 白条拖尾**：

```gdscript
@onready var bar: TextureProgressBar = $HealthBar
@onready var ghost: TextureProgressBar = $GhostBar   # 放在 bar 下层

func set_hp(new_hp: int) -> void:
	var tween := create_tween()
	tween.tween_property(bar, "value", new_hp, 0.1)          # 红条快速
	# 白条等 0.3 秒再慢慢追
	var ghost_tween := create_tween()
	ghost_tween.tween_interval(0.3)
	ghost_tween.tween_property(ghost, "value", new_hp, 0.5)
```

**暂停菜单显隐**：

```gdscript
func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("pause"):
		visible = not visible
		get_tree().paused = visible   # 菜单开着 = 游戏暂停
```

#### 总结

- 控件交互三步：设初值 → 连信号 → 写回调，跟 Button 的 `pressed` 一模一样；
- 音量换算公式记牢：`linear_to_db(线性值)`，UI 用 0~1，总线用 dB；
- 血条双色拖尾（快红条 + 慢白条）是性价比最高的「高级感」；
- `get_tree().paused` 配合控件的 `process_mode = PROCESS_MODE_WHEN_PAUSED`（菜单本身不受暂停影响）是暂停系统标准解；
- RichTextLabel 的 BBCode（`[color=red]危险[/color]`）适合做带样式的说明文字。

### 第 24 讲　主题（Theme）与多分辨率适配

#### 概念

- **Theme（主题资源）**：集中定义 UI 外观的系统——颜色、字体、字号、样式盒（StyleBox）按「控件类型 + 属性名」组织，一处修改全局生效；
- **多分辨率适配**：让游戏在 1920×1080、2560×1440、手机竖屏上都正确显示的机制。

#### 原理

**样式查找链**：控件外观按优先级依次查找——

```
节点自身 override → 最近祖先的 theme → 根节点全局 theme → 默认主题
```

所以小范围特例用 override，整体风格用全局 theme（挂在场景根或设为项目默认主题）。

**StyleBox**：控件的背景绘制方案。`StyleBoxFlat`（圆角/边框/纯色，参数化最常用）与 `StyleBoxTexture`（九宫格贴图，美术资源向）。

**多分辨率三要素**（项目设置 → 显示 → 窗口 → 拉伸）：

1. **模式**：选 `canvas_items`（2D 内容随窗口缩放，推荐大多数 2D 游戏）；
2. **纵横比**：`keep` 保比例留黑边 / `expand` 允许扩展可视区；
3. **基准分辨率**：`viewport_width/height`（如 1920×1080），其余分辨率按比例拉伸。

像素风游戏则用 `canvas_items + keep + 缩放=整数`（回看第 13 讲三件套）。

#### 例子

**创建全局主题**：

1. 文件系统右键 → 新建资源 → Theme；
2. 编辑主题 → 添加类目 `Button` → 添加属性 `styles/normal`，新建 StyleBoxFlat；
3. StyleBoxFlat 里设背景色、圆角半径、边框宽度与颜色——所有按钮立刻换装；
4. 继续为 Label 添加 `colors/font_color`、`fonts/font`（导入一个 ttf 字体）；
5. 项目设置 → GUI → Theme → Custom 设置为该主题——全项目生效。

**代码级局部覆写**（不打扰全局主题）：

```gdscript
func _ready() -> void:
	add_theme_color_override("font_color", Color.RED)
	add_theme_font_size_override("font_size", 28)
	$StartButton.add_theme_stylebox_override("normal",
		preload("res://ui/red_button.tres"))
```

**安全区适配**（手机刘海屏，Godot 4.3+）：

```gdscript
# 项目设置 → GUI → 布局 → 启用后可用：
func _ready() -> void:
	var safe := get_viewport().get_visible_rect()
	print("安全区域：", safe)
```

#### 总结

- 主题三层查找链：节点 override → 祖先 theme → 全局 theme；
- 原型期随便用默认，正式期先建全局主题再铺 UI，避免后期逐个返工；
- `add_theme_xxx_override` 系列 是局部定制的唯一入口；
- 2D 游戏适配公式：`canvas_items + keep + 合理基准分辨率`，像素风另加整数缩放；
- 字体记得随项目导入 ttf/otf，别依赖系统字体（导出后目标机器未必有）；
- 至此 UI 篇闭环——你的游戏已经「有脸有手」，下一章解决「骨架」问题。

---
## 第 9 章　游戏架构与工程化

> 本章目标：从小 demo 迈向「可维护的项目」——Autoload 单例管理全局状态、状态机组织 AI 行为、场景管理器统一切换与流程。这一章是从「会写」到「会做项目」的分水岭。

### 第 25 讲　Autoload 单例与全局状态

#### 概念

- **Autoload（自动加载）**：在项目设置中注册的脚本/场景，游戏启动即存在、**切换场景也不销毁**，并全局可按名字访问；
- 它是天生的**单例（Singleton）**，适合承载：全局状态、跨场景数据、事件总线、管理器（音频/存档/场景）。

#### 原理

普通节点属于某个场景，场景被切换时整棵子树被销毁——数据随之蒸发。Autoload 挂在**场景树根**之下（与当前场景平级），因此生命周期与游戏进程等长。

**注册方式**：项目设置 → 全局 → 自动加载 → 添加路径，命名（如 `GameState`）即全局访问名。

**两种注册形态**：

- 注册**脚本**：纯数据/逻辑管理器（最常用）；
- 注册**场景**：带节点的管理器（如 AudioPlayer 需要子节点时）。

**事件总线模式（Event Bus）**：Autoload 中只声明信号不写逻辑，任何模块都能 `emit` / `connect`——发布订阅的全局版，解决「深层节点间互相喊话」。

#### 例子

**全局游戏状态**（`game_state.gd`）：

```gdscript
extends Node

var score := 0
var coins := 0
var current_level := 1

func add_coin() -> void:
	coins += 1
	score += 100
```

注册为 `GameState` 后，任何脚本里直接写：

```gdscript
GameState.add_coin()
print(GameState.score)
```

**事件总线**（`events.gd`，注册为 `Events`）：

```gdscript
extends Node

signal player_died
signal score_changed(new_score: int)
signal level_completed(level_id: int)
```

发送端（玩家）：

```gdscript
func die() -> void:
	Events.player_died.emit()
	queue_free()
```

接收端（HUD，无需知道玩家是谁、在哪）：

```gdscript
func _ready() -> void:
	Events.player_died.connect(hide)
```

**重置注意**：重开游戏时记得把 Autoload 里的状态清回初值（写一个 `reset()` 在新游戏开始时调用），否则「上局分数带进下局」这类灵异bug必找上门。

#### 总结

- Autoload = 永生节点 + 全局名字，生命周期贯穿整个游戏；
- 三大经典用途：全局状态、事件总线、系统管理器（音频/存档/场景）；
- 事件总线让模块「隔空对话」而互不持有引用，是解耦神器；
- 警惕滥用：把什么都塞进 Autoload 会退化成「全局变量大杂烩」，先问「这数据真的跨场景吗」；
- Autoload 按注册顺序初始化，有依赖时注意排序。

### 第 26 讲　状态机模式与敌人 AI

#### 概念

- **状态机（Finite State Machine, FSM）**：把行为划分为有限的几个**状态**，任一时刻只处于一个状态，按**规则**在状态间迁移；
- 例：敌人的 `巡逻 ↔ 追击 → 攻击 → 受击 → 死亡`。

#### 原理

为什么需要状态机？看反面教材：

```gdscript
# 灾难：每个行为都要检查其他所有行为的状态
if can_see_player() and not attacking and not dying and ...
```

条件组合爆炸，加一个行为要改 N 处。状态机把「互斥」变成结构保证：**当前状态唯一**，行为逻辑各自封闭。

**GDScript 实现三件套**：

1. `enum` 列举状态；
2. `match current_state` 分发每物理帧的行为；
3. `_change_state(新状态)` 统一处理迁移（入口/出口逻辑集中）。

小型 AI 用枚举状态机足够；状态很多、需要复用时再升级为「节点式状态机」（每个状态是子节点）。

#### 例子

**巡逻-追击-攻击三态敌人**：

```gdscript
extends CharacterBody2D

enum State { PATROL, CHASE, ATTACK, DEAD }

const SPEED := 120.0
const ATTACK_RANGE := 40.0

var state := State.PATROL
var player: Node2D = null
var gravity := ProjectSettings.get_setting("physics/2d/default_gravity")

@onready var sprite: AnimatedSprite2D = $AnimatedSprite2D
@onready var ray: RayCast2D = $RayCast2D

func _physics_process(delta: float) -> void:
	if not is_on_floor():
		velocity.y += gravity * delta
	match state:
		State.PATROL: _patrol(delta)
		State.CHASE:   _chase(delta)
		State.ATTACK:  _attack(delta)
		State.DEAD:    pass
	move_and_slide()

func _change_state(new: State) -> void:
	if state == new:
		return
	state = new
	match state:                      # 入口动作：进状态时做一次
		State.PATROL: sprite.play("walk")
		State.CHASE:  sprite.play("run")
		State.ATTACK: sprite.play("attack")
		State.DEAD:   sprite.play("die")

func _patrol(delta: float) -> void:
	velocity.x = SPEED * (-1.0 if sprite.flip_h else 1.0)
	if not $FloorRay.is_colliding() or is_on_wall():   # 悬崖/墙壁折返
		sprite.flip_h = not sprite.flip_h
	if player and can_see(player):
		_change_state(State.CHASE)

func _chase(delta: float) -> void:
	velocity.x = signf(player.global_position.x - global_position.x) * SPEED
	sprite.flip_h = velocity.x < 0
	if global_position.distance_to(player.global_position) < ATTACK_RANGE:
		_change_state(State.ATTACK)
	elif not can_see(player):
		_change_state(State.PATROL)

func _attack(delta: float) -> void:
	velocity.x = 0.0
	await sprite.animation_finished
	if global_position.distance_to(player.global_position) < ATTACK_RANGE:
		player.take_damage(10)
	_change_state(State.CHASE)

func can_see(target: Node2D) -> bool:
	ray.target_position = to_local(target.global_position)
	ray.force_raycast_update()
	return ray.get_collider() == target
```

**要点**：`_change_state` 里的 match 负责「入口动作」（播对应动画），行为函数只管「持续做什么 + 何时迁移」——职责分离后加状态只需三步：加枚举值、写行为函数、接入 match。

#### 总结

- 状态机三要素：**状态集合、互斥当前态、迁移规则**；
- `enum + match + _change_state` 是 GDScript 的标准落地姿势；
- 入口动作（进状态播动画）与持续行为（每帧移动）分开写，清晰度倍增；
- `match` 在 Godot 4 中不需要 `break`（也不会穿透），与 C 系语言不同；
- 状态超过 7~8 个时考虑节点式状态机或 BehaviorTree 插件（如 LimboAI）。

### 第 27 讲　场景切换与游戏流程管理

#### 概念

- **场景切换**：卸载当前场景、加载新场景（关卡、菜单、结算页）；
- **游戏流程**：标题 → 主菜单 → 关卡 → 暂停/结算 → 循环，串联这些画面的管理逻辑。

#### 原理

**原生 API**：

```gdscript
get_tree().change_scene_to_file("res://levels/level_2.tscn")
get_tree().change_scene_to_packed(preload("res://ui/main_menu.tscn").instantiate())
```

两个局限催生自建管理器：

1. 切换是**硬切**，没有淡入淡出；
2. 切换后想传数据（带分数进结算页）没有现成通道——正好用上一讲的 Autoload。

**SceneManager 模式**（经典架构）：Autoload 场景含一个全屏 `ColorRect`（遮罩）+ 加载逻辑。切换流程：遮罩淡入 → 真正换场景 → 遮罩淡出。游戏逻辑只调用 `SceneManager.goto_scene(path)`，不关心细节。

**暂停哲学**：`get_tree().paused = true` 冻结所有节点后，菜单自身要设 `process_mode = PROCESS_MODE_WHEN_PAUSED` 才能响应点击（第 23 讲已见过）。

#### 例子

**带转场的场景管理器**（场景结构：`CanvasLayer → ColorRect`，脚本挂根，注册为 Autoload `SceneManager`）：

```gdscript
extends Node

@onready var fade: ColorRect = $CanvasLayer/Fade

func goto_scene(path: String) -> void:
	get_tree().paused = true
	# 1. 淡入黑幕
	var tween := create_tween()
	tween.tween_property(fade, "color:a", 1.0, 0.3)
	await tween.finished
	# 2. 切场景
	get_tree().change_scene_to_file(path)
	# 3. 淡出
	var out := create_tween()
	out.tween_property(fade, "color:a", 0.0, 0.3)
	await out.finished
	get_tree().paused = false
```

**流程状态串联**（挂在主菜单「开始」按钮上）：

```gdscript
func _on_start_pressed() -> void:
	GameState.reset()
	SceneManager.goto_scene("res://levels/level_1.tscn")

func _on_quit_pressed() -> void:
	get_tree().quit()
```

**关卡完成 → 结算页**（关卡里）：

```gdscript
func _on_goal_reached() -> void:
	GameState.score += level_bonus
	Events.level_completed.emit(level_id)
	SceneManager.goto_scene("res://ui/results.tscn")
```

结算页从 `GameState` 读数据展示——**场景传数据 = 借道 Autoload**，两场景互相 preload 是常见误区。

#### 总结

- 原生 `change_scene_to_file` 适合原型，正式项目上 SceneManager 统一管理；
- 转场公式：`await tween.finished` → 换场景 → 再淡出，暂停状态防切换途中穿帮；
- 跨场景传数据用 Autoload / 事件总线，不搞场景间直接引用；
- 菜单要响应点击必须改 `process_mode`，这是暂停系统第一大坑；
- 架构篇毕业：单例管数据、状态机管行为、管理器管流程——三件套撑起中型项目；
- 大世界（无缝地图）才需要异步加载 `ResourceLoader.load_threaded_request`，线性关卡游戏不必上。

---
## 第 10 章　3D 游戏开发

> 本章目标：跨入 3D——网格/材质/光照三要素、3D 物理与角色控制、环境与摄像机。2D 学过的节点树、信号、物理概念全部复用，只是换了一套坐标与视觉词汇。

### 第 28 讲　3D 基础：网格、材质与光照

#### 概念

- **MeshInstance3D**：3D 世界里「看得见的东西」，持有**网格（Mesh）**（几何形状）与**材质（Material）**（表面外观）；
- **网格来源**：内置图元（Box/Cylinder/Sphere，用于原型）、导入模型（glTF 2.0 是 Godot 最推荐的交换格式）；
- **光照**：三大灯——`DirectionalLight3D`（太阳，方向光）、`OmniLight3D`（点光灯泡）、`SpotLight3D`（聚光手电）。

#### 原理

3D 画面 = **网格 × 材质 × 光照** 的乘法：

- 网格定义形状（顶点/三角面）；
- 材质定义表面如何反光——`StandardMaterial3D` 的三大参数：`albedo`（基础色）、`metallic`（金属度 0~1）、`roughness`（粗糙度 0~1：越低越像镜子）；
- 光照提供能量。3D 中**没有灯就是全黑**（2D 是自发光思维，需要转变）。

**PBR 直觉**：塑料 = 低金属 + 高粗糙；金属 = 高金属 + 低粗糙；橡胶 = 全低金属 + 全高粗糙。调材质时先想「这是什么材质的实物」。

**3D 视口操作**（必须肌肉记忆）：

- 右键 + WASD：飞行漫游；
- 鼠标中键拖动：旋转视角；
- 滚轮：缩放；
- `F`：聚焦选中物体。

#### 例子

**三分钟搭一个有光的小场景**：

1. `Node3D` 为根；
2. 加 `DirectionalLight3D`，旋转到斜照角度（约 -45°, -30°）——世界立刻有了明暗；
3. 加 `MeshInstance3D`，Mesh 选 `New BoxMesh`，拉大当地面；
4. 再加一个 `MeshInstance3D` + SphereMesh，材质里把 albedo 调成红色、metallic 拉到 1.0——观察它如何变「金属球」；
5. 加 `WorldEnvironment`，环境 → 新建 Environment，背景模式选 Sky，新建 `ProceduralSkyMaterial`——有了天空调色盘。

**让物体自发光（灯箱/霓虹）**：

```gdscript
var mat := StandardMaterial3D.new()
mat.albedo_color = Color(1.0, 0.2, 0.1)
mat.emission_enabled = true
mat.emission = Color(1.0, 0.2, 0.1)
mat.emission_energy_multiplier = 2.0
$MeshInstance3D.material_override = mat
```

**导入 glTF 模型**：把 `.glb` 拖进文件系统 → 拖进场景。导入面板可调缩放/网格合并；模型材质会自动转成 StandardMaterial3D。

#### 总结

- 3D 三要素乘法口诀：**网格管形、材质管面、灯光管亮**，缺一不可；
- 原型期用图元盒（「灰盒关卡/greyboxing」）验证玩法，再替换美术资源；
- PBR 三参数（albedo/metallic/roughness）对照实物直觉调；
- glTF（.glb）是首选格式，FBX 需依赖且兼容性一般；
- `material_override` 临时换材质不改原资源，调试利器；
- 3D 坐标系是 **Y 向上、-Z 朝前**（Godot 用右手系），记不清时看视口左下角坐标轴指示器。

### 第 29 讲　3D 物理与角色控制

#### 概念

- 3D 物理与 2D 一一对应：`StaticBody3D`、`CharacterBody3D`、`RigidBody3D`、`Area3D`、`CollisionShape3D`；
- **区别**：碰撞形状是 3D 的（BoxShape3D、CapsuleShape3D、SphereShape3D、精确的 ConcavePolygonShape3D 仅用于 StaticBody）；
- 移动从 `Vector2` 变成 `Vector3(x, y, z)`。

#### 原理

2D 角色控制器的思路全部平移：

```
输入 → 组合 Vector3 速度 → move_and_slide() → is_on_floor()
```

新增的两个关键问题：

1. **移动方向相对谁？** 第三人称要「相对摄像机」移动（输入右 = 画面右），第一人称相对自身朝向；
2. **角色朝向**：移动时用 `look_at()` 或插值旋转让模型面向移动方向，否则会「倒着滑」。

**SpringArm3D（弹簧臂）**：第三人称相机的灵魂组件——从锚点伸出一段「手臂」，**自动被障碍物缩短**，防止相机穿墙。

#### 例子

**第三人称角色控制**（场景：`CharacterBody3D` + `CollisionShape3D`(胶囊) + `MeshInstance3D` + `SpringArm3D` + `Camera3D`）：

```gdscript
extends CharacterBody3D

const SPEED := 5.0
const JUMP_VELOCITY := 4.5

var gravity := ProjectSettings.get_setting("physics/3d/default_gravity")
@onready var spring_arm: SpringArm3D = $SpringArm3D

func _physics_process(delta: float) -> void:
	if not is_on_floor():
		velocity.y -= gravity * delta

	if Input.is_action_just_pressed("jump") and is_on_floor():
		velocity.y = JUMP_VELOCITY

	# 1. 输入 → 相对相机的移动方向（XZ 平面）
	var input_dir := Input.get_vector("move_left", "move_right",
		"move_forward", "move_back")
	var direction := (transform.basis * Vector3(input_dir.x, 0, input_dir.y))
	direction = direction.normalized()

	if direction:
		velocity.x = direction.x * SPEED
		velocity.z = direction.z * SPEED
		# 2. 平滑转向移动方向
		rotation.y = lerp_angle(rotation.y,
			atan2(direction.x, direction.z), 10.0 * delta)
	else:
		velocity.x = move_toward(velocity.x, 0.0, SPEED)
		velocity.z = move_toward(velocity.z, 0.0, SPEED)

	move_and_slide()

func _unhandled_input(event: InputEvent) -> void:
	# 鼠标横向移动 → 旋转弹簧臂（相机绕角色转）
	if event is InputEventMouseMotion:
		spring_arm.rotation.y -= event.relative.x * 0.005
```

**要点**：`transform.basis` 把局部方向转世界方向；`atan2(x, z)` 求面向角是 3D 角色朝向的固定句式；`lerp_angle` 处理角度环绕（179°→-179° 不绕远）。

#### 总结

- 2D 物理知识 100% 平移，只是 `Vector2 → Vector3`、`RayCast2D → RayCast3D`；
- 第三人称铁三角：**角色体 + SpringArm3D + Camera3D**，弹簧臂防穿墙；
- `Input.get_vector` 四键一次取轴，3D 移动的标准起手式；
- `atan2 + lerp_angle` 平滑转身，模型才不「鬼畜」；
- 精确网格碰撞（ConcavePolygonShape3D）只能给 StaticBody，角色用胶囊；
- 鼠标灵敏度系数 0.005 是个可用起点，做成设置项更好。

### 第 30 讲　3D 环境、摄像机与视觉技巧

#### 概念

- **WorldEnvironment**：全局环境容器——天空、环境光、雾、辉光（Glow）、色调映射；
- **Environment 中的视觉利器**：`Glow`（亮部溢光）、`SSAO`（环境光遮蔽，角落变暗更立体）、`Volumetric Fog`（体积雾，丁达尔光柱）；
- **Camera3D 关键参数**：`fov`（视野角度）、`near/far`（裁剪范围）。

#### 原理

**为什么「裸渲染」的 3D 画面很假**：缺少大气交互。真实世界的光会散射、遮挡、泛光。Environment 系统就是把这些「不真实就难受」的因素参数化：

- 天空：`ProceduralSkyMaterial` 程序天空（可调太阳位置、地平线色）或 `PanoramaSkyMaterial` 全景贴图；
- 体积雾 + 平行光 = 树林清晨的光柱效果；
- Glow 让自发光物体（第 28 讲的霓虹球）真正「发光」。

**FOV 与游戏类型**：第一人称射击常用 90°~103°（信息优先），电影感第三人称 60°~75°（构图优先）。冲刺时 FOV 微增 5° 是廉价的「速度感」。

#### 例子

**一套「傍晚森林」环境参数**（WorldEnvironment → Environment）：

```
背景：Sky（ProceduralSkyMaterial）
  ├─ 天空顶色：#3a5f8c   地平线色：#e8956b
  └─ 太阳角度调低（配合场景中 DirectionalLight3D）
环境光：Energy = 0.6（避免死黑）
雾：启用，雾光能量 = 0.8，颜色偏暖
Glow：启用，强度 0.8（自发光树叶开始发光）
色调映射：Filmic（高光过渡柔和）
```

**冲刺 FOV 反馈**：

```gdscript
@onready var cam: Camera3D = $SpringArm3D/Camera3D

func _physics_process(delta: float) -> void:
	var target_fov := 75.0
	if is_sprinting():
		target_fov = 82.0
	cam.fov = lerpf(cam.fov, target_fov, 5.0 * delta)
```

**CSG 原型搭建**（找玩法用）：`CSGBox3D` 系列节点可像捏橡皮泥一样做关卡白模，`use_collision` 勾上即带碰撞——验证 3D 玩法不用等美术。

#### 总结

- 裸场景三步救活：**程序天空 + 雾 + Glow**，成本三分钟，收益巨大；
- 视觉参数没有「标准答案」，对照参考图小步微调；
- FOV 是被低估的「手感参数」，冲刺/处决/眩晕都可动它；
- CSG 灰盒验证玩法，是 3D 立项期的标准工作流；
- SSAO/体积雾较费性能，移动端先关；
- 3D 篇到此完整：形状、材质、灯光、物理、角色、环境六大件齐活。

---
## 第 11 章　进阶系统

> 本章目标：给游戏注入「感官层」——听得到的音频、看得见的粒子、画面质感的着色器。这三样是「能玩」到「好玩好看」的催化剂。

### 第 31 讲　音频系统：从音效到背景音乐

#### 概念

- 三种播放器节点：

| 节点 | 定位 | 特点 |
|---|---|---|
| `AudioStreamPlayer` | 全局音（UI、BGM） | 不受空间影响 |
| `AudioStreamPlayer2D` | 2D 世界音 | 按 2D 位置衰减（unit_size/max_distance） |
| `AudioStreamPlayer3D` | 3D 世界音 | 3D 距离衰减 + 遮挡 |

- **音频总线（Bus）**：音频的「调音台通道」，Master 下可建 Music/SFX 子总线，各自挂混响/均衡效果。

#### 原理

**格式选型**：

- 短音效（枪声、金币）：**WAV**——无解码延迟，即点即响；
- 音乐/长音频：**OGG**——压缩体积小，支持无缝循环（导入面板 Audio → Loop 勾选）；
- MP3 有微小解码间隙，游戏内慎用。

**音效「重复感」的解药**：同一音效以 `pitch_scale` 随机 ±10% 播放，人耳立刻分辨不出重复——行业公开的秘密。

**AudioStreamPlayer 的坑**：一个节点一次只能播一个流。枪战游戏一帧三发子弹抢同一个节点 = 后发的打断先发的。解法：**对象池**预建 N 个播放器轮询使用，或给音效单独写一个 SfxPlayer Autoload。

#### 例子

**BGM 管理器**（Autoload 场景：根节点脚本 + AudioStreamPlayer 子节点）：

```gdscript
extends Node

@onready var bgm: AudioStreamPlayer = $BGMPlayer

func play_music(stream: AudioStream) -> void:
	if bgm.stream == stream:
		return                      # 同曲不重播
	var tween := create_tween()
	tween.tween_property(bgm, "volume_db", -40.0, 0.8)   # 淡出
	tween.tween_callback(func(): bgm.stream = stream)
	tween.tween_callback(bgm.play)
	tween.tween_property(bgm, "volume_db", 0.0, 0.8)    # 淡入

func _ready() -> void:
	play_music(preload("res://audio/menu_theme.ogg"))
```

**随机音高的金币声**：

```gdscript
@onready var sfx: AudioStreamPlayer = $SfxPlayer

func _on_collected() -> void:
	sfx.pitch_scale = randf_range(0.9, 1.1)
	sfx.play()
```

**总线音量控制**（对接第 23 讲的设置滑条）：

```gdscript
AudioServer.set_bus_volume_db(
	AudioServer.get_bus_index("SFX"),
	linear_to_db(0.8)
)
```

#### 总结

- 短音效用 WAV、音乐用 OGG，导入时给音乐勾循环；
- 一个播放节点 = 一个「嘴」，抢话就结巴——多声道用池；
- `pitch_scale` 随机 ±10% 是消灭「机关枪念经感」的一行神代码；
- BGM 切换记得淡入淡出（tween volume_db），硬切瞬间出戏；
- 总线分层（Music/SFX）让玩家能单独调音乐音量——好评游戏的标配。

### 第 32 讲　粒子系统：GPUParticles2D

#### 概念

- **GPUParticles2D**：GPU 上模拟大量小粒子的节点，用于火焰、烟尘、火花、落叶、爆炸；
- 两大资源：`ParticleProcessMaterial`（粒子怎么动）与纹理（粒子长什么样）；
- 核心参数：`amount`（数量）、`lifetime`（每颗粒子寿命）、`one_shot`（一次性还是持续喷发）、`emitting`（开关）。

#### 原理

粒子系统 = **发射器 + 行为规则 + 渲染**：

1. **发射形状（Emission Shape）**：粒子从哪出——点/球/矩形/环。火把用点，瀑布用矩形；
2. **行为参数**：初速度方向与大小、重力、阻尼、缩放曲线、颜色渐变（Color Ramp）；
3. **生命周期**：出生 → 按规则运动 → 寿终消失，循环往复。

**爆发 vs 持续**：火把火焰 = 持续（emitting 常开）；爆炸/受击火花 = 一次性（one_shot，触发时 `restart()`）。

**最小系统搭配**：` GPUParticles2D + 4px 白色圆点纹理 + ParticleProcessMaterial` 就能做出合格的烟雾——先把行为调对，再换美术纹理。

#### 例子

**受击火花（一次性爆发）**：

```
GPUParticles2D
├─ Process Material: New ParticleProcessMaterial
│   ├─ Emission Shape: Point
│   ├─ Direction: (0, -1)  Spread: 180      ← 全方向飞溅
│   ├─ Initial Velocity: 150~250（min/max）
│   ├─ Gravity: (0, 500)                    ← 火花落地感
│   ├─ Scale: 0.8 → 曲线随时间衰减
│   └─ Color Ramp: 白 → 橙 → 透明
├─ Texture: spark.png（8px 白点）
└─ amount: 16, lifetime: 0.4, one_shot: ON
```

```gdscript
# 触发处：
func play_hit_effect(pos: Vector2) -> void:
	var fx := hit_sparks.instantiate()
	fx.global_position = pos
	get_parent().add_child(fx)
	fx.restart()                    # 一次性粒子靠 restart 触发
```

**火把火焰（持续）**：

```
amount: 32, lifetime: 0.6
Direction: (0, -1), Spread: 20
Initial Velocity: 60~80
Gravity: (0, -100)                 ← 负重力：火焰向上飘
Scale over lifetime: 1.0 → 0.0
Color Ramp: 黄白 → 橙 → 红透明
```

**脚尘（走路时地面扬尘）**：低速度横向扩散 + 快速消散 + 跟随角色，`emitting = absf(velocity.x) > 50 and is_on_floor()`。

#### 总结

- 粒子三步走：选发射形状 → 调运动规则（速度/重力/阻尼）→ 配寿命内的外观曲线；
- **爆发用 one_shot + restart()，持续用 emitting 开关**——两种触发别混；
- Color Ramp 与 Scale 曲线是质感的来源：粒子随时间「变小变透明」几乎总是对的；
- `visibility_rect`（3D 是 `visibility_aabb`）要罩住粒子飞行范围，否则会被视口裁剪「凭空消失」；
- 粒子是纯视觉，不带碰撞——要命中判定请配合 Area2D 或射线；
- 数量够用就好，amount 拉满 500 的火把不如 32 调好的火把。

### 第 33 讲　着色器（Shader）入门

#### 概念

- **着色器**：运行在 GPU 上、逐像素/逐顶点执行的小程序，用于实现常规节点属性做不到的视觉效果；
- Godot 使用类 GLSL 语法；2D 用 `shader_type canvas_item`，3D 用 `shader_type spatial`；
- 挂载方式：任意图形节点 → `Material → New ShaderMaterial → New Shader`。

#### 原理

**两个核心函数**：

```glsl
shader_type canvas_item;

void vertex() {
	// 每个顶点执行一次：改顶点位置（波浪、摇摆）
}

void fragment() {
	// 每个像素执行一次：改最终颜色
	// 可用：TEXTURE（原图）、UV（0~1 坐标）、COLOR（输出）
}
```

**uniform**：着色器与外部（检查器/代码）的传参通道——声明 `uniform float strength;` 后，检查器出现可调滑条，代码用 `material.set_shader_parameter("strength", 0.5)` 动态修改。

**通道思维**：`COLOR = vec4(r, g, b, a)`，`COLOR.a = 0.0` 即透明——溶解、隐身、淡入淡出都从这里长出来。

#### 例子

**受击闪白（最实用的入门着色器）**：

```glsl
shader_type canvas_item;

uniform float flash : hint_range(0.0, 1.0) = 0.0;

void fragment() {
	vec4 tex = texture(TEXTURE, UV);
	// mix：按 flash 比例向纯白混合
	COLOR = vec4(mix(tex.rgb, vec3(1.0), flash), tex.a);
}
```

```gdscript
# 配合 Tween 做闪烁：
func hit_flash() -> void:
	var mat: ShaderMaterial = sprite.material
	var tween := create_tween()
	tween.tween_method(
		func(v): mat.set_shader_parameter("flash", v), 1.0, 0.0, 0.2
	)
```

**溶解消失（进度控制透明）**：

```glsl
shader_type canvas_item;

uniform float dissolve : hint_range(0.0, 1.0) = 0.0;

void fragment() {
	vec4 tex = texture(TEXTURE, UV);
	float noise = fract(sin(dot(UV, vec2(12.9898, 78.233))) * 43758.5453);
	if (noise < dissolve) {
		COLOR = vec4(tex.rgb, 0.0);   // 噪声小于阈值处透明
	} else {
		COLOR = tex;
	}
}
```

dissolve 从 0 拉到 1，图像按噪声图斑驳地消失——敌人死亡特效的经典款。

**UV 流动的水面**（顶点函数初体验）：

```glsl
shader_type canvas_item;

uniform float wave_height := 4.0;
uniform float speed := 2.0;

void vertex() {
	VERTEX.y += sin(UV.x * 10.0 + TIME * speed) * wave_height;
}
```

内置变量 `TIME`（游戏时间）让着色器天然会动。

#### 总结

- 着色器思维：**逐像素地问自己「这一格的颜色该是什么」**；
- 入门四件套：`TEXTURE / UV / COLOR / uniform`，会这四个就能做八成效果；
- 闪白是必学第一课：`mix(原色, 纯白, flash)`；
- uniform 是 C# 侧与 GPU 侧的唯一桥梁，`set_shader_parameter` 动态驱动一切；
- 调试着色器的笨办法最好用：直接把可疑值赋给 `COLOR` 看颜色；
- 想可视化搭建可用 VisualShader（节点式连线），但会手写 GLSL 后你会回来——文本更快；
- 着色器是深水区，本讲只求「看懂 + 能改」，创作从抄改现成效果开始（Godot Shaders 社区素材库可参考思路）。

---
## 第 12 章　数据、优化与发布

> 本章目标：解决「游戏做完之后」的三件事——把进度存下来、把帧数提上去、把成品发出去。这是从作品到产品的最后一公里。

### 第 34 讲　保存与加载：JSON 与 Resource

#### 概念

- **存档的两种主流方案**：

| 方案 | 格式 | 优点 | 缺点 |
|---|---|---|---|
| JSON | `.json` 文本 | 人可读、跨语言、防篡改弱 | 类型有限（无 Vector2 等） |
| Resource | `.tres` 文本 | 原生支持 Godot 任意类型 | 玩家可改、加载需信任来源 |

- **user:// 路径**：Godot 为每个游戏分配的可写目录（Windows 在 `%APPDATA%/Godot/app_userdata/`，Linux 在 `~/.local/share/godot/app_userdata/`），存档、设置必写这里——`res://` 在导出后是只读的。

#### 原理

**存档 = 游戏状态 → 字典 → 文本 → 磁盘**，读档反之：

```
GameState ──collect()──▶ Dictionary ──JSON.stringify──▶ String ──FileAccess──▶ user://save.json
```

**FileAccess 的安全用法**（Godot 4）：

```gdscript
var file := FileAccess.open(path, FileAccess.WRITE)   # 可能返回 null
if file == null:
        push_error("打开失败：" + str(FileAccess.get_open_error()))
```

**版本号意识**：存档第一行写 `"version": 2`。将来改了存档结构，凭版本号写迁移逻辑（v1 → v2 补默认字段），老玩家的进度才不会报废——发售后再想补就来不及了。

#### 例子

**完整的存档管理器**（Autoload 注册为 `SaveManager`）：

```gdscript
extends Node

const SAVE_PATH := "user://save.json"

func save_game() -> void:
        var data := {
                "version": 1,
                "level": GameState.current_level,
                "score": GameState.score,
                "coins": GameState.coins,
                "player_pos": [GameState.player_x, GameState.player_y],
                "saved_at": Time.get_datetime_string_from_system(),
        }
        var file := FileAccess.open(SAVE_PATH, FileAccess.WRITE)
        if file == null:
                push_error("存档失败")
                return
        file.store_string(JSON.stringify(data, "\t"))

func load_game() -> bool:
        if not FileAccess.file_exists(SAVE_PATH):
                return false
        var file := FileAccess.open(SAVE_PATH, FileAccess.READ)
        var data = JSON.parse_string(file.get_as_text())
        if data == null:
                return false                    # 损坏存档：返回假而不是崩溃
        if data.get("version", 0) != 1:
                return false                    # 版本不符：走迁移逻辑的位置
        GameState.current_level = data["level"]
        GameState.score = data["score"]
        GameState.coins = data["coins"]
        return true
```

**自动存档时机**（关卡完成时静默保存）：

```gdscript
func _on_level_completed() -> void:
        SaveManager.save_game()
        SceneManager.goto_scene("res://ui/results.tscn")
```

**玩家设置单独存**（与进度分开，随时覆盖）：

```gdscript
const CONFIG_PATH := "user://settings.cfg"
var config := ConfigFile.new()

func save_settings() -> void:
        config.set_value("audio", "volume", 0.8)
        config.set_value("video", "fullscreen", true)
        config.save(CONFIG_PATH)
```

#### 总结

- 存档写 `user://`，别写 `res://`（导出后只读）；
- JSON 三步曲：字典 → `JSON.stringify` → `FileAccess.store_string`；
- `JSON.parse_string` 解析失败返回 null——**永远判空**，坏档不能带崩游戏；
- Vector2 等类型转成 `[x, y]` 数组再进 JSON，读回来重建；
- 存档带版本号 + 写迁移逻辑，是对老玩家的基本礼貌；
- 设置类数据用 ConfigFile，与进度存档分文件管理。

### 第 35 讲　性能优化基础

#### 概念

- **性能优化的第一定律：先测量，后优化**。凭感觉优化是赌博，Profiler 是仪表盘；
- 三个核心指标：FPS（帧率）、每帧耗时（ms）、内存占用；
- Godot 自带工具：调试器 → **监视器（Monitors）**（实时曲线）与 **分析器（Profiler）**（函数级耗时）。

#### 原理

**60 FPS 的预算**：每帧 16.6ms。优化就是让「最重的函数 × 调用次数」总和压进预算。

**2D 游戏三大吞帧大户**：

1. **Draw Call 过多**：每次切换纹理就多一次绘制提交。同图精灵会被自动合批，**杂图乱序排列 = 合批失效**；
2. **每帧节点查询**：`get_node()`、`find_child()` 在 `_process` 里调用是隐形杀手——引用缓存到成员变量；
3. **物理形状过精**：百顶点多边形当地面用，物理步进直接跪。

**对象池（Object Pool）思想**：频繁 `instantiate() + queue_free()`（子弹、粒子）会产生内存分配压力。改成「预生成一批 → 用完回收 → 循环使用」，GC 压力归零。

#### 例子

**用分析器定位热点**：

1. 运行游戏 → 调试器 → 分析器 → 启动；
2. 玩 30 秒卡顿场景 → 停止；
3. 按「自耗时（Self Time）」倒序排列——榜首就是元凶。

**坏代码 vs 好代码（节点引用）**：

```gdscript
# ❌ 每帧遍历路径找节点
func _process(delta: float) -> void:
        get_node("../Player").position.x += 100.0 * delta

# ✅ 就绪时缓存一次
@onready var player: Node2D = get_node("../Player")
func _process(delta: float) -> void:
        player.position.x += 100.0 * delta
```

**子弹对象池**：

```gdscript
extends Node2D

const POOL_SIZE := 64
var pool: Array[Node2D] = []

func _ready() -> void:
        var bullet_scene := preload("res://bullet.tscn")
        for i in POOL_SIZE:
                var b := bullet_scene.instantiate()
                b.set_process(false)      # 睡眠省性能
                b.hide()
                add_child(b)
                pool.append(b)

func fire(pos: Vector2, dir: Vector2) -> void:
        for b in pool:
                if not b.visible:                       # 找空闲子弹
                        b.global_position = pos
                        b.show()
                        b.set_process(true)
                        b.direction = dir
                        return
```

**分层合批排布**：同一张图集的精灵在场景树中相邻摆放（杂讯远离），渲染器自动合批，Draw Call 显著下降——关卡排布时就该有此意识。

#### 总结

- 优化流程铁三角：**Profiler 找热点 → 只改最重的那一个 → 复测验证**；
- `_process` 里的 `get_node/find_child` 一律提升为 `@onready` 缓存；
- 子弹/特效这类高频生灭物，上对象池；
- 2D 灯光、实时阴影、MSAA、每帧 print 都是不起眼的耗电大户，移动端逐项排查；
- 过早优化是万恶之源——先做完，再变快；
- 帧率优化的底线标准：目标平台最低配机型稳定跑住目标帧率。

### 第 36 讲　多平台导出与课程总结

#### 概念

- **导出（Export）**：把项目打包成目标平台可运行的产品（Windows 的 exe、Web 的 HTML5、Android 的 apk……）；
- **导出模板（Export Templates）**：各平台的运行时底座，与编辑器版本严格对应，首次导出前需下载安装（编辑器 → 管理导出模板）。

#### 原理

**一次开发，多处导出**：你的 GDScript 与场景在模板运行时上执行，与平台无关。真正平台相关的是**签名与商店要求**：

| 平台 | 要点 |
|---|---|
| Windows | 最简单，zip 或安装器；注意杀软误报（可代码签名缓解） |
| Linux | 直接可执行文件 |
| macOS | 需签名 + 公证才能顺畅分发给他人 |
| Android | 装 Android Build Template 或用预编译流程；发布需 keystore 签名 |
| iOS | 需要 macOS + Xcode 环境，流程最长 |
| Web (HTML5) | 上 itch.io 秒开；注意 SharedArrayBuffer 要求（跨域隔离头）与线程限制 |

**导出清单（Release Checklist）**：

1. 项目设置：图标、窗口标题、基准分辨率、输入映射齐全；
2. 主场景确认、调试代码（print）清理；
3. 版本号写进导出预设；
4. `.gitignore` 含 `.godot/`（若用 Git）；
5. 在**目标平台真机**上过一遍全流程，而非只在编辑器里「应该没问题」。

#### 例子

**导出 Windows 版全流程**：

1. 编辑器 → 编辑器 → 管理导出模板 → 下载并安装（约 1 GB，一次即可）；
2. 项目 → 导出 → 添加 → Windows；
3. 检查「主场景」、填产品名版本号；
4. 点击「导出项目」→ 得到 `我的游戏.exe` + `.pck`（或勾嵌入式打包单文件分发）；
5. 双击运行，全流程试玩。

**导出后路径检查**（存档在用户目录）：

```gdscript
func _ready() -> void:
        print("存档位置：", ProjectSettings.globalize_path("user://"))
```

**课程总结：你的 Godot 知识地图**：

| 篇章 | 掌握的能力 |
|---|---|
| 第 1-3 章 | 引擎思维：节点/场景/GDScript——一切功能的原材料 |
| 第 4 章 | 信号与输入：解耦通信 + 玩家操作的抽象 |
| 第 5-6 章 | 2D 视觉：渲染、坐标、相机、三种动画 |
| 第 7 章 | 2D 物理：四体协作 + 手感级角色控制器 |
| 第 8 章 | UI：容器布局、控件、主题、多分辨率 |
| 第 9 章 | 架构：单例、事件总线、状态机、场景管理 |
| 第 10 章 | 3D：三要素、物理、角色、环境 |
| 第 11 章 | 感官层：音频、粒子、着色器 |
| 第 12 章 | 产品化：存档、优化、导出 |

**下一步路标**：

- **做一款完整小游戏**（建议 48 小时游戏 Jam 规格：一个机制做到底）；
- 深入方向自选：着色器（Shaders 社区）、网络多人（MultiplayerAPI）、动画剪辑（AnimationTree 状态混合）、Tilemap 进阶（Terrain/遮挡层）；
- 官方文档与 `F1` 内置类参考是你最可靠的两本词典。

#### 总结

- 导出模板与编辑器版本必须一致，升级编辑器记得重装模板；
- itch.io（Web/桌面）是独立游戏最快的发布试验场，Steam 则需上架流程；
- 发布前清单过一遍，尤其是「目标机器实测」；
- 本课程给了你一张完整的地图，但肌肉在键盘上——**现在就去做一个属于你的游戏吧**。

---

## 结语

恭喜你完成全部 36 讲！从「Godot 是什么」到「把游戏发布出去」，你已经走完了游戏开发的完整闭环。

最后的建议只有三条：

1. **动手优先**：任何一讲没跑过代码，都算没学过；
2. **小步交付**：先做完一个丑但能玩的游戏，再做下一个漂亮的游戏；
3. **保持好奇**：引擎只是工具，好玩的游戏来自你对「有趣」的理解。

祝你做出让玩家记住的游戏。我们江湖再见！

---
