# Dxcufgb's Tile Triggers

Bind triggers to tiles. A pressure plate that stops the rogue in their tracks and asks for a Dexterity save, a hidden tile that reveals an ambush and pauses the game while whispering the GM, a lever that opens the portcullis, a portal that teleports the party to another scene. Draw a tile, add a trigger, add actions.

| | |
| --- | --- |
| **Foundry VTT** | v13 |
| **Game system** | system agnostic, with dnd5e support for saves, checks, skills, damage and conditions |
| **Tested with** | dnd5e 5.2.5 |
| **Recommended** | [Sequencer](https://foundryvtt.com/packages/sequencer) for the *Play animation* action; [Dxcufgb's Canvas Effects](https://github.com/dxcufgb/FoundryVTT-canvas-effects) for the *Show / hide canvas effect area* action |
| **Latest release** | [Releases](https://github.com/dxcufgb/FoundryVTT-tile-triggers/releases/latest) |

## Start here

1. [Installation](Installation): install from the manifest URL.
2. [Opening the Editor](Opening-the-Editor): the three ways into the Tile Triggers window, and the GM outlines.
3. [Triggers](Triggers): the events a tile listens for (movement, combat turns and rounds, initiative counts, clicks) and the options on every trigger.
4. [Actions](Actions): what a trigger does, from saving throws and pushes to teleports and screen shakes.
5. [Examples](Examples): a pressure plate, an ambush, a lever, a lair action and a collapsing ceiling.

## More

- [Disarming a Tile](Disarming-a-Tile): mark a trap as found or disarmed without switching it off.
- [Settings](Settings): the GM settings, and the screen shake switch every user has.
- [Notes](Notes): what players can see, and how movement and checks work.

## For module authors

The [API](API) page covers `game.modules.get("dxcufgbs-tile-triggers").api`, the hooks and the data on the tile. [Custom Actions](Custom-Actions) shows how to add your own action types.

## Help

Something not working? See [Troubleshooting](Troubleshooting) first, then [open an issue](https://github.com/dxcufgb/FoundryVTT-tile-triggers/issues).
