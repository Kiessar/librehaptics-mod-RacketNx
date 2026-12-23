# Racket: Nx EventTap (clean-room LibreHaptics haptics)

Clean-room **0.1.0-beta** haptics mod for **Racket: Nx** (Steam appid 428080, Unity Mono).
Generated with EventForge from the game's own decompiled code (`dump.cs` -> extracted events -> hook
selection -> generated BepInEx plugin); 7 hooks, 7 LHFX rules,
7 effect tags, original first-pass mapping (no vendor code or assets).

Speaks the **LibreHaptics LH Native ABI** (64-byte `LH_EventPacket` over UDP 127.0.0.1:19800
+ Windows SHM ring; `SendSetActiveGame("pc-RacketNx")`); the release asset is the `LhNative` variant.
The LibreHaptics Player forwards the packets to the vest/haptics device.

## Install

- **LibreHaptics Player (MODS tab, catalogue):** install the release asset; it drops `RacketNxEventTap.dll` into
  `BepInEx/plugins`.
- **Manual:** copy `RacketNxEventTap.dll ` from the release zip into `<game>/BepInEx/plugins/`.
- **Requires** BepInEx 5.4.x x64 (Mono) installed in the game folder (the zip carries only the plugin DLL).

Config: `BepInEx/config/dev.chris.eventforge.racketnx.cfg` (transport host/port/ActiveGame, capture). Runtime mapping override:
`<game>/BepInEx/config/EventForge/RacketNxEventTap/mapping.json` (hot reload, no rebuild;
the same JSON is embedded in the DLL as `src/DefaultMapping.g.cs`).

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks (game events) | bus | intensity | fill/position | decay ms |
|---|---|---|---|---|---|
| `RacketNxBallHitRacket` | `ComboCounter.BallHitRacket` | CRITICAL_IMPACT | `0.45` | `front` | 150 |
| `RacketNxRacketExplode` | `RacketHaptic.onRacketExplode` | CRITICAL_IMPACT | `0.70` | `both` | 250 |
| `RacketNxWallHit` | `Ball.PlayWallHitSound` | UI_FEEDBACK | `0.30` | `front` | 120 |
| `RacketNxBonusHit` | `ComboCounter.BallHitBonus` | CRITICAL_IMPACT | `0.40` | `front` | 150 |
| `RacketNxPowerup` | `ComboCounter.BallHitPowerup` | UI_FEEDBACK | `0.35` | `front` | 150 |
| `RacketNxMiss` | `ComboCounter.PlayerMissedHit` | UI_FEEDBACK | `0.22` | `front` | 100 |
| `RacketNxBallRespawn` | `Ball.respawn(bool)` | UI_FEEDBACK | `0.18` | `front` | 140 |

## Mapping

`mapping.json` is the source of truth; table in `docs/MAPPING.md`, tuning state and open items in
`docs/TUNING.md`. Check offline:

    python -m lhmodengine validate mapping.json
    python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run

## Build

    export EVENTFORGE_GAME_DIR="<game install dir>"
    ./scripts/build_release.sh 0.1.0-beta        # builds src/ (LhNative) -> dist/RacketNxEventTap-0.1.0-beta.zip

`src/` is the generated plugin project (Plugin.cs, Defs.g.cs, Patches.g.cs, Runtime/); the mapping is
embedded with `python -m eventforge gen ... --default-mapping mapping.json`.

## Status

`0.1.0-beta`: built and installed offline, **playtest pending** (first in-game run = capture + tune).
`dev/` holds the extracted event list (`events.json`) and the extraction report.
