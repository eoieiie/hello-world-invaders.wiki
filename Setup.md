# Setup

## Build and run

Requires JDK 17. The game font is in the repository (`res/silkscreen`), so nothing else needs to be installed.

```bash
git clone https://github.com/eoieiie/hello-world-invaders.git
cd hello-world-invaders
javac -d bin $(find src -name "*.java") && java -cp bin:res engine.Core
```

Windows (PowerShell):

```powershell
javac -d bin (Get-ChildItem -Recurse src -Filter *.java).FullName; java -cp "bin;res" engine.Core
```

To skip the menu and start at a level (for example level 5): add `-Dgame.startLevel=5` before `engine.Core`.

## How the game runs

The game starts in `engine.Core.main`, which creates the window and then loops over one number, `returnCode`. `Core` creates the screen for that number, and `Frame.setScreen` runs it. `Screen.run` calls `update()` at a fixed frame rate until `isRunning` becomes false, then the screen returns the next `returnCode`.

```mermaid
flowchart TD
    Start([Core.main]) --> Title["TitleScreen (code 1)"]
    Title -->|"Play (2)"| Tutorial[TutorialScreen]
    Title -->|"3 to 7"| Menu["High scores (3), Settings (4), Shop (5),<br/>Achievements (6), Customize (7)"]
    Menu -->|"ESC (1)"| Title
    Title -->|"Exit (0)"| End([Game closes])
    Tutorial -->|"ESC (1)"| Title
    Tutorial -->|"Finish or S (2)"| Game["GameScreen, one per level"]
    Game -->|"Next level"| Game
    Game -->|"Diamonds pending"| CashOut[CashOutScreen]
    CashOut -->|Continue| Game
    CashOut -->|"Cash out"| Score[ScoreScreen]
    Game -->|"No lives left or last level done"| Score
    Score -->|"ESC (1)"| Title
    Score -->|"Space (2)"| Tutorial
```

An unknown code logs a warning and returns to the menu. Between levels, `Core` builds a new `GameState` that carries the score, lives and counters forward.

## How the packages connect

```mermaid
flowchart LR
    subgraph engine
        Core
        Frame
        Input[InputManager]
        Draw[DrawManager]
        File[FileManager]
    end
    subgraph screen
        Screens["Screen subclasses"]
        Game[GameScreen]
    end
    Core -->|"creates and runs"| Screens
    Core -->|"creates and runs"| Game
    Frame -->|"sends key and mouse events"| Input
    Screens -->|"reads"| Input
    Screens -->|"draws through"| Draw
    Screens -->|"high scores"| File
    Game -->|"owns and updates"| Entity["entity: Ship, EnemyShip, Bullet ..."]
    Game --> Item["item: drops and effects"]
    Screens -->|"Shop and Customize"| Shop["shop: catalog and skins"]
    Screens --> Sound["engine.soundEngine: SoundManager"]
```

`engine` and `screen` import each other: `Core` creates the screens, and `DrawManager` uses `MenuItem` and `Starfield`. Do not add new cycles without a reason.

## Shared files

These are used by almost every feature. The tech lead (Hyeokjun) reviews every PR that changes them, so add him as a reviewer.

| File | Change here when |
|---|---|
| `engine/Core.java` | Adding a screen or changing the screen flow |
| `screen/Screen.java` | Changing what every screen does |
| `screen/GameScreen.java` | Changing gameplay |
| `engine/DrawManager.java` | Adding a drawing helper that more than one screen needs |

Keep changes in these files small, and mention them in the PR description. Two PRs touching the same part of a shared file conflict easily, so tell the tech lead at planning if you expect that.

## Adding a screen

1. Create a class in `screen` that extends `Screen`. Set `returnCode = 1` in the constructor so it returns to the menu.
2. Add one line to `MenuItem` with an unused code. The order of the lines is the order on the menu.
3. Add a `case` for that code in `Core.main`.
4. Follow the `Screen Rules` page: title through `drawScreenTitle`, keys through `drawKeyHints`, ESC goes back.

`Screen` sets `returnCode` to `0` by default, and `0` exits the game. A new screen that forgets step 1 closes the game when it ends.
