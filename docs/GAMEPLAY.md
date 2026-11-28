# How to play

Tower Defense is a desktop game for Windows. See the [build instructions](../README.md#build-and-run) to start the game, or watch the [team demo](https://youtu.be/_4MTalhDfI0).

## Start a game

1. Select **Play**, advance through the story, then choose **Choose Map**.
2. Select a map. The four maps are **Easy**, **Medium**, **Hard**, and **Extreme**.
3. Open the tower selection panel with the tower button in the lower-right corner. Choose a tower you can afford, then click a marked spot to place it.

![Map 1 with the tower selection panel open on the right, lives and coins on the upper left, and enemies on the path](images/tower-selection.png)

The HUD on the upper left shows your lives, coins, and current wave. The tower selection panel shows the available towers and their prices.

## Defend the base

- Towers fire automatically at enemies in range. Defeating enemies earns coins. An enemy that reaches the end of its path costs you one life.
- Click a placed tower to see its attack range and available upgrades. Select **Sell** to recover some coins and free the spot.
- Use the shoe icon to change the game speed and the gear icon for sound settings.
- Survive all three waves to win. The game ends in defeat when you run out of lives.

## Save and resume

During a game, open **Option** and select **Save**. Return to the play menu and choose **Load Game** to resume a map. Each map has one save slot. Choosing that map through **Choose Map** clears its previous save. Some mid-wave state can be lost on reload. See [local saves](ARCHITECTURE.md#local-saves) for details.

## Quick manual checks

| Try this | Expected result |
| --- | --- |
| Buy a tower and place it on a marked spot. Wait for an enemy to enter range. | Coins decrease and the tower fires automatically. |
| Select a placed tower and sell it. | The game refunds some coins and makes the position available again. |
| Play the fourth map and watch multiple enemies spawn. | Enemies can take different predefined paths. |
