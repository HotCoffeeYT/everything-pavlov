# Gun, item and attachment properties

Editable properties of Pavlov's item classes with their defaults, **[E]** (UE 5.1 editor, 2026-11-10). Names keep the engine's spelling, including typos, and must be used verbatim. Other classes (spawns, vehicles, interact boxes, volumes, rocket, revive tool and more): [remaining editor properties](../native-api/editor-properties-remaining.md).

## Shack-specific hooks
- `ModBindingProxy.is_shack(world)`: branch logic on Shack at runtime.
- `Gun.low_end_sight_replacement`: tooltip says it is "intended for quest where scopes are not supported" (sights with `bCaptureScene`). **Scene-capture scopes do not work on Quest**; give such guns a replacement sight.
- `ShotConcurrencyQuality` has a `Quest` sound-concurrency slot.
- `Pavlov_Map.quest_map` is the separate Shack level slot.
- Some effect properties have low-quality variants (`ExplosionFXLQ`, `SmokeTrailFXLQ`, `TurretFireSoundLQ`, `VehicleCriticalFXLQ`); the rule that selects them is not visible.

## Gun (`Gun` → `VRGun` → `VRItem`)

The kit's `Gun_AK47_Example` overrides only the magazine, bullet and shell classes, `FireRate` 0.12, chamber meshes, mesh and AnimBP, grip component transforms and `DefaultAttachments` (`PicatinnyOffset` 128).

| Group | Properties (default) |
|---|---|
| Firing | `FireRate` (0.5 s between shots), `FireMode` (Semi), `AdditionalFireModes`, `BurstDelay`, `FireDelay`, `bOpenBolt`, `bComplexTrigger`, `ComplexTriggerDuration`, `BulletClass`, `BulletSpray` (0 = one bullet; above 0 = pellets), `BulletSpraySpread` (5), `bUseEvenSpread`, `EvenSpread` (15), `LimitedBulletSpraySpreadMul` (4), `MagazineClass`, `bNoMagazine`, `bManualMagazineRelease`, `bReloadChamberByMagazine`, `bChamberOnMagazine`, `bBoltLockedTillAmmo`, `bBoltLockManual`, `bLockBolt`, `SlideReleaseTime` (0.17), `BoltReleaseCooldown` (1), `MuzzleSocket` |
| Recoil | `RecoilMul` (10), `RecoilPerBullet` (0.5), `RecoilNormalizationRate` (4), `RecoilAngleMul` (1.5), `RecoilAngleLateralMul` (1), `RecoilTraslationMul` (5), `RecoilCurve`, `RecoilPatternCurve`, `NormalizedRecoilCurve`, `RecoilCurveScale`, `bUsePivotedRecoil`, `RecoilPivotOffset`, `PivotRecoilMul`, `CounterRecoilDuration`, `CounterRecoilLimits`, `bDynamicRecoil`, `bApplyRecoilPullback`, `bDropByRecoil`, `UnsteadyRecoilAngleMul` (3), `UnsteadySpraySpreadMul` (3), `MaxUngrippedRecoil`, `MaxUngrippedDuration` |
| Handling | `bNeedsTwoHands`, `bTwoHandSupportOnly`, `bTwoHandReload` (true), `MaxTwoHandGripDistance` (20), `MagneticGripDistance` (10), `GripOffset`, `AvatarGripOffset`, `MagneticGripSequence`, `NoMagazineMagneticGripSequence`, `AccessoryGripSequence`, `TriggerAngle` (-20), `TriggerDisciplineBlend` (0.5), `bSideGun`, `bSupportsMagRelease`, `bSupportsAutoUngrip`, `StockDuration`, `SpeedModifier`, `ADSSpeedMultiplier`, `StrafingMultiplier`, `StandingAcuracy` (0.8), `CrouchAcuracy` (0.7), `MovingAcuracy` (1.3), `BobCurve` |
| Attachments | Sockets `PicatinnySocket`, `GripSocket`, `SuppressorSocket`, `AccessorySocket` (`Accessory`), `CantedSocket` (`Canted`); compatibility ints (sight, grip, suppressor 10; accessory, canted 0); `PicatinnyLength`; `DefaultAttachments` (`SuppresorClass`, `SightClass`, `PicatinnyOffset`, `GripClass`, `AccessoryClass`, `CantedClass`); `AttachmentModeRange`, `AttachmentModeHoldTime` (1.3); `LowEndSightReplacement` |
| Audio and FX | `ShotFPPSound`, `ShotFPPStereoSound`, `ShotSourceBus`, `SuppressedShotSourceBus`, `HandlingSound`, `Handling3rdpSoundClass`, `HitSurfaceFX`, `bUseChamberEjectFX`, `ChamberEjectSurfaceFX`, `ShotConcurrencyQuality` (Default, High, Medium, Low, Quest), `OptimizeSKTickInterval` (0.066) |

