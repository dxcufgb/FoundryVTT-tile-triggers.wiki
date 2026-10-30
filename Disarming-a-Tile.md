# Disarming a tile

When the party finds or disarms a trap, mark the tile **disarmed**. A disarmed tile fires none of its triggers automatically: no enter, leave, stop, combat turn or click triggers. Its "once" triggers keep their fired state. GM manual fires (the ▶ button, `api.fire`) still run, so a tile can carry its own GM buttons such as "T3 — disarmed" and "T3 — re-arm".

Disarmed is a separate state from **Triggers on this tile are active**, so the GM can always tell "this trap was dealt with" from "switched off". A tile that is both disarmed and inactive stays inactive when it is re-armed.

## Where to disarm or re-arm

- **Tile HUD:** the 🛡 button (only on tiles with triggers) disarms or re-arms the tile.
- **Tile Triggers window:** the **Disarmed** toggle in the tile head is saved immediately; it doesn't wait for Save. Disarmed tiles get a shield badge in the tile list.
- **Outline:** a disarmed tile is drawn with a dashed, muted green outline, and its label ends in "· disarmed".
- **Action:** **Disarm / arm tile** (`armTile`) disarms, arms or toggles this tile or another one, so a lever can disarm a trap elsewhere. With *Reset fired triggers when arming* (on by default), arming also re-arms the tile's "once" triggers. Arming from the HUD or the window keeps them spent.
- **API:** `api.isDisarmed(tile)` and `api.setDisarmed(tile, true | false, { resetFired })`. See [API](API).
- **Hook:** `Hooks.on("dxcufgbs-tile-triggers.disarm", (tile, disarmed) => …)` runs on every client whenever a tile is disarmed or re-armed, whatever did it.

Players never see whether a tile is disarmed.
