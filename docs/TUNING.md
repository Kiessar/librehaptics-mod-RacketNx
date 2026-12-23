# Racket: Nx EventTap — tuning state (0.1.0-beta)

## Status

- **Built and installed offline, not yet playtested.** No in-game capture exists yet, so every
  intensity/decay/cooldown number in `mapping.json` is a first-pass design value (own design, clean-room).
- First playtest run: start the LibreHaptics Player (LH Native, UDP 19800) and the game, play 2-3 min,
  then read `<game>/BepInEx/eventforge/*events.jsonl` / `BepInEx/LogOutput.log` to see which hooks fired.

## Target

- **Racket: Nx** Steam appid 428080, `RacketNx.exe`, folder `Racket`, Unity Mono,
  BepInEx 5.4.x x64, `RacketNxEventTap.dll`.
- Plugin guid `dev.chris.eventforge.racket_nx`, active game `pc-RacketNx`, variant `LhNative`.
- 7 hooks / 7 rules / 7 effect tags.

## Hooks (from `src/generation.json`)

| event id | category | score |
|---|---|---|
| `RacketHaptic.onRacketExplode` | impact | 0.88 |
| `Ball.respawn(bool)` | progression | 0.75 |
| `Ball.PlayWallHitSound` | damage | 0.74 |
| `ComboCounter.BallHitBonus` | damage | 0.66 |
| `ComboCounter.BallHitPowerup` | damage | 0.66 |
| `ComboCounter.BallHitRacket` | damage | 0.66 |
| `ComboCounter.PlayerMissedHit` | damage | 0.66 |

## Rebuild / re-tune

- Mapping only (no rebuild): edit `mapping.json` and copy it to
  `<game>/BepInEx/config/EventForge/RacketNxEventTap/mapping.json` (hot reload).
- Ship a changed default mapping: embed it (`eventforge gen ... --default-mapping mapping.json` or update
  `src/DefaultMapping.g.cs` + `src/mapping.default.json`), then
  `EVENTFORGE_GAME_DIR=<game dir> ./scripts/build_release.sh <version>`.
- A hook that never fires while the game clearly does the action is a wrong hook, not a tuning problem:
  pick another candidate from `dev/events.json` and regenerate.

## Open items

- First playtest capture: hook fire counts per rule, parameter ranges (`eventforge analyze`), then tune.
- Intensity ladder confirmed by vest feel; add `mutex`/`cooldown_ms` if sibling hooks double-fire.
