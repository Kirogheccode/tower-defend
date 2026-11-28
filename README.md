# Tower Defense

Tower Defense is a Windows desktop game built with C++ and SFML. Place and upgrade towers, then defend your base against enemy waves across four maps.

[Watch the team's gameplay demo on YouTube](https://youtu.be/_4MTalhDfI0).

## Gameplay

- Place towers on marked spots, upgrade them as you earn coins, or sell them to free up a spot.
- Towers fire at enemies in range. Defeating enemies earns coins, while enemies that reach the end of a route cost you lives.
- Save and reload a partial game state, with one local save slot per map.

See [How to play](docs/GAMEPLAY.md) for controls, saves, and quick checks.

## My contributions

I'm **Nguyễn Lê Hoàng Khải**, one of five team members on this object-oriented programming course project. I wrote and debugged the C++ gameplay code for the work below.

- **Component-based gameplay.** Refactored separate enemy, tower, and projectile classes into a shared `Entity` type. I used composition to reuse position, movement, health, and rendering components across game objects. [Refactor commit](https://github.com/Kirogheccode/tower-defend/commit/2decbcdcfe9380109b7794e621fffb450c3ccb8e) · [Current entity code](src/Entity.h)
- **Enemy waves and movement.** Implemented timed enemy waves that activate inactive enemies according to each map's configuration. Added multiple predefined waypoint paths for enemies on the fourth map. [Wave spawning](src/SpawnEnemy.cpp) · [Waypoint routing commit](https://github.com/Kirogheccode/tower-defend/commit/76f30cb5d91aab20eb0f5a52624ada01c1d2af91)
- **Debugging enemy sprite orientation.** Fixed enemies facing the wrong way after loading or reuse. The sprite’s horizontal scale controls which way the enemy faces. I saved and restored each enemy's sprite scale and reset it to its default when deactivating the enemy. [Bug fix commit](https://github.com/Kirogheccode/tower-defend/commit/e1b2f21cbeccd3fc43a829c15f8389297a0855ca)

## Build and run

Use Windows, Git, and Visual Studio 2022 with the **Desktop development with C++** workload, the MSVC v143 toolset, and a Windows SDK. The project uses C++20 and includes SFML 2.6.2 headers and libraries for the x64 build.

Open **Developer PowerShell for VS 2022**. From the directory where you want the checkout, run the following commands.

```powershell
git clone https://github.com/Kirogheccode/tower-defend.git
Set-Location tower-defend
msbuild .\tower_defend_project.sln /p:Configuration=Release /p:Platform=x64 /p:OutDir=x64\Release\
```

After the build succeeds, put the bundled OpenAL DLL next to the executable. Launch the game from the repository root so it can find its configuration, images, and sounds.

```powershell
Copy-Item .\openal32.dll .\x64\Release\openal32.dll
.\x64\Release\tower_defend_project.exe
```

For a manual smoke check, start a new game and choose a map. Open the tower selection menu with the button in the bottom-right corner, choose a tower, and click a marked placement spot. Check that the tower fires when an enemy enters range during the first wave.

## Architecture

`Game` coordinates input, simulation, and rendering. `EntityManager` groups game objects by tag. Towers, enemies, and projectiles share the `Entity` type and attach components for data such as position, health, and cooldown. The [architecture guide](docs/ARCHITECTURE.md) traces a frame, a tower attack, and a save.

## Known limitations

- Starting a new game clears the selected map's save. Loading a mid-wave save can restore the wrong spawn stage. See [local saves](docs/ARCHITECTURE.md#local-saves).
- The repository currently has no automated test suite.
