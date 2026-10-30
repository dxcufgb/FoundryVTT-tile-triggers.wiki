# Triggers

Each tile can have any number of triggers. Each trigger listens for one event:

| Event | Fires when |
| --- | --- |
| **Token enters tile** | a token reaches the tile. With **Stop movement on the tile** (on by default), a token that was dragged further stops on the first space inside the tile, whatever the drag. |
| Token leaves tile | a token leaves the tile |
| Token ends its move on tile | a token comes to rest on the tile |
| Combat turn starts / ends on tile | a combatant's turn starts or ends while its token stands on the tile |
| Player clicks tile | someone clicks the tile on the Tokens layer with one of their tokens within *Click range* (levers, chests, doors) |
| Manual / macro only | the ▶ button in the editor, or a macro |

On gridded scenes the token stops on a grid space. On gridless scenes it stops just inside the tile's edge.

## Options on every trigger

- **Applies to:** player characters only (default), all tokens, non-player tokens only, or specific actors.
- **Ignore hidden tokens:** GM-hidden tokens don't set it off.
- **Detection:** the token's centre must be on the tile, or any part of it.
- **Fires:** every time, once, or once per token. *Reset fired* re-arms it.
- **Chance %:** only fires sometimes.
- **Combat:** in and out of combat, only in combat, or only out of combat.

## The tile

The tile itself can be a **rectangle or an ellipse**, rotated or not, and hidden or visible. Hidden tiles still trigger.

A tile can also be marked **disarmed**, which stops all its automatic triggers; see [Disarming a Tile](Disarming-a-Tile).

## Next

Give the trigger [actions](Actions), or look at the [examples](Examples).
