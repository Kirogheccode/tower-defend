# Tower Defense architecture

This guide describes the gameplay on `main` and `master`, based on the [`Final--01` gameplay snapshot](https://github.com/Kirogheccode/tower-defend/tree/14072c42c17d06b984df06d45ded0de7402b30cd). See the [README](README.md#build-and-run) for the Windows build and launch steps.

## Startup and frame loop

[`main.cpp`](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/main.cpp) constructs `Game("config.txt")` and calls `run()`. [Initialization](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/InitGame.cpp#L43) creates the SFML window and game objects, loads assets, and sets up menus and maps. Menu interactions invoke callbacks stored in `CInput` components, which update the active screen or overlay.

Each frame, [`Game::run()`](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/Game.cpp#L1106) reads elapsed time from the SFML clock, handles input, and updates music. The loop still renders while paused.

```mermaid
flowchart TD
    Frame["Read elapsed time"] --> Input["Handle input and update music"]
    Input --> Paused{"Paused?"}
    Paused -->|Yes| PausedRender["Render"]
    PausedRender --> Frame
    Paused -->|No| Movement["Update movement"]
    Movement --> Render["Render"]
    Render --> Combat["Run tower attacks and resolve collisions"]
    Combat --> InMap{"Map active?"}
    InMap -->|Yes| Waves["Check wave completion and spawn enemies"]
    InMap -->|No| Frame
    Waves --> Frame
```

## Entities and combat

Early versions used separate `Enemy`, `Tower`, and `Bullet` classes. The team identified repeated sprite and position code across those classes. The [refactor](https://github.com/Kirogheccode/tower-defend/commit/2decbcdcfe9380109b7794e621fffb450c3ccb8e) moved shared capabilities into components and put gameplay systems such as movement and collision in `Game`.

[`Entity`](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/Entity.h#L17) holds an ID, a tag, an active flag, and shared pointers to [components](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/Components.h). Components hold data and behavior for health, movement, sprites, and input. `Game` keeps one `EntityManager` for gameplay objects and a manager per scene in `m_scenes` for objects such as buttons and tower placement spots. Initialization creates enemies, towers, and projectiles. The game activates them when needed and resets them for reuse.

1. **Placement.** The player chooses a tower type and clicks an available placement spot. If they have enough coins, the [input handler](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/Game.cpp#L917) deducts the cost, marks the spot occupied, and activates a tower of that type.
2. **Targeting.** Once a tower's cooldown expires, [`TowerAttack()`](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/Game.cpp#L2257) picks the closest active enemy within range. `Shoot()` activates an available projectile and sets its velocity toward the target.
3. **Impact.** [`sCollision()`](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/Game.cpp#L276) applies damage and deactivates the projectile. It updates the enemy's health bar or awards coins and deactivates the enemy when its health reaches zero.

## Maps and waves

[`config.txt`](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/config.txt) defines the window and the stats for towers, enemies, and projectiles. It also gives the enemy counts for each wave and map. [`MapBase.txt`](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/MapBase.txt) defines tower placement spots. Enemy waypoints live in the `CMovement` component.

[`SpawnEnemy.cpp`](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/SpawnEnemy.cpp) advances through three enemy types per wave and activates enemies according to the configured counts and spawn timers. On the fourth map, each spawn selects one of four predefined routes. An enemy that completes its route costs the player a life. Clearing all three waves wins the map.

## Local saves

The **Save** action queues a write to the current map's text file, `map1.txt` through `map4.txt`. [`sSaveGame()`](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/Game.cpp#L1147) writes the timestamp, wave index, spawn timers and counts, remaining lives, coins, active enemy positions and route progress, tower positions and levels, and placement spot states. **Load Game** reads the chosen file and uses those fields to restore part of the game state. The file omits each enemy's current hit points and the state of in-flight projectiles.

Starting a new game clears that map's save file. [`sLoadGame()`](https://github.com/Kirogheccode/tower-defend/blob/14072c42c17d06b984df06d45ded0de7402b30cd/Game.cpp#L1578) uses an equality comparison in the branches for `Type2`, `Type3`, and `Done`. Those branches leave the existing spawn stage unchanged, so a loaded game can resume in the wrong stage.
