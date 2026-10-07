# Portable Weapons

> [Home](Home) · [Recipes](Recipes_EN) · [Prosperity Dimension](Prosperity-Dimension_EN) · [中文](Portable-Weapons_CN)

Portable weapons bring industrial equipment into ruin exploration and field combat. The four weapons progress from LV through EV; weapons, ordinary ammunition packs, and LuV mimic pack upgrades have assembler recipes. Consult NEI for ingredients, circuits, and processing times.

| Weapon | Crafting tier | Main role | C-key modes |
|---|---|---|---|
| LM12 | LV | Sustained fire after spin-up; manage heat in standard mode | Standard / Suppression |
| T20 | MV | Direct autocannon fire or proximity airbursts | Standard / Airburst |
| QLZ04 | HV | Grenades and fragmentation; no functional overheating | Standard / Shotgun / Drum |
| 107 Engineering Singularity Controller | EV | Normal or critical singularities, with manual remote detonation | Standard / Unstable |

<img src="images/Weapon-LM12.png" width="480" alt="LM12">

LM12 standard mode starts firing after 40 ticks of spin-up and reaches full speed at 160 ticks. Suppression uses 20 / 80 ticks, reaches one shot every 2 ticks, and retains visual heat without functional overheating.

<img src="images/Weapon-T20.png" width="480" alt="T20">

T20 standard mode has base damage 10 and radius 1 block. Airburst has base damage 8, radius 2.5 blocks, and triggers within 1.5 blocks of an entity along the projectile segment.

<img src="images/Weapon-QLZ04.png" width="480" alt="QLZ04">

QLZ04 standard and shotgun modes use 12-round magazines and 12-tick shot intervals. Shotgun detects targets within 4 blocks ahead, then releases 30 fragments dealing 2 damage each across a 60° cone. Drum mode holds 8 rounds and fires every 4 ticks. None of these modes overheats.

<img src="images/Weapon-107.png" width="480" alt="107 Engineering Singularity Controller">

107 standard mode creates a normal or critical singularity that attracts nearby entities before its final blast. The shooter and node are exempt; other players and allies can be affected. In unstable mode, hold the left mouse button for 5 seconds, then release to fire. Releasing early cancels without spending ammunition; holding beyond full charge does not fire automatically. Collision or remote detonation causes the final blast immediately, without the attraction stage.

Both 107 modes support manual detonation in flight. The gesture lasts 50 ticks, with detonation at tick 10 (0.5 seconds). Unstable velocity is 0.9 blocks/tick and gravity is 0.0063 blocks/tick², twice their standard values; range at the same angle is doubled. Muzzle and left-hand effects are white for normal ammunition and purple for critical ammunition, with alpha 0.40; this does not describe projectile color. Weapon explosions do not destroy terrain.

## Controls and ammunition

| Default input | Action |
|---|---|
| Left mouse | Fire; hold/release for unstable 107; trigger again in flight for remote detonation |
| Right mouse | Focus aim, reduce recoil, and apply held-item movement slowdown |
| R | Reload; empty weapons or insufficient ammunition also trigger automatic reload |
| V | Switch ordinary/mimic packs, or normal/critical singularities |
| C | Switch weapon mode |

Bindings can be changed in Controls. Changing modes refunds paid remaining rounds and reloads; rounds waived by Economy are not refunded. Overflow is discarded if the original pack is full.

| Pack | Capacity | Mimic refill per interval |
|---|---:|---:|
| 7.62 mm / LM12 | 500 | 10 |
| 20 mm / T20 | 160 | 3 |
| 35 mm / QLZ04 | 60 | 1 |

Empty ordinary packs disappear; empty mimic packs remain. Carried mimic packs start regenerating after 5 seconds without firing, then refill every 2 seconds. The LuV upgrade requires a full ordinary pack, a moss ball, Abyssal Obsession, and other recipe materials. A partly used pack cannot substitute for the full pack.

## Enchantments

Piercing, Incendiary, and Hollow Point reach level III, are mutually exclusive, and apply to the first three weapons. Economy reaches V and supports all four. The 107 also supports five exclusive enchantments—Destruction, Diffusion, Duration, Tearing, and Quenching—up to V. Use enchanting tables, books, and anvils. Looting supports portable weapons; its level is captured when fired, so switching held items afterward does not change that shot's Looting level.

> Written for v1.20.98 using current v1.20.96–97 weapon behavior and present control/recipe sources. Images illustrate equipment; they do not establish full-client or multiplayer acceptance.
