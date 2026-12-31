# HyperFindV1

A 2D hidden-object ("find the items") Unity game prototype featuring interactive selectable objects, a sidebar target list, custom cursor effects, lighting/fire visuals, and a full scene flow from landing menu to gameplay and credits.

## Key Systems & Features

- **Hidden-Object System (`FindSystem`, `SideBarSystem`, `ScriptableObjectScripts`)**:
  - `FindSystemManager`, `SelectableObjectController`, `SelectableObjectSO`, and `ObjectsListSO` for defining and tracking target objects in a scene.
  - `LabelListController` and `ObjectsPanelController` for displaying target items in the UI sidebar.
  - `EventChannelSO` for decoupled ScriptableObject-based signaling.
- **Scene Flow & UI (`LandingScene`, `Level1Scene`, `CreditsScene`, `SceneChangeSystem`)**:
  - Scenes: `LandingScene.unity`, `LoadingScene.unity`, `Level_1.unity`, `CreditsScene.unity`, and `ExperimentalScene.unity`.
  - Managed via `LandingSceneManager`, `LandingController`, `MainMenuController`, `ExtendedButton`, `LoadingManager`, `SceneChangeManager`, `Level1SceneManager`, `UIManager`, and `CreditsSceneManager`.
- **Visuals, Lighting & Effects (`CursorSystem`, `FireSystem`, `Level1Scene`, `CameraManagers`)**:
  - `CursorEffectsController`, `FireController`, `LightsManager`, and `CameraManager`.
- **Audio, Persistence & Dev Tools**:
  - `AudioManager`, `PersistentControllersManager`, `DevPanelController`, and utility helpers (`Singleton`, `AutoDestroy`).

## Project Structure

```text
HyperFindV1/
├── Assets/
│   ├── 3rd Party/          # AllIn1SpriteShader, HardLight2D, JMO Cartoon FX, EffectTexturesAndPrefabs
│   ├── Audio/
│   ├── Fonts/
│   ├── Materials/
│   ├── Particles/
│   ├── Prefabs/
│   ├── Scenes/             # LandingScene, LoadingScene, Level_1, CreditsScene, ExperimentalScene
│   ├── ScriptableObjects/
│   ├── Scripts/            # FindSystem, SideBarSystem, CursorSystem, AudioSystem, SceneChangeSystem, etc.
│   └── Textures/
├── Packages/
└── ProjectSettings/
```

## Tech Stack & Requirements

- **Unity Editor**: `2020.3.4f1`
- **Language**: C#
- **Key Unity Packages**:
  - 2D Sprite (`1.0.0`)
  - Cinemachine (`2.5.0`)
  - Post Processing (`2.3.0`)
  - Vector Graphics (`2.0.0-preview.14`)
  - TextMesh Pro (`3.0.1`), uGUI (`1.0.0`), Timeline (`1.4.7`)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/ricardj/HyperFindV1.git
   ```
2. Open the project in **Unity Hub** using Unity `2020.3.4f1`.
3. Open `Assets/Scenes/LandingScene.unity` (or `Assets/Scenes/Level_1.unity` directly) and press **Play**.
