# Shooting Balls

一个基于 Unity 引擎开发的 3D 射击游戏，玩家通过瞄准和发射炮弹来击中目标塔。

[English](#english) | [中文](#chinese)

---

## <a name="chinese"></a>中文说明

### 📝 项目简介

Shooting Balls 是一款第三人称射击游戏，玩家控制一个发射器向目标塔发射炮弹。游戏采用了状态机架构设计，支持多种相机视角和输入控制方式。

### ✨ 主要特性

- **多种游戏状态**：包括瞄准、发射、飞行、到达等多个游戏阶段
- **灵活的输入系统**：支持弹弓式（Sling Shot）和触摸式（Touch）两种瞄准方式
- **动态相机系统**：基于 Cinemachine 实现的多视角相机切换
  - 总览视角（Overview）
  - 瞄准视角（Aim）
  - 跟踪视角（Travel）
  - 到达视角（Arrival）
- **模块化架构**：
  - 事件系统（Event System）
  - 状态机（State Machine）
  - 对象池（Object Pool）
  - 资源管理（Addressables Resource Management）
- **可扩展的子弹系统**：基于工厂模式的子弹生成系统

### 🎮 游戏玩法

1. **瞄准阶段**：通过弹弓或触摸控制方式调整发射器的俯仰角和偏航角
2. **发射阶段**：设定合适的发射力度，发射炮弹
3. **飞行阶段**：相机跟随炮弹飞行轨迹
4. **到达阶段**：炮弹击中或未击中目标后的结果展示

### 🛠️ 技术栈

- **游戏引擎**：Unity 2022.3.17f1c1
- **渲染管线**：Universal Render Pipeline (URP) 14.0.11
- **相机系统**：Cinemachine (Feature Cinematic 1.0.0)
- **资源管理**：Addressables 1.21.21
- **输入系统**：Unity Input System 1.7.0
- **UI 系统**：TextMesh Pro 3.0.6
- **脚本语言**：C#

### 📋 系统要求

- Unity 2022.3.17f1c1 或更高版本
- 支持 Universal Render Pipeline
- 推荐配置：
  - 处理器：Intel Core i5 或同等性能
  - 内存：8 GB RAM
  - 显卡：支持 DirectX 11 的独立显卡

### 🚀 安装与运行

#### 克隆项目

```bash
git clone https://github.com/annajcy/shooting_balls.git
cd shooting_balls
```

#### 在 Unity 中打开项目

1. 打开 Unity Hub
2. 点击 "打开" 或 "Add"
3. 选择克隆下来的项目文件夹
4. 等待 Unity 导入所有资源和依赖包

#### 运行游戏

1. 在 Unity 编辑器中打开 `Assets/Scenes/GameScene.unity` 场景
2. 点击播放按钮开始游戏

#### 构建游戏

1. 打开 `File` > `Build Settings`
2. 选择目标平台（Windows、macOS、Linux、WebGL 等）
3. 点击 `Build` 或 `Build and Run`

### 🎯 控制方式

游戏支持两种瞄准输入模式，可在游戏中切换：

#### 弹弓模式（Sling Shot）
- 使用 Unity Input System 进行瞄准控制
- 调整发射器的角度和方向
- 设定发射力度

#### 触摸模式（Touch）
- 支持触摸屏设备
- 直观的触摸拖拽操作
- 适合移动设备

### 📁 项目结构

```
shooting_balls/
├── Assets/
│   ├── Scenes/              # 游戏场景
│   │   └── GameScene.unity  # 主游戏场景
│   ├── Scripts/             # C# 脚本
│   │   ├── Bullet/          # 子弹相关脚本
│   │   ├── Cameras/         # 相机管理脚本
│   │   ├── Canvases/        # UI 画布脚本
│   │   ├── Framework/       # 框架代码（事件、状态机、单例等）
│   │   ├── Gameplay/        # 游戏逻辑和状态管理
│   │   ├── Shooter/         # 发射器控制脚本
│   │   └── Utilities/       # 工具类
│   ├── Prefabs/             # 预制体资源
│   │   ├── DefaultBullet.prefab
│   │   ├── Environment.prefab
│   │   ├── Shooter.prefab
│   │   └── Tower.prefab
│   ├── Settings/            # 项目设置
│   ├── Resources/           # 资源文件
│   └── AddressableAssetsData/ # Addressables 配置
├── Packages/                # Unity 包依赖
├── ProjectSettings/         # Unity 项目设置
└── README.md               # 项目说明文档
```

### 🏗️ 核心架构

#### 状态机系统
游戏采用状态机模式管理不同的游戏阶段：
- `AimState` - 瞄准状态
- `TravelState` - 飞行状态
- `ArrivalState` - 到达状态
- `ArrivalTowerState` - 击中塔状态
- `OverviewState` - 总览状态

#### 事件系统
使用集中式事件中心（EventCenter）进行组件间通信：
- `EventType.Shoot` - 发射事件
- `EventType.EnterAim` - 进入瞄准状态
- `EventType.EnterTravel` - 进入飞行状态
- `EventType.ChangePitch` - 改变俯仰角
- `EventType.ChangeYaw` - 改变偏航角
- 等等...

#### 资源管理
使用 Unity Addressables 系统进行资源的异步加载和管理，支持资源的动态加载和卸载。

### 🔧 开发相关

#### 添加新的子弹类型

1. 在 `Assets/Scripts/Bullet/` 目录下创建新的子弹类，继承自 `BaseBullet`
2. 在 `BulletType` 枚举中添加新类型
3. 在 `BulletSpawner.OnShoot()` 方法中添加对应的生成逻辑
4. 创建对应的预制体并配置到 Addressables 中

#### 扩展游戏状态

1. 在 `Assets/Scripts/Gameplay/State/` 目录下创建新状态类
2. 继承自 `GameplayBaseState`
3. 实现 `OnEnter()`, `OnUpdate()`, `OnQuit()` 方法
4. 在状态机中注册新状态

### 📦 依赖包

主要 Unity 包依赖：
- `com.unity.addressables`: 1.21.21
- `com.unity.cinemachine`: (Feature Cinematic 1.0.0)
- `com.unity.inputsystem`: 1.7.0
- `com.unity.render-pipelines.universal`: 14.0.11
- `com.unity.textmeshpro`: 3.0.6
- `com.unity.timeline`: 1.7.6

完整的依赖列表请查看 `Packages/manifest.json` 文件。

### 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 📄 许可证

本项目的许可证信息请查看仓库中的 LICENSE 文件（如有）。

---

## <a name="english"></a>English

### 📝 Project Overview

Shooting Balls is a third-person shooting game developed with Unity, where players aim and fire projectiles at a target tower.

### ✨ Key Features

- **Multiple Game States**: Including aim, shoot, travel, arrival and other game phases
- **Flexible Input System**: Supports both Sling Shot and Touch aiming modes
- **Dynamic Camera System**: Multi-angle camera switching based on Cinemachine
  - Overview Camera
  - Aim Camera
  - Travel Camera (follows bullet)
  - Arrival Camera
- **Modular Architecture**:
  - Event System
  - State Machine
  - Object Pool
  - Addressables Resource Management
- **Extensible Bullet System**: Factory pattern-based bullet spawning system

### 🎮 Gameplay

1. **Aim Phase**: Adjust shooter's pitch and yaw angle using slingshot or touch controls
2. **Shoot Phase**: Set appropriate force and fire the bullet
3. **Travel Phase**: Camera follows the bullet trajectory
4. **Arrival Phase**: Display results after bullet hits or misses the target

### 🛠️ Tech Stack

- **Game Engine**: Unity 2022.3.17f1c1
- **Render Pipeline**: Universal Render Pipeline (URP) 14.0.11
- **Camera System**: Cinemachine (Feature Cinematic 1.0.0)
- **Resource Management**: Addressables 1.21.21
- **Input System**: Unity Input System 1.7.0
- **UI System**: TextMesh Pro 3.0.6
- **Scripting Language**: C#

### 📋 System Requirements

- Unity 2022.3.17f1c1 or higher
- Universal Render Pipeline support
- Recommended specs:
  - Processor: Intel Core i5 or equivalent
  - Memory: 8 GB RAM
  - Graphics: DirectX 11 compatible GPU

### 🚀 Installation & Running

#### Clone the Repository

```bash
git clone https://github.com/annajcy/shooting_balls.git
cd shooting_balls
```

#### Open in Unity

1. Open Unity Hub
2. Click "Open" or "Add"
3. Select the cloned project folder
4. Wait for Unity to import all assets and dependencies

#### Run the Game

1. Open `Assets/Scenes/GameScene.unity` scene in Unity Editor
2. Click the Play button to start the game

#### Build the Game

1. Open `File` > `Build Settings`
2. Select target platform (Windows, macOS, Linux, WebGL, etc.)
3. Click `Build` or `Build and Run`

### 🎯 Controls

The game supports two aiming input modes, switchable during gameplay:

#### Sling Shot Mode
- Uses Unity Input System for aim control
- Adjust shooter's angle and direction
- Set firing force

#### Touch Mode
- Supports touchscreen devices
- Intuitive touch and drag operations
- Suitable for mobile devices

### 📁 Project Structure

```
shooting_balls/
├── Assets/
│   ├── Scenes/              # Game scenes
│   │   └── GameScene.unity  # Main game scene
│   ├── Scripts/             # C# scripts
│   │   ├── Bullet/          # Bullet-related scripts
│   │   ├── Cameras/         # Camera management
│   │   ├── Canvases/        # UI canvas scripts
│   │   ├── Framework/       # Framework code (events, state machine, singletons, etc.)
│   │   ├── Gameplay/        # Game logic and state management
│   │   ├── Shooter/         # Shooter controller scripts
│   │   └── Utilities/       # Utility classes
│   ├── Prefabs/             # Prefab assets
│   │   ├── DefaultBullet.prefab
│   │   ├── Environment.prefab
│   │   ├── Shooter.prefab
│   │   └── Tower.prefab
│   ├── Settings/            # Project settings
│   ├── Resources/           # Resource files
│   └── AddressableAssetsData/ # Addressables configuration
├── Packages/                # Unity package dependencies
├── ProjectSettings/         # Unity project settings
└── README.md               # Project documentation
```

### 🏗️ Core Architecture

#### State Machine System
The game uses state machine pattern to manage different game phases:
- `AimState` - Aiming state
- `TravelState` - Bullet travel state
- `ArrivalState` - Arrival state
- `ArrivalTowerState` - Tower hit state
- `OverviewState` - Overview state

#### Event System
Uses centralized EventCenter for inter-component communication:
- `EventType.Shoot` - Shoot event
- `EventType.EnterAim` - Enter aim state
- `EventType.EnterTravel` - Enter travel state
- `EventType.ChangePitch` - Change pitch angle
- `EventType.ChangeYaw` - Change yaw angle
- And more...

#### Resource Management
Uses Unity Addressables system for asynchronous resource loading and management, supporting dynamic loading and unloading.

### 🔧 Development

#### Adding New Bullet Types

1. Create a new bullet class in `Assets/Scripts/Bullet/`, inherit from `BaseBullet`
2. Add new type to `BulletType` enum
3. Add corresponding spawn logic in `BulletSpawner.OnShoot()` method
4. Create corresponding prefab and configure in Addressables

#### Extending Game States

1. Create new state class in `Assets/Scripts/Gameplay/State/`
2. Inherit from `GameplayBaseState`
3. Implement `OnEnter()`, `OnUpdate()`, `OnQuit()` methods
4. Register new state in state machine

### 📦 Dependencies

Main Unity package dependencies:
- `com.unity.addressables`: 1.21.21
- `com.unity.cinemachine`: (Feature Cinematic 1.0.0)
- `com.unity.inputsystem`: 1.7.0
- `com.unity.render-pipelines.universal`: 14.0.11
- `com.unity.textmeshpro`: 3.0.6
- `com.unity.timeline`: 1.7.6

See `Packages/manifest.json` for complete dependency list.

### 🤝 Contributing

Issues and Pull Requests are welcome!

### 📄 License

Please check the LICENSE file in the repository for licensing information (if available).

---

### 📧 Contact

For questions or suggestions, please open an issue in the GitHub repository.
