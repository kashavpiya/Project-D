# Project-D (Dog Run)

An endless-runner game built in **Unity (C#)** featuring character selection, dynamic enemy spawning, collectible gems/pickups, score tracking, and audio controls.

## Built With

- **Engine:** Unity `2021.3.4f1` (LTS)
- **Language:** C#

## Scenes

- `MainMenu.unity` — Title screen and entry menu
- `CharacterSelect.unity` — Choose your runner character
- `Gameplay.unity` — Main endless-runner gameplay loop
- `SampleScene.unity` — Default sandbox scene

## Key Scripts

Located in `Project D/Assets/Scripts/`:

| Script | Responsibility |
| --- | --- |
| `GameManager.cs` | Core game state and scene/flow management |
| `PlayerMovement.cs` | Player controls and runner movement |
| `FollowPlayer.cs` | Camera tracking |
| `EnemySpawner.cs` & `EnemyMovement.cs` | Obstacle/enemy spawning and behavior |
| `GemGenerator.cs` & `pickUpPoints.cs` | Collectible spawning and pickup handling |
| `Collector.cs` | Off-screen cleanup |
| `ScoreManager.cs` | Score tracking |
| `MainMenuController.cs`, `CharacterSelectController.cs`, `UIController.cs` | Menus and in-game HUD |
| `MusicController.cs` & `ButtonSoundController.cs` | Background music and UI SFX |

## Opening & Running Locally

1. Install **Unity Hub** and Unity **`2021.3.4f1`** (or a compatible 2021.3 LTS release).
2. Clone this repository:
   ```bash
   git clone https://github.com/kashavpiya/Project-D.git
   ```
3. In Unity Hub, click **Add** and select the inner `Project D/` folder.
4. Open `Assets/Scenes/MainMenu.unity` and press **Play** (or build via **File → Build Settings**).
