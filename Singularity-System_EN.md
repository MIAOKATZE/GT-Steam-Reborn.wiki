# Runaway Singularity System

> Current player notes (v1.20.98): ordinary/natural/runaway singularities on this page differ from the dedicated [spacetime calibration](Spacetime-Calibration_EN) core. The spacetime core does not execute block absorption or damage; attraction and travel require a powered, calibrated owner. The `/gtsr` parameter command is not the dimension portal control interface.

Ordinary singularities persist a `type` classification: `NATURAL` (world generation), `STABLE` (machine managed) or `RUNAWAY` (detached). Machine healing, shutdown removal and controller cleanup apply only to managed cores. Rebuilding or stopping the original machine does not reclaim a runaway core. On old saves, missing or invalid type derives from the attribute: nature (`-4`) becomes NATURAL, otherwise STABLE. Current classification and the spacetime boundary were checked; detailed seven-parameter values below retain their v1.20.8 review boundary.

The entangler and critical stabilizer also have overlimit modes. Excess overlimit or instability can destroy the machine and leave an independent runaway core; the critical stabilizer adds dimension tearing. Monitor machine GUI values and redstone hatch thresholds rather than relying on removal of the controller to stop a detached core. Detailed CN overlimit tables retain their separate v1.20.26 historical review boundary.

The Runaway Singularity is a placeable special block entity in GTSR, spawned automatically by multiblock machines according to preset specs, or manually via the `/gtsr` command. Its configurable parameters are stored in NBT, with a separate type classification for natural, managed and runaway cores.

## Table of Contents

