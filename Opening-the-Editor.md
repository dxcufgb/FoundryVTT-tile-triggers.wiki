# Opening the editor

Open the Tile Triggers window from the Tiles controls, the tile configuration or the Tile HUD. The Tiles controls also have the GM outline toggle:

- **Tiles controls → ⚡ Tile Triggers** in the left menu. Lists every tile on the scene (tiles with triggers first). Pick one, or select a tile on the canvas and click *Use selected tile*.
- **Tile configuration → Triggers tab** shows the tile's triggers and an *Open trigger editor* button.
- **Tile HUD** (right-click a tile) has a ⚡ button.
- **Tiles controls → outline toggle** draws an orange outline and label around every tile with triggers. Only GMs ever see them, so hidden tiles make perfect traps.

Changes are kept until you click **Save**.

## In the window

- The tile head has the tile's **Name**, its **Area** (rectangle or ellipse), **Triggers on this tile are active** and the **Disarmed** toggle.
- **Copy** copies all triggers of the tile; **Paste** adds them to another tile. A tile copied on the canvas keeps its triggers, with nothing marked as fired.
- **Reset fired** forgets which triggers on the tile have fired (for "once" triggers).
- Each trigger has a ▶ **Fire now** button: it uses the selected token and ignores the trigger's conditions. Triggers and actions can also be moved up or down, duplicated and deleted.

The outline toggle switches the same setting as **Show trigger outlines** in [Settings](Settings). Disarmed tiles look different in the outline and the tile list; see [Disarming a Tile](Disarming-a-Tile).

## Next

Add a [trigger](Triggers) to the tile, then give it [actions](Actions).