**Fire rate and stats** [E, 2026-12-19]: the Modkit's vanilla `/Game` gun stubs can hold generic class defaults, not the real values (`Gun_1911` shows `FireRate` 0.5), so do not copy fire rate from them. The kit example `Gun_M9_Example` has `FireRate` 0.1; `SlideReleaseTime` defaults to 0.17. The public `BalancingTable.csv` lists damage and falloff per gun but no fire rate. Example, 1911: cost 200, kill bonus 800, base damage 25, armour damage 25, penetration 10, helmet 100, bleed 50, falloff 0.8, min/max falloff distance 2250/3000.

**Overridable events:** `on_attachment_changed`, `on_attach_mode_changed`, `on_two_hand_grip_changed`, `on_slide_mode_changed`, `on_under_exploit_changed` (gun inside a wall), `on_spawn_unloaded`, `recoil_drop`.

**Functions:** `pull_trigger`, `release_trigger`, `cock(ratio)`, `slap_bolt`, `release_bolt`, `quick_reload`, `load_magazine`, `release_magazine`, `cycle_fire_mode`, `fired`, `can_fire`, `is_loaded`, `is_suppressed`, `is_indoor`, `get_basis_transform`, `get_muzzle_local_offset`, `optimize_gun(locally_owned)`, `set_accessory_draw_distance`, `spawn_pooled_shell`.

### Kit `CustomGunBase`
Parent `/Script/Pavlov.Gun`.
- Variables: `ShellClass` (`/Game/Guns/Shell_Base`), `EjectShell`, `ShellEjectSound`, `MagazineSocket` (`Magazine`), `ChamberSocket` (`Chamber`), `ShowChamberMesh`, `ChamberMeshLive`, `ChamberMeshShell`, `bClosed`, `GripOffsetVar`.
- Functions: `SpawnAndEjectShell`, `UpdateChamberMesh`, `CreateChamberBullet`, `GetChargingHandle`, `GetLocalMagazineOffset`, `GetChamberMesh`.
- Events: `Physicalize`, `OnChamberStateChangedEvent`, `OnRoundEjected`, `AttachMagazine`, `RecoilDrop`, `OnAttachModeChanged`.
- Components: skeletal `Mesh` (root), `ReloadHandle` (`VRHandleComponent`), `MuzzleParticle`, `VRMagazineSlot`, `TwoHandGrip`, `DominantHand`, `OffHand`.

## `VRItem` (base of guns, magazines, grenades, knives)
`bCanBePocketed` (true), `bAllowGrabByGrip` (false), `bAllowPickByTrigger` (true), `bAllowPickByGrip` (false), `PickSound`, `DropImpulseMul` (1), `PickOffset`, `PickRotationOffset`, `bFlipRollPick`, `bFlipYawPick`, `bFlipYAxisPick`, `Sequence`, `AvatarSequence` (hand poses), `CustomTriggerThresholds` ((-1,-1) = default), `SelfDestroyDelay`, `bNerverDestroyForInactivity`, `bDestroyChildren`, `AvatarHandOffset`, `AvatarHandRotationOffset`, `bSkipSnapshot`, `InventoryOffset`, `InventorySlots` (default tag `Item.InventoryFilter.Chest`), `ForceSlot` (-1), `CustomInventoryOffsets`. Runtime: `Controller`, `Parent`, `ParentSlot`, `bPickDisabled`, `bInventoryDisabled`; delegates `OnPicked`, `OnDropped`. Replicated, `NetUpdateFrequency` 100, tick off by default. Grenades default to grip grab on, trigger pick off.

## `VRBullet` (base of `Bullet`)
`Damage` (100), `VehicleDamage` (0), `BlockDamagePercentage` (0), `bPassiveDamage` (false), `Penetration` (50), `Falloff`, `Drag` (0), `bPenetratesThinSurfaces` (true), `bShouldSlow` (false), `EffectScale` (1), `ImpactForce` (20), `MaxLifeSpan` (5), `bDeferImpactForce`, `BuzzingSound`, `BuzzingPenetrationSound`, `PenetrationSound`. Components `Collision`, `BuzzingVolume`, `ProjectileMovement`. Impact effects (particle plus sound) per surface: `DefaultImpactFX`, `HeadshotImpactFX`, `FleshImpactFX`, `GlassImpactFX`, `MetalImpactFX`, `WoodImpactFX`, `ConcreteImpactFX`, `CarpetImpactFX`, `FabricImpactFX`, `WaterImpactFX`, `DirtImpactFX`. Replicated, `NetUpdateFrequency` 100.

How this `Damage` relates to the registered `GunDetails.BaseDamage` (50) is not documented [?].

The bullet's collision setup (object type WorldDynamic, not the "Bullet" channel) and how to make an actor stop bullets: [Pavlov API, bullets, collision and damage](pavlov-api-verified-from-editor.md#bullets-collision-and-damage).

