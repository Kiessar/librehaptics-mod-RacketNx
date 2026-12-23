# Racket: Nx EventTap — mapping (0.1.0-beta)

`mapping.json` (LHFX v1.1, 7 rules -> 7 effect tags) for **Racket: Nx** (`pc-RacketNx`, Steam appid 428080).

First-pass original design: each rule fires one LHFX effect on one hook (`on`, plus optional `when` condition and `cooldown_ms`/`mutex`). Edit in the LH Mapper / LH Editor; verify offline with `python -m lhmodengine validate mapping.json` and `python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run`.

## Rules

| # | event (`on`) | when | effect tag | effect name | bus | intensity | zone/fill | decay ms | cooldown ms | mutex |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `ComboCounter.BallHitRacket` | — | `RacketNxBallHitRacket` | Ball hit by racket | CRITICAL_IMPACT | `0.45` | Torso/`front` | 150 | 80 | — |
| 2 | `RacketHaptic.onRacketExplode` | — | `RacketNxRacketExplode` | Racket explode / charged hit | CRITICAL_IMPACT | `0.70` | Torso/`both` | 250 | 300 | — |
| 3 | `Ball.PlayWallHitSound` | — | `RacketNxWallHit` | Ball hits wall | UI_FEEDBACK | `0.30` | Torso/`front` | 120 | 60 | — |
| 4 | `ComboCounter.BallHitBonus` | — | `RacketNxBonusHit` | Bonus target hit | CRITICAL_IMPACT | `0.40` | Torso/`front` | 150 | 80 | — |
| 5 | `ComboCounter.BallHitPowerup` | — | `RacketNxPowerup` | Powerup target hit | UI_FEEDBACK | `0.35` | Torso/`front` | 150 | 80 | — |
| 6 | `ComboCounter.PlayerMissedHit` | — | `RacketNxMiss` | Missed hit | UI_FEEDBACK | `0.22` | Torso/`front` | 100 | 250 | — |
| 7 | `Ball.respawn(bool)` | — | `RacketNxBallRespawn` | Ball respawn | UI_FEEDBACK | `0.18` | Torso/`front` | 140 | 500 | — |

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks | bus | tags |
|---|---|---|---|
| `RacketNxBallHitRacket` | `ComboCounter.BallHitRacket` | CRITICAL_IMPACT | combat, ball |
| `RacketNxRacketExplode` | `RacketHaptic.onRacketExplode` | CRITICAL_IMPACT | impact |
| `RacketNxWallHit` | `Ball.PlayWallHitSound` | UI_FEEDBACK | ball |
| `RacketNxBonusHit` | `ComboCounter.BallHitBonus` | CRITICAL_IMPACT | score |
| `RacketNxPowerup` | `ComboCounter.BallHitPowerup` | UI_FEEDBACK | score |
| `RacketNxMiss` | `ComboCounter.PlayerMissedHit` | UI_FEEDBACK | miss |
| `RacketNxBallRespawn` | `Ball.respawn(bool)` | UI_FEEDBACK | ball |
