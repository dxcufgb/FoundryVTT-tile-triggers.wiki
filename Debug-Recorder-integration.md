# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional; without Dxcufgb's Debug Recorder nothing changes. While the GM records, Tile Triggers adds the following. It records only counts, true/false values and the module's own ids: no names, texts, paths, URLs or document ids. Action types that other modules register show as `custom`.

**Snapshot**

- `isGM`, `isActiveGM`, `activeGMPresent`
- `integrations`: `sequencer`, `canvasEffects`, `canvasEffectAction`
- `actionTypes`: the counts of `own` and `custom` types
- `scenesWithTriggers`
- `viewedScene`: `tiles`, `triggerTiles`, `disarmedTiles`, `inactiveTiles`, `triggers`, `enabledTriggers`, `firedTriggers`, `actions`, `byEvent`, `byFrequency`, `actionTypes`
- `editor`: `open`, `hasTile`, `dirty`, `onOtherScene`, `clipboardTriggers`
- `engine`: `inflight`, `pendingMoves`, `roundsSeen`, `runawayWatch`, `warnedNoGM`, `warnedNoSender`
- `errors`: counts and the last code, with the codes `movementAnalysis`, `reissuedMove`, `roundEvents`, `noActiveGM`, `runaway`, `unknownAction`, `actionFailed`, `rollQuery`, `canvasEffectSave`

**Breadcrumbs**

- **Triggers:** `trigger.evaluate`, `trigger.fire` (with the action types), `trigger.refused` (with a reason code)
- **Engine:** `movement.analyze`, `round.events`, `dispatch.noGM`, `engine.error`
- **Socket:** `socket.relay.send`, `socket.relay.receive`
- **Actions:** `action.run`, `action.skipped`, `check.result`, `check.fallback`
- **Tile and window:** `tile.disarm`, `app.render`, `app.save`, `app.manualFire`

**Reason codes**

- **Conditions:** `moduleOff`, `triggerOff`, `tileInactive`, `appliesTo`, `combat`, `noTokenOnTile`, `frequency`, `chance`, `roundSeen`, `outOfRange`
- **Refusals:** `noTile`, `noTrigger`, `badTokenId`, `tokenNotOnScene`, `badEvent`, `eventMismatch`, `gmOnlyEvent`, `noToken`, `notOwner`, `runaway`
