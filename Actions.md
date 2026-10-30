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

## Scene

- **Show / hide things:** tokens, tiles, lights, sounds and drawings. Select them on the canvas and click *Add selected*.
- **Open / close / lock doors.**
- **Teleport** to a destination tile, on this scene or another one. Players' views are pulled along.
- **Change tile image** (an opened trapdoor, a pulled lever).
- **Pan camera** for the token's player(s), all players, everyone or only the GM.
- **Play animation** with Sequencer, e.g. JB2A files at the token or the tile. Needs the Sequencer module; without it the action warns and is skipped.

## Game, chat & media

- **Pause / unpause the game.**
- **Chat message.** Whisper to the GM, whisper to the token's player(s), or post publicly, as the narrator or the token.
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

Actions on tokens can target **the triggering token**, **all tokens on this tile**, or **picked tokens**.

## Your own actions

Other modules can add action types to the **Add action** list; see [Custom Actions](Custom-Actions).