1. [Overview](#1-overview)
2. [NBT Seven Parameters](#2-nbt-seven-parameters)
3. [Special States](#3-special-states)
4. [FX Radius and Conversion](#4-fx-radius-and-conversion)
5. [Registered Combinations](#5-registered-combinations)
6. [/gtsr Command](#6-gtsr-command)
7. [Animation Semantics](#7-animation-semantics)
8. [Critical Steam Entangled Singularity Drop Explosion](#8-critical-steam-entangled-singularity-drop-explosion)

---

## 1. Overview

> 📷 Image placeholder: runaway singularity rendering (accretion disk / glow / light-sheet visuals under different parameter combinations)

The runaway singularity block (`BlockRunawaySingularity`, tile entity `TileRunawaySingularity`) can be placed in the world. Multiblock machines (Steam Singularity Entangler SSE, Critical Singularity Compressor CSC, Dense State Steam Manipulator DSM, Crust Matter Aggregator CMA) spawn it **lazily** at their locator positions according to per-machine specs: the block is only placed when the position is air (existing NBT is never overwritten); it is lazily removed on the next check when the machine stops, idles, or its structure breaks; removing the controller also cleans up the singularity.

The seven parameters are stored in the `gtsrSingularity` compound tag of the tile entity NBT. If NBT is lost, it falls back to the default `(10 0 0 600 null white 10)` — an inert, finite-lifetime singularity (600 ticks = 30 seconds) that never destroys surrounding machines; the machine re-applies its spec when the parameters do not match (self-heal).

**Block texture**: the block uses a vanilla fully-transparent texture (16×16 alpha all-zero), zero external dependencies; resource packs overriding the same name also render fully transparent.

## 2. NBT Seven Parameters

| Parameter | NBT Key | Type | Meaning | Clamp / Default |
|---|---|---|---|---|
| Range | `range` | double | Pull/absorption radius | [0.5, 128] |
| Speed | `speed` | double | Blocks absorbed per 20 ticks | [0, 100] |
| Damage | `damage` | double | Damage to entities per 20 ticks | [0, 1000] |
| Duration | `duration` | int | Lifetime in ticks; `NA` means infinite (-1) | NA → -1; otherwise [1, 360000] |
| Attribute | `attribute` | int | Special state (see [Section 3](#3-special-states)) | null=-1 / onlypull=-2 / nullplus=-3 / nature=-4; otherwise [0, 999] |
| Color | `color` | string | One of 16 vanilla dye colors, visual only | Default `white` |
| FX Radius | `fxRadius` | double | Light sheet/glow visual radius, independent of absorption radius | [0.5, 128], default 10 (command default 10) |

## 3. Special States

| Special State | Value | Meaning |
|---|---|---|
| `null` | -1 | Pure animation: does not attract/break/absorb any blocks or entities |
| `onlypull` | -2 | Pull-only: cancels arcs only (particles/light sheet/glow kept), no block absorption, no item pickup/destruction, pull strength halved, damage still applies |
| `nullplus` | -3 | Cancels arcs only: accretion disk particles kept (radius 3 + glow), light sheet/glow kept |
| `nature` | -4 | Natural-generation only: does not attract/damage entities; only pulls & breaks dropped items and absorbs blocks; block hardness is position-aware 4 (minable by hand); when mined triggers explodeNature: TNT visuals, no block destruction, no HP damage, knockback only, drops 0-1 Steam Entangled Singularity |
| 0-999 | — | Regular numeric states |

## 4. FX Radius and Conversion

- `fxRadius` affects visuals only (light sheet/glow) and is independent of the pull/absorption radius `range`.
- Conversion base: glowBase = fxRadius × 0.2, scaled by the active factor af (see below):
  - Glow = glowBase × af = fxRadius × 0.2 × af
  - Light sheet = 1.5 × glow = fxRadius × 0.3 × af
  - Accretion disk = 6 + glow (`nullplus` state: 3 + glow)
  - Arc endpoint = absorption range (`range` × af, unchanged)
  - Particle scaling: accretion disk particle size = original × (1 + min(fxRadius, 30) / 30 × 2) — capped at 3× when fxRadius = 30, flat above 30; `GTSRSingularityFX.spawnDisk` provides a `scaleFactor` parameter, computed and passed by `SingularityClientFXHandler`
- Reference visuals at fxRadius = 10: glow 2 / light sheet 3 / accretion disk 8 blocks.
- Active factor af: 1.0 for infinite (NA) singularities; for finite lifetimes it is 1.0 for the first 80% of the lifetime, then linearly decays to 0 over the final 20%, and is 0 after expiry.

## 5. Registered Combinations

Parameter combinations currently used by GTSR machines (column order: range / speed / damage / duration / special state / color / FX radius):

| Usage | Range | Speed | Damage | Duration | Special State | Color | FX Radius |
|---|---|---|---|---|---|---|---|
| SSE (Steam Singularity Entangler) | 9 | 0 | 0 | NA | null | white | 40 |
| CSC (Critical Singularity Compressor) | 9 | 0 | 0 | NA | null | gray | 40 |
| DSM left (Dense State Steam Manipulator) | 14 | 0 | 0 | NA | nullplus | white | 30 |
| DSM right (Dense State Steam Manipulator) | 8 | 0 | 0 | NA | nullplus | gray | 10 |
| CMA basic | 6 | 0 | 1 | NA | onlypull | black | 10 |
| CMA steam entangled | 8 | 0 | 2 | NA | onlypull | black | 15 |
| CMA critical | 12 | 0 | 4 | NA | onlypull | black | 20 |
| Natural spawn (WorldGenRunawaySingularity, overworld + nether, ~1 per 48×48 = 2304 chunks) | 8–16 | 1–3 | 0 | NA | nature | white | 10–25 random (`10.0D + random.nextInt(16)`) |

> ℹ️ **Directional mode variant**: when the Crust Matter Aggregator (CMA) has directional mode enabled (`mDirectionalMode`), the singularity color of all three states (basic / steam-entangled / critical) switches uniformly from black to **purple** — `MTECrustMatterAggregator` builds the singularity spec with `mDirectionalMode ? "purple" : "black"`; the mode-independent parameters (range/speed/damage/fxRadius) are unchanged.

## 6. /gtsr Command

Spawns a runaway singularity at the sender's position. Requires OP permission level 4:

```
/gtsr singularity <range> <speed/20tick> <damage/20tick> <durationTicks|NA> <special|null|onlypull|nullplus|nature> [color] [fxRadius]
```

- The first 5 parameters are required (the `singularity` subcommand counts as the 6th segment): range, speed (blocks absorbed per 20 ticks), damage (per 20 ticks), duration (ticks; `NA` = infinite), special state (numeric or `null`/`onlypull`/`nullplus`/`nature`).
- The last 2 are optional: `color`, one of 16 vanilla dye colors (default `white`); `fxRadius` (default 10).
- Clamps match the NBT rules: range [0.5,128], speed [0,100], damage [0,1000], duration NA or [1,360000], special `null`/`onlypull`/`nullplus`/`nature` or [0,999], fxRadius [0.5,128].
- On success the chat echoes all parameters (duration as NA/ticks, special state by readable name).
- Tab completion suggests `NA`/`0`/`null`/`onlypull`/`nullplus`/`nature` for the 5th parameter and the 16 dye colors for the 6th.

## 7. Animation Semantics

- **null**: pure animation — keeps the base animation with no actual effects (no attraction/breaking/absorption).
- **onlypull**: pull-only — skips the absorption scan (no block absorption, no item handling); cancels arcs only (particles/light sheet/glow kept); pull strength halved, damage still applies.
- **nullplus**: cancels arcs only — accretion disk particles kept (radius 3 + glow); light sheet/glow kept.
- **nature**: natural-generation only — does not attract/damage entities; only pulls & breaks dropped items and absorbs blocks; block hardness is position-aware 4 (minable by hand); when mined it triggers explodeNature: TNT visuals, no block destruction, no HP damage, knockback only, dropping 0-1 Steam Entangled Singularity.
- The no-NBT fallback is an inert finite-lifetime singularity that never destroys surrounding machines.

## 8. Critical Steam Entangled Singularity Drop Explosion

Dropping the Critical Steam Entangled Singularity item triggers a delayed explosion (`SingularityDropExplosion`, independent of the runaway singularity block mechanics):

- **Countdown**: Explodes **3 seconds** after being dropped (`CRITICAL_DELAY_TICKS = 60`); white cloud particles puff every 4 ticks while waiting.
- **Block destruction**: Power 2.0, i.e. **50% of TNT** (4.0).
- **Entity damage**: Power 80.0, i.e. **20 times TNT**.
- **Products**: The explosion spawns **4-12 Steam Entangled Singularities** randomly along its blast radius, each with a random **80-200 tick (4-10 second)** drop-explosion countdown (NBT `gtsrDropDelay`); after the countdown they explode in turn (normal singularity explosion: twice-TNT entity damage, no block destruction, no products).
- Explosion animation radius 8.0 (twice the 4.0 of a normal singularity drop explosion).

> ⚠️ **Warning:** Never discard a Critical Steam Entangled Singularity — although the explosion guarantees normal singularities, it destroys blocks and heavily damages entities.

---

[Back to Home](Home) | [中文](Singularity-System_CN)

> Documentation update: v1.20.98 | Date: 2026-10-07 | Player notes and navigation updated; historical numeric data retains its stated review boundary, without a full source or gameplay audit claim.
