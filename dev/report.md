# EventForge extraction report - racket-nx

source: dump/racket-nx\dump.cs
generated: 2026-12-19T09:43:37 by eventforge 0.1.0

types: 1025   methods: 6926   candidates: 587   kept: 587

## Categories

| category | events | best |
|---|---|---|
| progression | 190 | TargetManager.CompleteCurrentWave (0.93) |
| ui | 113 | ControllerButtons.handleMenuButtonClick (0.98) |
| damage | 92 | Target.onActualDealDamage (0.99) |
| impact | 68 | Ball.OnCollisionEnter (0.94) |
| item | 45 | AudioManager.CollectSoundEffectsByReflection (0.69) |
| death | 25 | SplashDamagePellet.Kill (0.75) |
| signal | 24 | I2.Loc.CustomLocalizeCallback._OnLocalize (0.45) |
| status | 17 | IceCandidate.OnRxStunRequest (0.74) |
| movement | 8 | Arena.OnDashHidden (0.78) |
| combat | 5 | LevelEditorManager.ReloadHard (0.64) |

## Player candidates

- none found (declare the player type by hand in events.json -> "player")

## Top 60 events overall

| score | id | category | signature |
|---|---|---|---|
| 0.99 | `Target.onActualDealDamage` | damage | `public virtual void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.99 | `TargetBonus.onActualDealDamage` | damage | `public override void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.99 | `TargetBoosterSwitch.onActualDealDamage` | damage | `public override void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.99 | `TargetDowner.onActualDealDamage` | damage | `public override void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.99 | `TargetMain.onActualDealDamage` | damage | `public override void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.99 | `TargetMainHealing.onActualDealDamage` | damage | `public override void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.98 | `ControllerButtons.handleMenuButtonClick` | ui | `public void handleMenuButtonClick(ControllerButtons.OnMenuButtonClick onMenuButtonClickHandler)` |
| 0.98 | `OptionsUI.onClickBackToMainMenu` | ui | `public void onClickBackToMainMenu()` |
| 0.94 | `Ball.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `Ball.OnCollisionStay` | impact | `private void OnCollisionStay(UnityEngine.Collision collision)` |
| 0.94 | `FloaterBehaviour.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `FloaterBehaviour.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `PullRail.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision col)` |
| 0.94 | `PullRail.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider col)` |
| 0.94 | `RacketRigidBody.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `RacketRigidBody.OnCollisionExit` | impact | `private void OnCollisionExit(UnityEngine.Collision collision)` |
| 0.94 | `RacketRigidBody.OnCollisionStay` | impact | `private void OnCollisionStay(UnityEngine.Collision collision)` |
| 0.94 | `RacketTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `RacketTrigger.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `SplashDamagePellet.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision col)` |
| 0.93 | `TargetManager.CompleteCurrentWave` | progression | `public void CompleteCurrentWave()` |
| 0.92 | `StatsManager.countDamage` | damage | `public void countDamage(bool me, int damage)` |
| 0.92 | `Arena.handleMenuButtonClick` | ui | `protected void handleMenuButtonClick()` |
| 0.91 | `Target.onPreDealDamage` | damage | `public virtual void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.91 | `TargetBonus.onPreDealDamage` | damage | `public override void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.91 | `TargetBoosterSwitch.onPreDealDamage` | damage | `public override void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.91 | `TargetDowner.onPreDealDamage` | damage | `public override void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.91 | `TargetMain.onPreDealDamage` | damage | `public override void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.91 | `TargetMainHealing.onPreDealDamage` | damage | `public override void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.90 | `ControllerButtons.unhandleMenuButtonClick` | ui | `public void unhandleMenuButtonClick(ControllerButtons.OnMenuButtonClick onMenuButtonClickHandler)` |
| 0.88 | `RacketHaptic.onBallCollision` | impact | `public void onBallCollision(Ball.BallCollision collisionInfo)` |
| 0.88 | `RacketHaptic.onRacketExplode` | impact | `public void onRacketExplode()` |
| 0.88 | `ShowNumBricksLeft.onExplode` | impact | `public void onExplode()` |
| 0.88 | `BrickGlow.MakeCurrentGlowNotDealAnyDamage` | damage | `public void MakeCurrentGlowNotDealAnyDamage()` |
| 0.85 | `NativePlatform.UnlockAchievement` | progression | `public virtual void UnlockAchievement(Achievement achievement, System.Action<string> callback)` |
| 0.85 | `StatsManager.countWaveComplete` | progression | `public void countWaveComplete()` |
| 0.85 | `WaveSet.WaveComplete` | progression | `public void WaveComplete()` |
| 0.85 | `SnakeCharmerAchievement.OnActualDealDamage` | damage | `private void OnActualDealDamage(ShotInfo shot, SyncHexHits.HexHitInfo hitInfo)` |
| 0.85 | `SnakeWhispererAchievement.OnActualDealDamage` | damage | `private void OnActualDealDamage(ShotInfo shot, SyncHexHits.HexHitInfo hitInfo)` |
| 0.84 | `Arena.unhandleMenuButtonClick` | ui | `protected void unhandleMenuButtonClick()` |
| 0.83 | `Target.OnExpectedDamageReportedFromRemotePlayer` | damage | `public virtual void OnExpectedDamageReportedFromRemotePlayer(int remoteExpectedDamage, OneHumus.Data.IntVector2 hexCoords)` |
| 0.83 | `Target.onDamage` | damage | `public void onDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.82 | `Brick.onBallCollision` | impact | `private void onBallCollision(Ball.BallCollision collisionInfo)` |
| 0.82 | `BrickGlow.PlayDamageSFXAndUpdateCombos` | damage | `private void PlayDamageSFXAndUpdateCombos(float pitchBoost)` |
| 0.82 | `RacketRigidBody.HandleCollision` | impact | `private void HandleCollision(UnityEngine.Collision collision)` |
| 0.82 | `ThirdPersonCamera.onRoomExplode` | impact | `private void onRoomExplode()` |
| 0.80 | `NukeSurface.explode` | impact | `public void explode()` |
| 0.80 | `SteamNativePlatform.UnlockAchievement` | progression | `public override void UnlockAchievement(Achievement achievement, System.Action<string> callback)` |
| 0.79 | `CinematicCamera.onScore` | progression | `private void onScore(int score, Player p)` |
| 0.78 | `Arena.OnDashHidden` | movement | `public void OnDashHidden(float pauseTime)` |
| 0.78 | `Arena.OnDashShown` | movement | `public void OnDashShown()` |
| 0.78 | `Arena.onMenuButtonClicked` | ui | `public void onMenuButtonClicked()` |
| 0.78 | `ControllerButtons.handlePadClick` | ui | `public void handlePadClick(ControllerButtons.OnPadClick onPadClickHandler)` |
| 0.78 | `GameOverAchievementsUnlockedButton.OnClick` | ui | `public void OnClick()` |
| 0.78 | `GameOverSinglePlayerUI.onBackToMainMenuClicked` | ui | `public virtual void onBackToMainMenuClicked()` |
| 0.78 | `HowToPlayUI.onClickNext` | ui | `public void onClickNext()` |
| 0.78 | `MainMenu.OnClickArcade` | ui | `public void OnClickArcade(MainMenuItem mainMenuItem)` |
| 0.78 | `MainMenu.OnClickHowToPlay` | ui | `public void OnClickHowToPlay()` |
| 0.78 | `MainMenu.OnClickMiniProfile` | ui | `public void OnClickMiniProfile()` |
| 0.78 | `MainMenu.OnClickMultiplayer` | ui | `public void OnClickMultiplayer(MainMenuItem mainMenuItem)` |

## combat (5)

| score | id | signature |
|---|---|---|
| 0.64 | `LevelEditorManager.ReloadHard` | `private void ReloadHard()` |
| 0.64 | `LevelEditorManager.ReloadHextrusions` | `private void ReloadHextrusions()` |
| 0.64 | `LevelEditorManager.ReloadTargets` | `private void ReloadTargets()` |
| 0.64 | `LevelEditorManager.ShootBrushRay` | `private void ShootBrushRay(UnityEngine.Ray ray, out UnityEngine.RaycastHit hit)` |
| 0.56 | `Announcer.TestCoopOnFire` | `private void TestCoopOnFire(ShotInfo finalizedShot)` |

## damage (92)

| score | id | signature |
|---|---|---|
| 0.99 | `Target.onActualDealDamage` | `public virtual void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.99 | `TargetBonus.onActualDealDamage` | `public override void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.99 | `TargetBoosterSwitch.onActualDealDamage` | `public override void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.99 | `TargetDowner.onActualDealDamage` | `public override void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.99 | `TargetMain.onActualDealDamage` | `public override void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.99 | `TargetMainHealing.onActualDealDamage` | `public override void onActualDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo, int score, float timeBonus)` |
| 0.92 | `StatsManager.countDamage` | `public void countDamage(bool me, int damage)` |
| 0.91 | `Target.onPreDealDamage` | `public virtual void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.91 | `TargetBonus.onPreDealDamage` | `public override void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.91 | `TargetBoosterSwitch.onPreDealDamage` | `public override void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.91 | `TargetDowner.onPreDealDamage` | `public override void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.91 | `TargetMain.onPreDealDamage` | `public override void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.91 | `TargetMainHealing.onPreDealDamage` | `public override void onPreDealDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.88 | `BrickGlow.MakeCurrentGlowNotDealAnyDamage` | `public void MakeCurrentGlowNotDealAnyDamage()` |
| 0.85 | `SnakeCharmerAchievement.OnActualDealDamage` | `private void OnActualDealDamage(ShotInfo shot, SyncHexHits.HexHitInfo hitInfo)` |
| 0.85 | `SnakeWhispererAchievement.OnActualDealDamage` | `private void OnActualDealDamage(ShotInfo shot, SyncHexHits.HexHitInfo hitInfo)` |
| 0.83 | `Target.OnExpectedDamageReportedFromRemotePlayer` | `public virtual void OnExpectedDamageReportedFromRemotePlayer(int remoteExpectedDamage, OneHumus.Data.IntVector2 hexCoords)` |
| 0.83 | `Target.onDamage` | `public void onDamage(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.82 | `BrickGlow.PlayDamageSFXAndUpdateCombos` | `private void PlayDamageSFXAndUpdateCombos(float pitchBoost)` |
| 0.78 | `Target.canTakeDamage` | `public virtual bool canTakeDamage()` |
| 0.75 | `ShotInfo.IncrementDamageDealt` | `public void IncrementDamageDealt(bool preDealDamage)` |
| 0.75 | `TargetMainHealing.RemoteHealingDamageReported` | `public void RemoteHealingDamageReported(int newDamageCount)` |
| 0.74 | `Ball.PlayWallHitSound` | `public void PlayWallHitSound(bool bSendToRemote)` |
| 0.74 | `Ball.doHitByRacketStuff` | `public void doHitByRacketStuff(Player hittingPlayer, bool foreHandShot, System.Nullable<UnityEngine.Vector3> normalizedVelocityOverride)` |
| 0.74 | `BasePowerup.onHitFromNetwork` | `public virtual void onHitFromNetwork(SyncGameEvents.FloaterHitEvent floaterHitEvent)` |
| 0.74 | `Floater.onHit` | `public void onHit(UnityEngine.Vector3 hitPos, Ball ball)` |
| 0.74 | `Floater.onHitFromNetwork` | `public void onHitFromNetwork(SyncGameEvents.FloaterHitEvent floaterHitEvent)` |
| 0.74 | `Floaters.onRxFloaterHitEvent` | `public void onRxFloaterHitEvent(SyncGameEvents.FloaterHitEvent floaterHitEvent)` |
| 0.69 | `Ripple.consumeDamage` | `private void consumeDamage()` |
| 0.69 | `Item_Anchored.PlayHitFX(Vector3,Vector3)` | `public void PlayHitFX(UnityEngine.Vector3 pos, UnityEngine.Vector3 normalizedVelocity)` |
| 0.69 | `Target.onHit` | `public virtual void onHit(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.69 | `Target.playHitSound` | `public virtual void playHitSound(HexTile tile, float volumeMultiplier, float pitchBoost)` |
| 0.69 | `TargetBonus.playHitSound` | `public override void playHitSound(HexTile tile, float volumeMultiplier, float pitchBoost)` |
| 0.69 | `TargetBoosterSwitch.playHitSound` | `public override void playHitSound(HexTile tile, float volumeMultiplier, float pitchBoost)` |
| 0.69 | `TargetDowner.playHitSound` | `public override void playHitSound(HexTile tile, float volumeMultiplier, float pitchBoost)` |
| 0.69 | `TargetMain.playHitSound` | `public override void playHitSound(HexTile tile, float volumeMultiplier, float pitchBoost)` |
| 0.69 | `TargetSlider.onHit` | `public override void onHit(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.68 | `BallCounter.onTargetHit` | `private void onTargetHit(Target target)` |
| 0.68 | `FireTrail.OnBallHitRacket` | `private void OnBallHitRacket(ShotInfo shotInfo, UnityEngine.Vector3 _)` |
| 0.68 | `FloaterBehaviour.onHit` | `protected virtual void onHit(UnityEngine.Vector3 hitPos, Ball ball)` |
| 0.68 | `RacketRigidBody.PlayHitSound` | `private void PlayHitSound(UnityEngine.Collision collision)` |
| 0.68 | `ThirdPersonCamera.onBallHitRacket` | `private void onBallHitRacket(ShotInfo shotInfo, UnityEngine.Vector3 normalizedVelocity)` |
| 0.68 | `TutorialSequence.onBallHitRacket` | `private void onBallHitRacket(ShotInfo shot, UnityEngine.Vector3 _)` |
| 0.66 | `Ball.TakeOwnership_Multiplayer` | `public void TakeOwnership_Multiplayer()` |
| 0.66 | `ComboCounter.BallHitBogus` | `public void BallHitBogus()` |
| 0.66 | `ComboCounter.BallHitBonus` | `public void BallHitBonus()` |
| 0.66 | `ComboCounter.BallHitEmpty` | `public void BallHitEmpty()` |
| 0.66 | `ComboCounter.BallHitPowerup` | `public void BallHitPowerup()` |
| 0.66 | `ComboCounter.BallHitRacket` | `public void BallHitRacket()` |
| 0.66 | `ComboCounter.BallHitTarget` | `public void BallHitTarget()` |
| 0.66 | `ComboCounter.KeepStreakGoing_WithoutPreviousBrickHit` | `public void KeepStreakGoing_WithoutPreviousBrickHit()` |
| 0.66 | `ComboCounter.PlayerMissedHit` | `public void PlayerMissedHit()` |
| 0.66 | `RacketAnimator.BallHit` | `public void BallHit(UnityEngine.Vector3 pos, UnityEngine.Vector3 norm, float strength)` |
| 0.66 | `RacketSling.BallHitRacket` | `public void BallHitRacket(Ball ball)` |
| 0.66 | `StatsManager.updateMaxHitStreak` | `public void updateMaxHitStreak(bool me, int hitStreak)` |
| 0.65 | `PowerupWreckingBall.extraDamage` | `public static byte extraDamage(Player p)` |
| 0.64 | `PowerupIceBreaker.OnHit` | `public static void OnHit(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.63 | `BackhandAthleteAchievement.OnBallHitRacket` | `private void OnBallHitRacket(ShotInfo shot, UnityEngine.Vector3 _)` |
| 0.63 | `BallSlingerAchievement.OnBallHitRacket` | `private void OnBallHitRacket(ShotInfo s, UnityEngine.Vector3 _)` |
| 0.63 | `DamageCounter.onTargetHit` | `private void onTargetHit(Target target)` |
| ... | 32 more | |

## death (25)

| score | id | signature |
|---|---|---|
| 0.75 | `SplashDamagePellet.Kill` | `public void Kill()` |
| 0.70 | `MEC.Timing.KillCoroutinesOnInstance()` | `public int KillCoroutinesOnInstance()` |
| 0.70 | `MEC.Timing.KillCoroutinesOnInstance(CoroutineHandle)` | `public int KillCoroutinesOnInstance(MEC.CoroutineHandle handle)` |
| 0.70 | `MEC.Timing.KillCoroutinesOnInstance(string)` | `public int KillCoroutinesOnInstance(string tag)` |
| 0.70 | `Target.ReportTargetIsDead` | `public void ReportTargetIsDead()` |
| 0.70 | `RelayManualTest.OnDestroyClicked` | `public void OnDestroyClicked()` |
| 0.65 | `MEC.Timing.KillCoroutines()` | `public static int KillCoroutines()` |
| 0.65 | `MEC.Timing.KillCoroutines(CoroutineHandle)` | `public static int KillCoroutines(MEC.CoroutineHandle handle)` |
| 0.65 | `MEC.Timing.KillCoroutines(string)` | `public static int KillCoroutines(string tag)` |
| 0.62 | `Multiplayer.Tests.LobbyistTestsPool.DestroyClient` | `public void DestroyClient(Lobbyist.LobbyistClient client)` |
| 0.57 | `MEC.Timing.Destroy(Object)` | `public static void Destroy(UnityEngine.Object obj)` |
| 0.57 | `MEC.Timing.Destroy(Object,float)` | `public static void Destroy(UnityEngine.Object obj, float f)` |
| 0.57 | `MEC.Timing.DestroyImmediate(Object)` | `public static void DestroyImmediate(UnityEngine.Object obj)` |
| 0.57 | `MEC.Timing.DestroyImmediate(Object,bool)` | `public static void DestroyImmediate(UnityEngine.Object obj, bool b)` |
| 0.57 | `MEC.Timing.DestroyObject(Object)` | `public static void DestroyObject(UnityEngine.Object obj)` |
| 0.57 | `MEC.Timing.DestroyObject(Object,float)` | `public static void DestroyObject(UnityEngine.Object obj, float f)` |
| 0.57 | `Shield.Destroy` | `public void Destroy()` |
| 0.57 | `Target.destroy` | `public void destroy()` |
| 0.57 | `UVMapEdge.destroy` | `public void destroy()` |
| 0.56 | `OptionsUI.destroyButtons` | `private void destroyButtons()` |
| 0.56 | `RelayManualTest.DestroyClient` | `private void DestroyClient()` |
| 0.56 | `RelayManualTest.DestroyHost` | `private void DestroyHost()` |
| 0.52 | `POpusCodec.Wrapper.opus_decoder_destroy` | `public static void opus_decoder_destroy(System.IntPtr st)` |
| 0.52 | `POpusCodec.Wrapper.opus_encoder_destroy` | `public static void opus_encoder_destroy(System.IntPtr st)` |
| 0.51 | `Multiplayer.Tests.LobbyistTest.DestroyClient` | `protected void DestroyClient(int i)` |

## impact (68)

| score | id | signature |
|---|---|---|
| 0.94 | `Ball.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `Ball.OnCollisionStay` | `private void OnCollisionStay(UnityEngine.Collision collision)` |
| 0.94 | `FloaterBehaviour.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `FloaterBehaviour.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `PullRail.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision col)` |
| 0.94 | `PullRail.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider col)` |
| 0.94 | `RacketRigidBody.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `RacketRigidBody.OnCollisionExit` | `private void OnCollisionExit(UnityEngine.Collision collision)` |
| 0.94 | `RacketRigidBody.OnCollisionStay` | `private void OnCollisionStay(UnityEngine.Collision collision)` |
| 0.94 | `RacketTrigger.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `RacketTrigger.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `SplashDamagePellet.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision col)` |
| 0.88 | `RacketHaptic.onBallCollision` | `public void onBallCollision(Ball.BallCollision collisionInfo)` |
| 0.88 | `RacketHaptic.onRacketExplode` | `public void onRacketExplode()` |
| 0.88 | `ShowNumBricksLeft.onExplode` | `public void onExplode()` |
| 0.82 | `Brick.onBallCollision` | `private void onBallCollision(Ball.BallCollision collisionInfo)` |
| 0.82 | `RacketRigidBody.HandleCollision` | `private void HandleCollision(UnityEngine.Collision collision)` |
| 0.82 | `ThirdPersonCamera.onRoomExplode` | `private void onRoomExplode()` |
| 0.80 | `NukeSurface.explode` | `public void explode()` |
| 0.78 | `PowerupIceBreaker.OnRemoteExplode` | `public static void OnRemoteExplode(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.77 | `Ball.handleCollideWithSideWall` | `private bool handleCollideWithSideWall(UnityEngine.Vector3 pos, bool directHit)` |
| 0.75 | `FloaterExplosion.createExplosion` | `public static void createExplosion(Floater floater, UnityEngine.Vector3 hitPos, UnityEngine.Vector3 hitVelocity)` |
| 0.74 | `Ball.DelayCollision` | `private void DelayCollision(float minDist, float maxRadius, float timeDelay)` |
| 0.74 | `Ball.StopDelayedCollision` | `private void StopDelayedCollision()` |
| 0.74 | `Ball.broadcastCollision` | `private void broadcastCollision()` |
| 0.74 | `Ball.initCollisionData(Brick,Vector3)` | `private void initCollisionData(Brick brick, UnityEngine.Vector3 point)` |
| 0.74 | `Ball.initCollisionData(Collision)` | `private void initCollisionData(UnityEngine.Collision collision)` |
| 0.74 | `Ball.initCollisionData(RaycastHit,Brick,Collider,bool)` | `private void initCollisionData(UnityEngine.RaycastHit hit, Brick brick, UnityEngine.Collider collider, bool obtainSideWall)` |
| 0.74 | `Ball.racketCollisionData` | `private void racketCollisionData(UnityEngine.RaycastHit hitInfo)` |
| 0.74 | `FloaterExplosion.explode` | `private void explode(UnityEngine.Vector3 hitPos, UnityEngine.Vector3 hitVelocity, Floater floater)` |
| 0.69 | `Ball.UpdateImpactFactor` | `private void UpdateImpactFactor()` |
| 0.69 | `Ball.calcImpactVelocity` | `private void calcImpactVelocity()` |
| 0.69 | `Ball.newRacketBallImpactStuff` | `private void newRacketBallImpactStuff(UnityEngine.Vector3 racketForward, bool foreHandShot)` |
| 0.69 | `Ball.startImpactFadeOut` | `private void startImpactFadeOut(float overrideImpactFactor)` |
| 0.68 | `Area.TriggerBack` | `public void TriggerBack()` |
| 0.68 | `PortalVortex.enter` | `public void enter(UnityEngine.Vector3 hitPos, float duration)` |
| 0.68 | `PortalVortex.exit` | `public void exit(UnityEngine.Vector3 hitPos, float duration)` |
| 0.66 | `Ball.blastHitToNeighbor` | `private void blastHitToNeighbor(HexTrudeManager.Arc arc)` |
| 0.65 | `ReturnBallToPlayer.ForceReturnOnNextBounce` | `public static void ForceReturnOnNextBounce()` |
| 0.64 | `Ball.bounceBack` | `private void bounceBack(bool bCollisionStay)` |
| 0.64 | `Ball.bounceFromPlane` | `private void bounceFromPlane(UnityEngine.Vector3 PlaneNormal, UnityEngine.Vector3 PlanePoint, float fBounciness, UnityEngine.Vector3 PlaneVelocity)` |
| 0.64 | `Ball.postBounceResponse_Static` | `private void postBounceResponse_Static()` |
| 0.64 | `Glicko.CalcImpact` | `private float CalcImpact(float ratingDeviation)` |
| 0.64 | `PowerupIceBreaker.Explode` | `private static void Explode(Brick brick, ShotInfo shot)` |
| 0.64 | `MainMenuItem.onPointerEnter` | `public void onPointerEnter()` |
| 0.64 | `MainMenuItem.onPointerExit` | `public void onPointerExit()` |
| 0.62 | `LevelEditorManager.OnTriggerClicked` | `private void OnTriggerClicked()` |
| 0.62 | `LevelEditorManager.OnTriggerReleased` | `private void OnTriggerReleased()` |
| 0.62 | `UIgak.UiController.onTriggerClicked` | `private void onTriggerClicked()` |
| 0.62 | `UIgak.UiController.onTriggerUnclicked` | `private void onTriggerUnclicked()` |
| 0.59 | `EditorUtilityUI.OnExitButtonClicked` | `public void OnExitButtonClicked()` |
| 0.59 | `FindFriendUI.onEnterPINClicked` | `public void onEnterPINClicked()` |
| 0.58 | `LevelEditorManager.OnPointerEnterBrick` | `private void OnPointerEnterBrick()` |
| 0.58 | `UIgak.UiController.onTouchableEnter` | `private void onTouchableEnter()` |
| 0.58 | `UIgak.UiController.onTouchableExit` | `private void onTouchableExit()` |
| 0.56 | `Ball.enterPullRail` | `public void enterPullRail(PullRail p)` |
| 0.56 | `PullRail.EnterGutter` | `public void EnterGutter(Ball ball, bool opponentGutter)` |
| 0.54 | `Ball.contactResponse_PushAway` | `private void contactResponse_PushAway()` |
| 0.54 | `Ball.push` | `private void push(UnityEngine.Vector3 dir)` |
| 0.51 | `PullRail.EnterClosestGutter` | `public static void EnterClosestGutter(Ball ball)` |
| ... | 8 more | |

## item (45)

| score | id | signature |
|---|---|---|
| 0.69 | `AudioManager.CollectSoundEffectsByReflection` | `private void CollectSoundEffectsByReflection(object obj, System.Collections.Generic.List<AudioManager.SoundEffect> list)` |
| 0.65 | `Lobbyist.BytesQueue.Consume` | `public void Consume(int numBytesConsumed)` |
| 0.63 | `EditorUtilityUI.OnBrushItemSelected` | `public void OnBrushItemSelected(UIgak.SelectableTouchItem item)` |
| 0.62 | `UIgak.SelectableTouchItemGroup.onItemSelected` | `private void onItemSelected(UIgak.SelectableTouchItem selectedItem)` |
| 0.60 | `Announcer.ItemUnlocked` | `public void ItemUnlocked()` |
| 0.60 | `PlayerProfile.Debug_EditItem` | `public void Debug_EditItem(PlayerProfileData.Summary.ItemStatus itemStat)` |
| 0.60 | `PlayerProfile.Debug_ResetItem` | `public void Debug_ResetItem(string itemID)` |
| 0.60 | `RTT.refreshItem(int)` | `public void refreshItem(int itemCode)` |
| 0.60 | `RTT.refreshItem(string)` | `public void refreshItem(string itemName)` |
| 0.60 | `ItemsDefs.EquipAvatarItems` | `public static void EquipAvatarItems()` |
| 0.60 | `ItemsDefs.EquipOpponentAvatarItems` | `public static void EquipOpponentAvatarItems()` |
| 0.60 | `SyncHexHits.ReportHeal` | `public static bool ReportHeal(TargetMainHealing healingTarget)` |
| 0.55 | `CustomizationItemUI.InitializeItem` | `public override void InitializeItem(ItemsDefs.ItemDefinition item)` |
| 0.55 | `NativePlatform.IsItemPurchased` | `public bool IsItemPurchased(ref string id)` |
| 0.55 | `NativePlatform.ValidatePurchasableItemStatus` | `public bool ValidatePurchasableItemStatus()` |
| 0.55 | `SelectableWaveSetItem.InitializeItem` | `public override void InitializeItem(WaveSetData data)` |
| 0.55 | `UI.TrackList.SelectableTrackItem.InitializeItem` | `public override void InitializeItem(MusicManager.Track track)` |
| 0.55 | `UIgak.SelectableDynamicTouchItem.InitializeItem` | `public override void InitializeItem(object _)` |
| 0.55 | `WaveListItemUI.InitializeItem` | `public override void InitializeItem(WaveHandcrafted wave)` |
| 0.54 | `ItemsInfoPanel.ShowDefaultItem` | `private void ShowDefaultItem(ItemsDefs.ItemDefinition def)` |
| 0.54 | `NativePlatform.PurchaseItem` | `protected virtual void PurchaseItem(string itemId, System.Action onComplete, System.Action<string> onError)` |
| 0.50 | `AvatarSettings.FindItemDef` | `public AvatarSettings.ItemDefinition FindItemDef(string id)` |
| 0.50 | `ItemsDefs.ValidateDefaultItem` | `public static void ValidateDefaultItem(ItemsDefs.ItemSlot s, ItemsDefs.ItemDefinition[] slotItems)` |
| 0.49 | `CustomizationItemUI.DequippeItem` | `private void DequippeItem()` |
| 0.49 | `CustomizationItemUI.EquippeItem` | `private void EquippeItem()` |
| 0.49 | `CustomizationItemUI.ItemSelected` | `private void ItemSelected()` |
| 0.49 | `CustomizationItemUI.ReSelectItem` | `private void ReSelectItem()` |
| 0.49 | `CustomizationItemUI.ToggleMustBeEquippedItem` | `private void ToggleMustBeEquippedItem(ItemsDefs.ItemDefinition item)` |
| 0.49 | `CustomizationItemUI.ToggleSupportItem` | `private void ToggleSupportItem(ItemsDefs.ItemDefinition item)` |
| 0.49 | `EditorUtilityUI.ReValidateSelectedItem` | `private void ReValidateSelectedItem()` |
| 0.49 | `EditorUtilityUI.ScrollToItem` | `private void ScrollToItem(WaveListItemUI item)` |
| 0.44 | `BackhandAthleteAchievement.DeserializeItem` | `protected override string DeserializeItem(string item)` |
| 0.44 | `BackhandAthleteAchievement.SerializeItem` | `protected override string SerializeItem(string item)` |
| 0.44 | `CustomizationItemsShelf.ItemHighlight` | `private static void ItemHighlight(CustomizationItemUI item)` |
| 0.44 | `CustomizationItemsShelf.ItemUnHighlight` | `private static void ItemUnHighlight(CustomizationItemUI item)` |
| 0.44 | `GalacticChildAchievement.DeserializeItem` | `protected override GalacticChildAchievement.GameMode DeserializeItem(string item)` |
| 0.44 | `GalacticChildAchievement.SerializeItem` | `protected override string SerializeItem(GalacticChildAchievement.GameMode item)` |
| 0.44 | `ItemsDefs.ValidateItem` | `private static void ValidateItem(ItemsDefs.ItemDefinition item)` |
| 0.44 | `OldTimerAchievement.DeserializeItem` | `protected override string DeserializeItem(string item)` |
| 0.44 | `OldTimerAchievement.SerializeItem` | `protected override string SerializeItem(string item)` |
| 0.44 | `PlayerProfileSync.ValidateOnlyOneEqupedItemPreSlot` | `private static void ValidateOnlyOneEqupedItemPreSlot(System.Collections.Generic.Dictionary<string, PlayerProfileData.Summary.ItemStatus> offline, System.Collections.Generic.Dictionary<string, PlayerProfileData.Summary.ItemStatus> online)` |
| 0.44 | `PowerThirstyAchievement.DeserializeItem` | `protected override PowerThirstyAchievement.PuType DeserializeItem(string item)` |
| 0.44 | `PowerThirstyAchievement.SerializeItem` | `protected override string SerializeItem(PowerThirstyAchievement.PuType item)` |
| 0.44 | `PromisingStartAchievement.DeserializeItem` | `protected override string DeserializeItem(string item)` |
| 0.44 | `PromisingStartAchievement.SerializeItem` | `protected override string SerializeItem(string item)` |

## movement (8)

| score | id | signature |
|---|---|---|
| 0.78 | `Arena.OnDashHidden` | `public void OnDashHidden(float pauseTime)` |
| 0.78 | `Arena.OnDashShown` | `public void OnDashShown()` |
| 0.78 | `Pauser.OnDashHidden` | `public void OnDashHidden()` |
| 0.78 | `Pauser.OnDashShown` | `public void OnDashShown()` |
| 0.65 | `StatsManager.countBoostTaken` | `public void countBoostTaken(bool me)` |
| 0.59 | `LevelEditorHelpers.StepBetween` | `public static float StepBetween(float value, float min, float max, float steps)` |
| 0.56 | `Ball.plowStep` | `private void plowStep(float dt)` |
| 0.47 | `TimedValueLerp.smootherStep` | `public static float smootherStep(float x)` |

## progression (190)

| score | id | signature |
|---|---|---|
| 0.93 | `TargetManager.CompleteCurrentWave` | `public void CompleteCurrentWave()` |
| 0.85 | `NativePlatform.UnlockAchievement` | `public virtual void UnlockAchievement(Achievement achievement, System.Action<string> callback)` |
| 0.85 | `StatsManager.countWaveComplete` | `public void countWaveComplete()` |
| 0.85 | `WaveSet.WaveComplete` | `public void WaveComplete()` |
| 0.80 | `SteamNativePlatform.UnlockAchievement` | `public override void UnlockAchievement(Achievement achievement, System.Action<string> callback)` |
| 0.79 | `CinematicCamera.onScore` | `private void onScore(int score, Player p)` |
| 0.78 | `PowerupInjector.onWaveShow` | `public void onWaveShow(WaveHandcrafted wave)` |
| 0.77 | `Brick.playeEnterPortalAnimation` | `public void playeEnterPortalAnimation(float duration)` |
| 0.77 | `Brick.playeExitPortalAnimation` | `public void playeExitPortalAnimation(float duration)` |
| 0.75 | `Announcer.MultiplayerVictory` | `public void MultiplayerVictory()` |
| 0.75 | `Announcer.StageComplete` | `public void StageComplete(int stageIndex, float delay)` |
| 0.75 | `Ball.respawn(Vector3,bool,bool)` | `public void respawn(UnityEngine.Vector3 pos, bool newSession, bool shouldReset)` |
| 0.75 | `Ball.respawn(bool)` | `public void respawn(bool shouldReset)` |
| 0.75 | `Ball.respawnAndPush` | `public void respawnAndPush(Player player, UnityEngine.Vector3 pos, UnityEngine.Vector3 dir, System.Nullable<UnityEngine.Vector3> plowDirOverride, float powerShotScale, bool foreHand)` |
| 0.74 | `FriendlyChapetteAchievement.CheckForAchievementScore` | `private void CheckForAchievementScore()` |
| 0.74 | `GrinderAchievement.CheckForAchievementScore` | `private void CheckForAchievementScore()` |
| 0.74 | `MarathonAchievement.CheckForAchievementScore` | `private void CheckForAchievementScore()` |
| 0.74 | `StatsManager.onRoundOver` | `public void onRoundOver()` |
| 0.74 | `StatsManager.onRoundStart` | `public void onRoundStart()` |
| 0.74 | `SurvivorAchievement.CheckForAchievementScore` | `private void CheckForAchievementScore()` |
| 0.74 | `UntetheredAchievement.CheckForAchievementScore` | `private void CheckForAchievementScore()` |
| 0.73 | `Brick.playPortalEntrySound` | `public void playPortalEntrySound()` |
| 0.73 | `Brick.playPortalExitSound` | `public void playPortalExitSound()` |
| 0.73 | `EditorUtilityUI.OnNewWave` | `public void OnNewWave()` |
| 0.73 | `EditorUtilityUI.OnWaveDelete` | `public void OnWaveDelete()` |
| 0.73 | `EditorUtilityUI.OnWaveItemSelected` | `public void OnWaveItemSelected(UIgak.SelectableTouchItem item)` |
| 0.73 | `Floaters.onRxFloaterSpawnEvent` | `public void onRxFloaterSpawnEvent(SyncGameEvents.FloaterSpawnEvent floaterSpawnEvent)` |
| 0.73 | `HexTile.ApplyHexPortalUvMap` | `public void ApplyHexPortalUvMap()` |
| 0.72 | `GameEventsManager.Score` | `public static void Score(int score, Player p)` |
| 0.72 | `HighScoreTable.IsHighScore` | `public bool IsHighScore(int score)` |
| 0.72 | `Achievements.OnWaveStart` | `private void OnWaveStart(string _, int index)` |
| 0.72 | `Analytiks.endWave` | `private void endWave()` |
| 0.72 | `Analytiks.onWaveEnded` | `private void onWaveEnded(string waveName, int waveIndex)` |
| 0.72 | `Analytiks.onWaveStarted` | `private void onWaveStarted(string waveName, int waveIndex)` |
| 0.72 | `Announcer.OnWaveStarted` | `private void OnWaveStarted(string waveName, int waveIndex)` |
| 0.72 | `HexTrudeManager.onWaveEnded` | `private void onWaveEnded(string waveName, int waveIndex)` |
| 0.72 | `HexTrudeManager.onWaveStarted` | `private void onWaveStarted(string waveName, int waveIndex)` |
| 0.72 | `SplashDamagePellet.onWaveEnded` | `private void onWaveEnded(string waveName, int waveIndex)` |
| 0.71 | `RacketScore.updateScore` | `private void updateScore(string score)` |
| 0.70 | `Announcer.AchievementUnlocked` | `public void AchievementUnlocked(System.Action onDone)` |
| 0.70 | `Arena.NewWaveStarted` | `public virtual void NewWaveStarted(int difficulty)` |
| 0.70 | `HexTrudeManager.loadCurrentWave` | `public void loadCurrentWave(bool immediate)` |
| 0.70 | `LevelEditorManager.BackToEditCurrentWave` | `public void BackToEditCurrentWave()` |
| 0.70 | `LevelEditorManager.PreviewLocalWave` | `public void PreviewLocalWave(WaveSetData setData)` |
| 0.70 | `LevelEditorManager.ShiftCurrentWave` | `public void ShiftCurrentWave(int offset)` |
| 0.70 | `LevelEditorManager.StartEditingLocalWave` | `public void StartEditingLocalWave(WaveSetData setData, System.Action<WaveSet> done)` |
| 0.70 | `NativePlatform.UpdateAchievementProgress` | `public virtual void UpdateAchievementProgress(Achievement achievement, System.Action<string> callback)` |
| 0.70 | `PlayerProfile.Debug_ClearAchievement` | `public void Debug_ClearAchievement(string achievementID)` |
| 0.70 | `PlayerProfile.Debug_EditAchievement` | `public void Debug_EditAchievement(PlayerProfileData.Summary.AchievementStatus achStatus)` |
| 0.70 | `TargetManager.ResetWaveProgress` | `public void ResetWaveProgress()` |
| 0.70 | `TargetManager.StartNewWave` | `public void StartNewWave(Wave wave, int waveShift, System.Nullable<bool> flippedHorizontally, System.Nullable<bool> flippedVertically, bool noDelay)` |
| 0.70 | `WaveSet.SkipToWaveIndex` | `public void SkipToWaveIndex(int index)` |
| 0.69 | `Ball.respawnAndPushForward` | `private void respawnAndPushForward(float powerShotScale, bool foreHand)` |
| 0.69 | `PlayerProfile.maybeUnlockNextStage` | `private void maybeUnlockNextStage()` |
| 0.69 | `PlayerProfile.unlockNextStage` | `private void unlockNextStage()` |
| 0.68 | `Analytiks.onRoundEnded` | `private void onRoundEnded(GameEndReason reason)` |
| 0.68 | `Pauser.OnRoundStart` | `private void OnRoundStart()` |
| 0.67 | `DisplayTextFormat.formatScore(int,TMP_Text)` | `public static void formatScore(int score, TMPro.TMP_Text textMesh)` |
| 0.67 | `PSVRNativePlatform.ActivityEndWithScoreNoOutcome` | `public MEC.CoroutineHandle ActivityEndWithScoreNoOutcome(string activityId, int score)` |
| 0.67 | `SyncGameEvents.SendScoreSync` | `public static void SendScoreSync(int score)` |
| ... | 130 more | |

## signal (24)

| score | id | signature |
|---|---|---|
| 0.45 | `I2.Loc.CustomLocalizeCallback._OnLocalize` | (UnityEvent field) |
| 0.45 | `I2.Loc.Localize.LocalizeEvent` | (UnityEvent field) |
| 0.45 | `LocalizeEx.onAfterLocalized` | (UnityEvent field) |
| 0.45 | `UIgak.ExpandableOrbital.expand` | (UnityEvent field) |
| 0.45 | `UIgak.ExpandableOrbital.unexpand` | (UnityEvent field) |
| 0.45 | `UIgak.Knob.grab` | (UnityEvent field) |
| 0.45 | `UIgak.Knob.highlight` | (UnityEvent field) |
| 0.45 | `UIgak.Knob.ungrab` | (UnityEvent field) |
| 0.45 | `UIgak.Knob.unhighlight` | (UnityEvent field) |
| 0.45 | `UIgak.ProgressTouchItem.progressEnd` | (UnityEvent field) |
| 0.45 | `UIgak.Scrollable.grab` | (UnityEvent field) |
| 0.45 | `UIgak.Scrollable.highlight` | (UnityEvent field) |
| 0.45 | `UIgak.Scrollable.ungrab` | (UnityEvent field) |
| 0.45 | `UIgak.Scrollable.unhighlight` | (UnityEvent field) |
| 0.45 | `UIgak.SelectableTouchItem.unselect` | (UnityEvent field) |
| 0.45 | `UIgak.ToggleSwitch.grab` | (UnityEvent field) |
| 0.45 | `UIgak.ToggleSwitch.highlight` | (UnityEvent field) |
| 0.45 | `UIgak.ToggleSwitch.ungrab` | (UnityEvent field) |
| 0.45 | `UIgak.ToggleSwitch.unhighlight` | (UnityEvent field) |
| 0.45 | `UIgak.TouchItem.grab` | (UnityEvent field) |
| 0.45 | `UIgak.TouchItem.highlight` | (UnityEvent field) |
| 0.45 | `UIgak.TouchItem.tap` | (UnityEvent field) |
| 0.45 | `UIgak.TouchItem.ungrab` | (UnityEvent field) |
| 0.45 | `UIgak.TouchItem.unhighlight` | (UnityEvent field) |

## status (17)

| score | id | signature |
|---|---|---|
| 0.74 | `IceCandidate.OnRxStunRequest` | `private void OnRxStunRequest(System.Net.IPEndPoint remoteIP, IceCandidate.StunRequest request)` |
| 0.74 | `IceCandidate.OnRxStunResponse` | `private void OnRxStunResponse(IceCandidate.StunMessage response)` |
| 0.68 | `PowerupIceBreaker.OnRemoteFreeze` | `public static void OnRemoteFreeze(ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.67 | `Player.HandleSlowMotion` | `private void HandleSlowMotion()` |
| 0.66 | `IceCandidate.SendStunRequest` | `private void SendStunRequest(string host, int port, string transactionID, System.Action<IceCandidate.StunMessage> onResponse)` |
| 0.66 | `IceCandidate.SendStunResponse` | `private void SendStunResponse(string host, int port, string transactionID, string address)` |
| 0.66 | `Multiplayer.ICE.Agents.IceAgent.SendStunResponse` | `protected void SendStunResponse(P2PNode node, string id)` |
| 0.65 | `Player.StartSlowMotion` | `public void StartSlowMotion(UnityEngine.GameObject sender, float fRequestedSlowMotion, float fRate)` |
| 0.65 | `Player.StopSlowMotion` | `public void StopSlowMotion(UnityEngine.GameObject sender)` |
| 0.61 | `Multiplayer.ICE.Agents.IceAgent.SendStunRequest` | `protected static void SendStunRequest(P2PNode node, string id)` |
| 0.61 | `Multiplayer.ICE.Agents.UnityRelayQosIceAgent.JoinClientAndServeAsStunResponder` | `private void JoinClientAndServeAsStunResponder(RelayUtpClient relayClient, string relayJoinCode)` |
| 0.61 | `Multiplayer.ICE.Agents.UnityRelayQosIceAgent.ServeAsStunResponder` | `private void ServeAsStunResponder(P2PNode node)` |
| 0.56 | `Multiplayer.ICE.Agents.IceAgent.stun_req_msg` | `private static string stun_req_msg(string id)` |
| 0.56 | `Multiplayer.ICE.Agents.IceAgent.stun_res_msg` | `private static string stun_res_msg(string id)` |
| 0.54 | `PowerupIceBreaker.Freeze` | `private static void Freeze(Brick brick, ShotInfo shot, ref SyncHexHits.HexHitInfo hitInfo)` |
| 0.54 | `PowerupIceBreaker.FreezeBrick` | `private static void FreezeBrick(Brick brick)` |
| 0.54 | `PowerupIceBreaker.ScheduleFreeze` | `private static void ScheduleFreeze(Brick brick, bool immediately, ShotInfo shot)` |

## ui (113)

| score | id | signature |
|---|---|---|
| 0.98 | `ControllerButtons.handleMenuButtonClick` | `public void handleMenuButtonClick(ControllerButtons.OnMenuButtonClick onMenuButtonClickHandler)` |
| 0.98 | `OptionsUI.onClickBackToMainMenu` | `public void onClickBackToMainMenu()` |
| 0.92 | `Arena.handleMenuButtonClick` | `protected void handleMenuButtonClick()` |
| 0.90 | `ControllerButtons.unhandleMenuButtonClick` | `public void unhandleMenuButtonClick(ControllerButtons.OnMenuButtonClick onMenuButtonClickHandler)` |
| 0.84 | `Arena.unhandleMenuButtonClick` | `protected void unhandleMenuButtonClick()` |
| 0.78 | `Arena.onMenuButtonClicked` | `public void onMenuButtonClicked()` |
| 0.78 | `ControllerButtons.handlePadClick` | `public void handlePadClick(ControllerButtons.OnPadClick onPadClickHandler)` |
| 0.78 | `GameOverAchievementsUnlockedButton.OnClick` | `public void OnClick()` |
| 0.78 | `GameOverSinglePlayerUI.onBackToMainMenuClicked` | `public virtual void onBackToMainMenuClicked()` |
| 0.78 | `HowToPlayUI.onClickNext` | `public void onClickNext()` |
| 0.78 | `MainMenu.OnClickArcade` | `public void OnClickArcade(MainMenuItem mainMenuItem)` |
| 0.78 | `MainMenu.OnClickHowToPlay` | `public void OnClickHowToPlay()` |
| 0.78 | `MainMenu.OnClickMiniProfile` | `public void OnClickMiniProfile()` |
| 0.78 | `MainMenu.OnClickMultiplayer` | `public void OnClickMultiplayer(MainMenuItem mainMenuItem)` |
| 0.78 | `MainMenu.OnClickOptions` | `public void OnClickOptions()` |
| 0.78 | `MainMenu.OnClickQuitGame` | `public void OnClickQuitGame(MainMenuItem mainMenuItem)` |
| 0.78 | `MainMenu.OnClickSettings` | `public void OnClickSettings()` |
| 0.78 | `MainMenu.OnClickSolo` | `public void OnClickSolo(MainMenuItem mainMenuItem)` |
| 0.78 | `MainMenu.onClickPlayNightmareArcade` | `public void onClickPlayNightmareArcade()` |
| 0.78 | `MainMenu.onClickPlayRegularArcade` | `public void onClickPlayRegularArcade()` |
| 0.78 | `MainMenu.onClickPlayZenArcade` | `public void onClickPlayZenArcade()` |
| 0.78 | `MainMenu.onOpponentFoundWhileInMainMenu` | `public void onOpponentFoundWhileInMainMenu()` |
| 0.78 | `MusicPlayerUI.OnOpenTrackListClick` | `public void OnOpenTrackListClick()` |
| 0.78 | `OptionsUI.onClickEditOrBrows` | `public void onClickEditOrBrows()` |
| 0.78 | `OptionsUI.onClickHowToPlay` | `public void onClickHowToPlay()` |
| 0.78 | `OptionsUI.onClickLeaveGame` | `public void onClickLeaveGame()` |
| 0.78 | `OptionsUI.onClickRestartGame` | `public void onClickRestartGame()` |
| 0.78 | `OptionsUI.onClickSettings` | `public void onClickSettings()` |
| 0.78 | `WelcomePopups.onPopupDone` | `public void onPopupDone()` |
| 0.73 | `EditorSetSelectionUI.OnDeleteClick` | `public void OnDeleteClick()` |
| 0.73 | `EditorSetSelectionUI.OnDuplicateClick` | `public void OnDuplicateClick()` |
| 0.73 | `EditorSetSelectionUI.OnOpenClick` | `public void OnOpenClick()` |
| 0.73 | `EditorUtilityUI.OnPowerUpClick` | `public void OnPowerUpClick(int powerUp)` |
| 0.73 | `EditorUtilityUI.OnWaveDownClick` | `public void OnWaveDownClick()` |
| 0.73 | `EditorUtilityUI.OnWaveUpClick` | `public void OnWaveUpClick()` |
| 0.73 | `GameOverMultiplayerCoOpUI.onBackToMainMenuClicked` | `public void onBackToMainMenuClicked()` |
| 0.73 | `GameOverMultiplayerVersusUI.onBackToMainMenuClicked` | `public void onBackToMainMenuClicked()` |
| 0.73 | `PlayerProfileUI.OnCustomizeClick` | `public void OnCustomizeClick()` |
| 0.73 | `UIgak.UISoundPlayer.playHover` | `public void playHover()` |
| 0.72 | `Area.onMenuButton` | `protected virtual void onMenuButton()` |
| 0.72 | `ControllerButtons.onMenuButtonClicked` | `private void onMenuButtonClicked()` |
| 0.72 | `HowToPlayUI.onMenuButtonClicked` | `private void onMenuButtonClicked()` |
| 0.72 | `I2.Loc.SetLanguage.OnClick` | `private void OnClick()` |
| 0.72 | `LevelEditorManager.OnTriggerDoubleClick` | `private void OnTriggerDoubleClick()` |
| 0.72 | `LevelEditorManager.OnTriggerOneClick` | `private void OnTriggerOneClick()` |
| 0.72 | `MainMenu.onMainMenuVisibilityChanged` | `private void onMainMenuVisibilityChanged()` |
| 0.72 | `MainMenu.onMenuButtonClicked` | `private void onMenuButtonClicked()` |
| 0.72 | `OptionsUI.onClickSkipTutorial` | `private void onClickSkipTutorial()` |
| 0.72 | `OptionsUI.onMenuButtonClicked` | `private void onMenuButtonClicked()` |
| 0.72 | `Player.onMenuButtonClicked` | `private void onMenuButtonClicked()` |
| 0.72 | `SettingsUI.onMenuButtonClicked` | `private void onMenuButtonClicked()` |
| 0.70 | `AchievementListUI.PageButtonClick` | `public void PageButtonClick(int page)` |
| 0.70 | `Arena.Pause` | `public void Pause()` |
| 0.70 | `ControllerButtons.unhandlePadClick` | `public void unhandlePadClick(ControllerButtons.OnPadClick onPadClickHandler)` |
| 0.70 | `MainMenu.QuickCoopButtonClick` | `public void QuickCoopButtonClick()` |
| 0.70 | `MainMenu.QuickSoloButtonClick` | `public void QuickSoloButtonClick()` |
| 0.70 | `MainMenu.hideMainMenu` | `public void hideMainMenu(bool excludePlayerProfile)` |
| 0.70 | `MainMenu.showMainMenu` | `public void showMainMenu(bool instantly)` |
| 0.70 | `MusicSpeaker.Pause` | `public void Pause(bool pause)` |
| 0.70 | `OptionsUI.showMainMenu` | `public void showMainMenu(OptionsUI.OnDone onDone)` |
| ... | 53 more | |

