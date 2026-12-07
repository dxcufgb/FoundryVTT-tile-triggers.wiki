# Actions

Actions run in order on the GM's client (a GM must be logged in).

## Rolls & effects on tokens

- **Saving throw / check.** Saving throw, ability check, skill check or any roll formula against a DC. By default the token's player gets a **pop-up** with Disadvantage / Roll / Advantage buttons (its text is shown as plain text). If nobody answers in time, or no owner is online, the GM's client rolls for them. How long players have is the **Roll prompt timeout (seconds)** [setting](Settings). Optional extras:
  - damage on a failure, with half, none or full damage on a success
  - a condition on a failure
  - a GM summary whispered to chat
  - its own **On success** and **On failure** action lists, which can hold any actions, including more checks
- **Damage / healing.** A formula and a damage type, with healing types for healing. Roll once for everyone or separately per token.
- **Condition.** Add, remove or toggle a status effect.
- **Push token.** Moves tokens a number of spaces (1–20): away from this tile's centre, toward it, toward or away from a picked token, tile or note, away from the triggering token, or in a fixed compass direction. Tokens move along the grid one space at a time (on square grids diagonally too) and stop on the last free space before a wall or another token. The push is a normal move, so the tokens set off other tiles' *enters*, *leaves* and *ends its move* triggers on the way, and a pit tile with *Stop movement* catches them. Put it in a saving throw's *On failure* list with target **The triggering token** to push only those who failed. Walls are checked with Foundry's movement collision when the GM views the scene; on another scene the walls are checked as plain lines (one-way walls then block both ways).

## Scene

- **Show / hide things:** tokens, tiles, lights, sounds and drawings. Select them on the canvas and click *Add selected*.
- **Open / close / lock doors.**
- **Teleport** to a destination tile, on this scene or another one. Players' views are pulled along.
- **Change tile image** (an opened trapdoor, a pulled lever).
- **Pan camera** for the token's player(s), all players, everyone or only the GM.
- **Screen shake** for the same choice of people: low, medium, high or a strength in pixels, for 0.1–10 seconds. It shakes the map, not the windows, and puts the view back exactly where it was. Only people looking at the tile's scene see it, and anyone can switch it off for themselves with the **Allow screen shake** [setting](Settings).
- **Play animation (Sequencer)** with Sequencer, e.g. JB2A files at the token, the tile, or a **random patch in this tile**. Needs the Sequencer module; without it the action warns and is skipped.
  - A random patch has a size in spaces (4 × 4 by default). It is grid-aligned and lies wholly inside the tile's area, also on ellipses and rotated tiles. Later actions in the same list can target **Tokens in the random patch**: a saving throw, damage, a condition, a push. The patch is picked even without Sequencer or an effect file, so the action can also just pick a patch. If no patch of that size fits in the tile, a console warning says so and the patch is empty.
- **Show / hide canvas effect area** (only with [Dxcufgb's Canvas Effects](https://github.com/dxcufgb/FoundryVTT-canvas-effects) active): show, hide or toggle one of the effect areas on the tile's scene, picked by name (it is stored by its id, so renaming the area is fine). A deleted area or a disabled Canvas Effects module logs a console warning and the action is skipped.

## Game, chat & media

- **Pause / unpause the game.**
- **Chat message / whisper.** Whisper to the GM, whisper to the token's player(s), or post publicly, as the narrator or the token.
- **Play sound** for everyone, the players, the token's player(s) or only the GM.
- **Show journal** entry or page.
- **Draw from roll table.**
- **Run macro.** It gets `token`, `tokenDocument`, `actor`, `tile`, `trigger`, `triggerUser`, `event` and `args`.

## Flow

- **Wait** a number of seconds.
- **Enable / disable a trigger**, on this or another tile, or reset what it has fired for.
- **Disarm / arm tile**, this one or another one (see [Disarming a Tile](Disarming-a-Tile)).
- **Stop:** skip the remaining actions.

## Placeholders in messages

Messages can use `{token}` `{actor}` `{player}` `{user}` `{tile}` `{trigger}` `{scene}` (`{user}` is whoever set the trigger off). After a roll, `{total}` `{dc}` and `{result}` are also available.

## Targets

Actions on tokens can target **the triggering token**, **all tokens on this tile**, **picked tokens**, or **tokens in the random patch** (the patch an earlier *Play animation* action in the same list picked; none when there is no patch). Round start and initiative count triggers have no triggering token; see [Triggers](Triggers#round-start-and-initiative-count).

## Your own actions

Other modules can add action types to the **Add action** list; see [Custom Actions](Custom-Actions).
