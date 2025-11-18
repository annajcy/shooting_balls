# Shooting Balls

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