## `VRMagazine` (base of `Magazine`)
- `MaxBullets` (17), `InitialBullets` (0), `Bullets` (runtime), `AmmoType` (`AmmoRifle`), `bForceFullMerge`, `bMergeAmmoCount`, `NoInsertDelay` (0.5).
- Slide: `bEasyMagSlide`, `EasySlideCurve`, `MagEjectMultiplier` (1), `bFlipReleaseAlpha`, `MagSlideSequence`, `StartMagSlideSound`, `MagSlideHalfSound`, `MagHalfSlideSoundThreshold` (0.5), `SlideHaptics`, `StripperClipMesh`, `StripperClipClass`.
- Slap: `bAllowMagSlap` (false), `SlapVelocityThreshold` (90), `SlapForwardThreshold` (0.68), `SlapReinsertTime` (0.15).
- `MagSlideInfo`: `SlideStartSocket` (`MagInsert`), `SlideEndSocket` (`Magazine`), `MagSlideAxis` (Z), `ReloadSpeedMultiplier` (5), `SlideGoalThreshold` (1), `MagSlideBounds` (10,10,10), `bSlidePositive`, `MaxSlideDistance`, `HandExploitThreshold`.

## `Grenade`
`GrenadeType` (Grenade), `State` (SafeWithPin), `DetonatorDelay` (3), `DetonatedLifeSpan` (5), `bHideOnDetonation` (true), `bDisablePhysics` (true), `ProjectileThreashold` (50), `ProjectileSpeedMul` (10), `DropOnPreRoundExploit` (false), `LeverMesh`, `LeverImpulse` (150,0,150), `LeverAngularImpulse` (0,15,0), `LeverSurfaceFX`, sounds (`FuseIgniteSound`, `LeverReleaseSound`, `DryLeverReleaseSound`, `SafetyPinRemovedSound`, `DetonationSound`, `bAttachDetonationSound`). Damage: `bDealDamage` (true), `Damage` (100), `MinDamage` (10), `DamageInnerRadius` (100), `DamageOuterRadius` (300), `DamageFalloff` (0.5), `TargetClassFilter`. Functions: `pull_safety_pin`, `release_safety_lever`, `detonate`, `can_pull_pin` (off before the round); events `on_detonation`, `on_pin_reinserted`.

## Attachments (base `Attachment`, a `VRItem`)
- `AttachOffset`, `Compatibility` (1, matched against the gun's compatibility ints), `AttachmentSlot` (0), `AttachDistance` (10), `bCanSlide` (true for sights, false for suppressors), `RailSpacer` (2.5), `SlideHapticsLimit` (2.5), `bNeedsGunTick`, `bLocalGunTickOnly`, `AttachSound`, `DettachSound`, `EnterSlideModeSound`, `SlideSound`.
- **`AttachmentSight`:** `bCaptureScene` (false; true makes a scope that Quest does not support), `bHideGunOnCapture`, `bHideSelfOnCapture`, `CaptureTexture`, `CaptureRateLowQuality` (50), `CaptureOffset`, `LenseOffset`, `ActivateDist` (60), `ActivateDistLine` (10), `BaseFOV` (1.75), `MulFOV` (1.5), `DivFOV` (3.0), `ScopeFOV` (2.666), `bZeroMaterial`, `ZeroParamName` (`Zeroing (Degrees)`), `ZeroingTable` (kit example `ZeroingTableExample`), `FlashCurve`. Red dots, which do not capture, are Quest-safe.
- **`AttachmentSuppressor`:** no extra properties.

## `Knife`
`Damage` (100), `MinDamage`, `MaxDamage` (0, speed-scaling off), `SpeedReference`, `KnifeDamageTable` (example in `PavExamples/Items/Knife`), `StabSound`, `ThrowSound`, `ThrowLoopSound`, `MinThrowSoundSpeed` (150), `StabParticle`, `ParticleOffset`, `ProxyKnifeClass` (thrown/stuck proxy), components `Mesh`, `BladeProxy`. Inventory tag `Item.InventoryFilter.Holsters`; ticks.

## `Shell` (ejected casing)
`SurfaceFX`; `activate_shell`, `on_return_to_pool`, `spawn_hit_effect`. Shells are pooled and not replicated.

## Push mode
**`Pavlov_PushSettings`:** `AttackerStartingTickets` (50), `MaxAttackerTickets` (-1), `bUseDefenderTickets` (false), `DefenderStartingTickets` (50), `TicketsPerWave` (25), `bAwardTicketsPerObjective` (false), `DefenderSkin` (`german`), `AttackerSkin` (`us`), `bUseWW2Items` (true), `GracePeriod` (5), `LockerRefreshTime` (45), `AttackerLoadoutLocation`, `DefenderLoadoutLocation`.

**`Pavlov_PushLoadoutProxy`:** `PushLoadout` (array), `TeamId` (-1 = both).
