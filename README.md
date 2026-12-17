# Connect Four 3D

A two-player Connect Four in Unity with a full 3D board, built as a short technical case.

![Gameplay](gameplay.gif)

## Features

- Hot-seat multiplayer on one device
- 3D board and discs with a drop guide showing where the next disc will land
- Win detection in all four directions from the last disc played
- Win tally per colour saved between sessions (PlayerPrefs)
- Disc pooling, so no discs are instantiated during play

## Code overview

Unity 2022.3 · C#

| Path (`Assets/Scripts/`) | Responsibility |
| --- | --- |
| `Managers/GameManager.cs` | Turn order and game-over state |
| `Managers/InputManager.cs` | Column selection |
| `Managers/DiscManager.cs` | Takes a disc from the pool and drops it for the current player |
| `Board.cs`, `Slot.cs`, `GridSlot.cs` | Board grid, slot state, drop guide |
| `Disc.cs`, `DiscPooler.cs` | Disc movement and pooling |

## Run it

Open the folder with Unity **2022.3.19f1**, open `Assets/Scenes/Game.unity` and press Play.

## Author

Yusuf Bektas · [Portfolio](https://agolho.github.io) · [LinkedIn](https://www.linkedin.com/in/yusufbektas/)
