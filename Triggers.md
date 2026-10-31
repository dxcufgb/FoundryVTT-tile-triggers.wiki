# Triggers

Each tile can have any number of triggers. Each trigger listens for one event:

| Event | Fires when |
| --- | --- |
| **Token enters tile** | a token reaches the tile. With **Stop movement on the tile** (on by default), a token that was dragged further stops on the first space inside the tile, whatever the drag. |
| Token leaves tile | a token leaves the tile |
| Token ends its move on tile | a token comes to rest on the tile |
| Combat turn starts / ends on tile | a combatant's turn starts or ends while its token stands on the tile |
| Combat round starts | once at the start of every round of a combat on the tile's scene (linked or unlinked encounter), round 1 included, before the first turn |
| Initiative count | once per round, when combat passes the trigger's **Initiative count** (default 20) |
| Player clicks tile | someone clicks the tile on the Tokens layer with one of their tokens within *Click range* (levers, chests, doors) |
| Manual / macro only | the ▶ button in the editor, or a macro |

On gridded scenes the token stops on a grid space. On gridless scenes it stops just inside the tile's edge.

## Round start and initiative count

These two fire once per combat round for a combat on the tile's scene. The GM's client finds them, whichever scene the GM is looking at: the GM doesn't have to be on the scene.

They work in linked and unlinked encounters. A combat is on the tile's scene when it is linked to that scene, or, for an unlinked encounter (Foundry's default since v12), when one of its combatants' tokens is on that scene. An unlinked combat with combatants on two scenes fires each scene's round triggers once per round. Combatants without a token don't count for any scene. (Before 1.2.1 they only fired in a combat linked to the scene.)

- **Initiative count** follows the lair action rule: on a tie it goes after the combatants on that count. With the count at 20 it fires after the last combatant on 20 or higher and before the first one below 20. It also fires when nobody has exactly 20: before the first turn when everyone is below it, after the last turn when everyone is above it.
- Each fires at most once per round, and the chance is rolled once per round. Stepping back with *Previous turn* and forward again doesn't fire it a second time.
- No token sets them off. Actions on **The triggering token** get no token, so a new action on these triggers starts on **All tokens on this tile**. (Inside a saving throw's *On success* / *On failure* lists the triggering token is the token that rolled, as always.)
- **Only when a token is on the tile** (on by default): fire only while a token that counts stands on the tile. **Applies to**, **Ignore hidden tokens** and **Detection** decide which tokens count. Switch it off for an effect that happens every round anyway.
- **Fires: once per token** fires while a token it hasn't fired for yet is on the tile, and remembers every token that was on the tile when it fired.
- **Combat:** "Only out of combat" never fires for these.

## Options on every trigger

- **Applies to:** player characters only (default), all tokens, non-player tokens only, or specific actors.
- **Ignore hidden tokens:** GM-hidden tokens don't set it off.
- **Detection:** the token's centre must be on the tile, or any part of it.
- **Fires:** every time, once, or once per token. *Reset fired* re-arms it.
- **Chance %:** only fires sometimes.
- **Combat:** in and out of combat, only in combat, or only out of combat.
- **Initiative count** (initiative count triggers only) and **Only when a token is on the tile** (round start and initiative count triggers): see below.

## The tile

The tile itself can be a **rectangle or an ellipse**, rotated or not, and hidden or visible. Hidden tiles still trigger.

A tile can also be marked **disarmed**, which stops all its automatic triggers; see [Disarming a Tile](Disarming-a-Tile).

## Next

Give the trigger [actions](Actions), or look at the [examples](Examples).
