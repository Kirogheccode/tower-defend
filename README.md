# Tower Defense

Tower Defense is a Windows desktop game built with C++ and SFML. Place and upgrade towers, then defend your base against enemy waves across four maps.

[Watch the team's gameplay demo on YouTube](https://youtu.be/_4MTalhDfI0).

## Gameplay

- Place towers on marked spots, upgrade them as you earn coins, or sell them to free up a spot.
- Towers fire at enemies in range. Defeating enemies earns coins, while enemies that reach the end of a route cost you lives.
- Save and reload a partial game state, with one local save slot per map.

## Build and run

Use Windows, Git, and Visual Studio 2022 with the **Desktop development with C++** workload, the MSVC v143 toolset, and a Windows SDK. The project uses C++20 and includes SFML 2.6.2 headers and libraries for the x64 build.

Open **Developer PowerShell for VS 2022**. From the directory where you want the checkout, run these commands:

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

`Game` coordinates input, simulation, and rendering. `EntityManager` groups game objects by tag. Towers, enemies, and projectiles share the `Entity` type and attach components for data such as position, health, and cooldown. The [architecture guide](ARCHITECTURE.md) traces a frame, a tower attack, and a save.

## Team and contributions

We built this game as a team for an object-oriented programming course. I contributed as `Kirogheccode`.

- Refactored the gameplay code around [entities and reusable components](https://github.com/Kirogheccode/tower-defend/commit/2decbcdcfe9380109b7794e621fffb450c3ccb8e).
- Implemented [wave-based enemy spawning](https://github.com/Kirogheccode/tower-defend/commit/c37a4cf0a7386c8b26f98b1811eee8b57f8b4051), [multiple waypoint routes](https://github.com/Kirogheccode/tower-defend/commit/76f30cb5d91aab20eb0f5a52624ada01c1d2af91), and [enemy health bars](https://github.com/Kirogheccode/tower-defend/commit/7a81815b0db8edfb4e3f8485ecfe92327af5d1d6).

I wrote the code for my contributions myself, without AI assistance.

## Known limitations

- Starting a new game clears the selected map's save. Loading a mid-wave save can restore the wrong spawn stage. See [local saves](ARCHITECTURE.md#local-saves).
- The repository currently has no automated test suite.
