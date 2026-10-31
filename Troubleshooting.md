# Troubleshooting

**Nothing happens when a trigger should fire.**
Actions run on the GM's client, so a GM must be logged in. Check that **Tile triggers active** is on in [Settings](Settings), that **Triggers on this tile are active** is ticked, and that the tile is not [disarmed](Disarming-a-Tile). Also check the trigger's options on [Triggers](Triggers): **Applies to**, **Ignore hidden tokens**, **Fires** (a "once" trigger needs *Reset fired*), **Chance %** and **Combat**.

**A round start or initiative count trigger doesn't fire.**
The combat must be started and be on the tile's scene: linked to it, or (unlinked encounters) with a combatant whose token is on it. With Tile Triggers 1.2.0 the combat had to be linked to the scene; update to 1.2.1. With **Only when a token is on the tile** on, a token that counts (**Applies to**, **Ignore hidden tokens**, **Detection**) must stand on the tile. Each fires once per round: stepping back and forward again doesn't fire it again. **Combat: only out of combat** never fires for these.

**My saving throw on a round start trigger does nothing.**
These triggers have no triggering token, so actions on **The triggering token** have nobody to act on. Use **All tokens on this tile**, or **Tokens in the random patch** after a random patch.

**Nobody sees the screen shake.**
Only people viewing the tile's scene see it, and only those with **Allow screen shake** on in [Settings](Settings). "The token's player(s)" is nobody on a round start trigger.

**A token I moved back with Ctrl+Z, or a pasted token, didn't set off the trap.**
Moves undone with Ctrl+Z, and pasted tokens, don't set off triggers.

**The Play animation action only shows a warning.**
It needs the [Sequencer](https://foundryvtt.com/packages/sequencer) module; without it the action warns and is skipped.

**A player's saving throw was rolled by the GM.**
If nobody answers the pop-up in time, or no owner is online, the GM's client rolls for them. How long players have is **Roll prompt timeout (seconds)** in [Settings](Settings) (60 by default, 10–300).

**Players don't see the Tile Triggers settings or the outlines.**
The settings are GM-only, except **Allow screen shake**, and only GMs ever see the outlines.

**A player can't fire a trigger from a macro.**
A player can only fire "Manual / macro only" triggers, with no token or a token of their own, and never forced. See [API](API).

**My custom action is skipped.**
A trigger with an unregistered action type skips that action. Register it on every client; see [Custom Actions](Custom-Actions#where-to-register).

Still stuck? [Open an issue](https://github.com/dxcufgb/FoundryVTT-tile-triggers/issues).
