# RDR2 PC setup journal

Personal install journal for a staged Red Dead Redemption 2 PC
mod build. It records the live load order, the audit-and-backup
process, and the crashes that were actually diagnosed.

This repository is documentation only. It does not contain mod
binaries, assets, or redistributed author files. Download each
mod from its official page, and install it only if you accept
that author's terms.

**Current status (as of the last notes, early December 2026):**
DIAGNOSTIC HOLD. Herbalist (Nexus 1457) is disabled. No new
mods until a clean save-and-load baseline is confirmed. See
[Troubleshooting](#troubleshooting).

Maintainer: Timur Korzikov ([kirieska392](https://github.com/kirieska392)).
Game: Red Dead Redemption 2 **1.0.1491.50** (Steam), played
post-story as John Marston on a personal save.

Further detail: [docs/INSTALL.md](docs/INSTALL.md),
[docs/CHANGELOG.md](docs/CHANGELOG.md),
[samples/](samples/).

## Кратко по-русски

Это личный журнал сборки модов для Red Dead Redemption 2 в
Steam (версия 1.0.1491.50). Играю в эпилоге за Джона Марстона
на своём сохранении. Цель сборки — иммерсивность, аккуратная
графика на RTX 2060 (6 ГБ) и стабильность.

Моды ставятся по одному этапу: сначала статическая проверка,
потом разбор с ChatGPT (режим рассуждений High) по настоящим
файлам, затем бэкап `before_<этап>`, установка только после
моего согласия, и тест в игре, включая сохранение и загрузку.
Ядро не перезаписывается: ScriptHook V2, `dinput8.dll`, LML
(`vfs.asi`), заменённый `nvngx_dlss.dll` и фикс FFFFFFFF.

Последнее известное состояние: после установки Herbalist
(Nexus 1457) 17 ноября 2026 игра вылетела на запуске; мод
сняли. 21 ноября без Herbalist запуск и игра были нормальными,
но после сохранения и загрузки случился другой вылет
(`0xc0000374`, повреждение кучи). Сборка в режиме DIAGNOSTIC
HOLD: новых модов нет, Herbalist выключен, нужен повторный
тест сохранения и загрузки.

Список модов, порядок загрузки, установка и разбор вылетов —
в английских разделах ниже и в `docs/`.

---

## Goals

- **Immersion.** Daily needs, injuries, companions, scenarios,
  ambient events, restored stagecoaches, and a job loop, with
  Russian UI where a translation was reviewed and kept.
- **Graphics.** Playable image on an RTX 2060 (6 GB) at 1080p,
  aiming for a sharp picture around 50–60 FPS. A written
  settings sheet lives in [Performance](#performance). Heavier
  texture and season packs from the planning catalog were not
  started.
- **Stability.** One stage at a time, backups before each
  change, a second-model review before launch, and rollback
  when a test fails. The core loader stack is never overwritten
  by a later stage.

## Hardware used for this build

- CPU: Intel Xeon E5-2666 v3 (10 cores / 20 threads, 2.9 GHz base)
- GPU: NVIDIA RTX 2060, 6 GB
- RAM: 32 GB

## Mod list

Only mods that were actually installed, or that were installed
and later removed, are listed. Planning-catalog entries that
were never installed are not treated as part of this build.
Where a Nexus page was recorded in the install notes it is
linked. Items marked **TODO** are facts this journal does not
have.

Status: **live** = in the last known-good tree;
**disabled** = taken out after a failure or a later stage;
**removed** = not in the live build.

### Core and loaders

| Name | Purpose | Page | Method | Status |
|---|---|---|---|---|
| ScriptHookRDR2 V2 (Nexus 1472, package 2.0) | Script hook used by ASI mods. Logs identify it as "Version: 1.9 Tester", build 16 Jul 2024. `ScriptHookConfig.ini`: `Overlay=false`. | [Nexus 1472](https://www.nexusmods.com/reddeadredemption2/mods/1472) | `ScriptHookRDR2.dll` in the game folder | live, core |
| Ultimate ASI Loader 10.0.2 | Loads `.asi` plugins via `dinput8.dll`. | **TODO** (official page not recorded) | `dinput8.dll` in the game folder | live, core |
| Lenny's Mod Loader | LML / VFS loader for folder-based mods and `mods.xml`. Installed as stock LML, without Nexus 8928. | [rdr2mods.com](https://www.rdr2mods.com/downloads/rdr2/tools/76-lennys-mod-loader-rdr2/) | `vfs.asi`, `lml/`, `lml.ini`, ModManager libraries | live, core |
| Replaced NVIDIA DLSS library | `nvngx_dlss.dll` is present and treated as core. In-game notes for this GPU still say DLSS off — see Performance. | **TODO** (source of the replaced DLL not recorded) | `nvngx_dlss.dll` in the game folder | live, core |
| Syyyke's Unknown Error FFFFFFFF Fix (Nexus 5238) | Gameconfig fix for the "Unknown error FFFFFFFF" crash. | [Nexus 5238](https://www.nexusmods.com/reddeadredemption2/mods/5238) | LML folder `Unknown error FFFFFFFF Fix` | live, core |

Alexander Blade's original Script Hook is **not** installed
(it conflicts with V2). Community ScriptHookRDR2 .NET
(Nexus 70) was **not** observed in the game folder.

### Live gameplay mods

| Name | Purpose | Page | Method | Status |
|---|---|---|---|---|
| Rampage Trainer 1.6.9 | In-game trainer, also used as a harmless ASI smoke test early on. | [Nexus 233](https://www.nexusmods.com/reddeadredemption2/mods/233) | `Rampage.asi` + `RampageFiles/` | live |
| Rampage Trainer Russian translation (`Russian.xml` by malinink) | Russian UI for Rampage. | [Nexus 9742](https://www.nexusmods.com/reddeadredemption2/mods/9742) | `RampageFiles/Language/Russian.xml` | live |
| Basic Needs Final Cut | Survival needs. Planning catalog lists v2.6; confirm the installed file if needed (**TODO**). | [Nexus 322](https://www.nexusmods.com/reddeadredemption2/mods/322) | `Needs.asi`, `needs.ini` | live |
| Basic Needs Russian translation | Russian text for Needs. Already present by 2026-11-04. | [Nexus 2394](https://www.nexusmods.com/reddeadredemption2/mods/2394) | translation files used with Needs | live |
| Injuries Overhaul | Injury system. Only `Injury.asi` / `.ini` / `.dat` were kept. | [Nexus 422](https://www.nexusmods.com/reddeadredemption2/mods/422) | ASI in the game folder | live |
| Companion System v1.1 | Companion gameplay. | [Nexus 1065](https://www.nexusmods.com/reddeadredemption2/mods/1065) | `Companion.asi` / `.ini` | live |
| Companion System Relationship Fix | LML package `companion_system` that replaces `relationships.meta`. First in LoadOrder. Whether it ships with 1065 or has its own page is **TODO**. | **TODO** if separate from 1065 | LML | live |
| Automatic Greet Replies | NPC greet replies. File on disk: `AutoGreet1.1.asi`. | [Nexus 452](https://www.nexusmods.com/reddeadredemption2/mods/452) | ASI in the game folder | live |
| Camp Anywhere | Place a camp away from vanilla camp spots. | [Nexus 1117](https://www.nexusmods.com/reddeadredemption2/mods/1117) | `CampAnywhere.asi` / `.ini` | live |
| Consistent Timeflow and Custom Timescale | Time flow. | [Nexus 798](https://www.nexusmods.com/reddeadredemption2/mods/798) | `ConsistentTimeflow.asi` / `.ini` | live |
| Cut Dialogue Restoration and Enhancement 2.1 | Restores and enhances cut dialogue. | [Nexus 308](https://www.nexusmods.com/reddeadredemption2/mods/308) | `CutDialogueRestorationandEnhancement2.1.asi` | live |
| First Person Walk Fix | First-person movement fix. | [Nexus 392](https://www.nexusmods.com/reddeadredemption2/mods/392) | `FirstPersonWalkFix.asi` | live |
| `epilogue_hair.asi` | Hair-related ASI present in the epilogue build. | **TODO** (Nexus page not identified) | ASI in the game folder | live |
| Online Content Unlocker 3.0 | Unlocks selected online content for story mode; required by Catalogue Improvements in this block. | [Nexus 1688](https://www.nexusmods.com/reddeadredemption2/mods/1688) | LML folder `Online Content Unlocker` | live |
| Catalogue Improvements | Catalogue / player item improvements. Root ASI files found: `ci_player_components.asi`, `ci_player_outfits.asi`, `ci_player_weapons.asi`. Planning catalog lists v1.3 (**TODO** to confirm). One note said "4 ASIs"; only three appear in inventories. | [Nexus 5440](https://www.nexusmods.com/reddeadredemption2/mods/5440) | LML + ASI | live |
| 1899 Economy Overhaul 7.2 (CI version) | Economy overhaul, compatible with Catalogue Improvements. Logging left on. Taxes Jobs pay at 50% (accepted). | [Nexus 9116](https://www.nexusmods.com/reddeadredemption2/mods/9116) | LML folder + `1899EconomyOverhaul.asi` / `.ini` | live |
| Immersive Scenarios Final-V2.1 | World scenarios (sitting, leaning, work animations, and so on). Two broken `FileReplacement` blocks removed; Russian prompts applied. | [Nexus 1889](https://www.nexusmods.com/reddeadredemption2/mods/1889) | LML folder `Immersive Scenarios` | live |
| Ambient Random Events v0.9 | Random world events (bounties, brawls, shootouts). Author: crossed99. | [Nexus 2842](https://www.nexusmods.com/reddeadredemption2/mods/2842) | `AmbientRandomEvents.asi` | live |
| Stagecoaches Restored v1.3 | Usable stagecoach lines. `Language=ru`, `ArthurWesternStations=false`. Registers two ScriptHook threads. | [Nexus 10390](https://www.nexusmods.com/reddeadredemption2/mods/10390) | `stagecoaches_restored.asi` + ini in the game folder | live |
| NPC Makeover Project v2.5 | Pedestrian appearance pack, last in LML LoadOrder. One missing-folder line removed from `install.xml`. An optional add-on `.txt` fix is still undecided. | [Nexus 1944](https://www.nexusmods.com/reddeadredemption2/mods/1944) | LML folder `NPC Makeover Project` | live |
| Jobs – Expanded and Enhanced v1.0.3 | Six jobs (`JobsBase.asi`, `JobsRe.asi`, `Jobs/`). `DirectPayments=0`, `SalaryMultiplier=1`, `ShowNotifications=1`. | [Nexus 2383](https://www.nexusmods.com/reddeadredemption2/mods/2383) | ASI + `Jobs/` in the game folder | live |
| Jobs E&E Russian translation v1.1 | Russian job UI. Kept as reviewed `Lang.dat` only; job configs left in English. | [Nexus 2392](https://www.nexusmods.com/reddeadredemption2/mods/2392) | `Lang.dat` only | live |

### Installed, then taken out

| Name | Purpose | Page | Method | Status |
|---|---|---|---|---|
| Herbalist v1.0 | Higher herb yields (duplicate loot copies only). Passed static audit, then caused a launch crash. | [Nexus 1457](https://www.nexusmods.com/reddeadredemption2/mods/1457) | LML folder `Herbalist` (moved out of `lml`) | disabled 2026-11-20 |
| Playable Piano | Piano in saloons. Removed from the game root when Immersive Scenarios was installed. | [Nexus 307](https://www.nexusmods.com/reddeadredemption2/mods/307) | was `PlayablePiano.asi` in the game folder | disabled 2026-11-05 |
| Horse's Needs | Horse survival needs. | [Nexus 389](https://www.nexusmods.com/reddeadredemption2/mods/389) | ASI; moved to `removed_horseNeeds` | removed before 2026-11-04 |

## Load order

LML LoadOrder from the last known-good `mods.xml` (the
`before_HERB1457` restore, after NPC Makeover and before
Herbalist). Later entries override earlier ones. A sanitized
copy is in [samples/mods.xml](samples/mods.xml).

1. `companion_system` (Companion System Relationship Fix)
2. `Unknown error FFFFFFFF Fix`
3. `Catalogue Improvements`
4. `Online Content Unlocker`
5. `1899 Economy Overhaul`
6. `Immersive Scenarios`
7. `NPC Makeover Project`

ASI files in the game folder are loaded by the ASI loader and
ScriptHook. They do not appear in `mods.xml`. The ScriptHook
start order from the 2026-11-21 baseline session is recorded in
[samples/asi-load-list.txt](samples/asi-load-list.txt).
`vfs.asi` is the LML plugin and is not a ScriptHook script
thread. `stagecoaches_restored.asi` starts two threads.

## Staged install and backups

Mods go in one named stage at a time. The working rules:

1. Static audit of the archive (hashes, file list, overlaps with
   the current tree, default configs).
2. Review with ChatGPT before the game is launched (see the
   next section). Install only after explicit approval.
3. Backup under `<backup root>/before_<stage>` — files the stage
   will add or change, plus `lml/mods.xml` when the load order
   changes. Test logs go in `_logs_<stage>`.
4. Do not overwrite the core: ScriptHook, `dinput8.dll`,
   LML / `vfs.asi`, `nvngx_dlss.dll`, FFFFFFFF Fix.
5. Prefer adding files. Record any intentional edit to
   `install.xml` or a translation file.
6. In-game test, including save → menu → load. Keep or roll
   back from the stage backup according to the verdict.

A full hashed restore point,
`restore_point_Ultimate_2026-11-15` (2680 files, 787 MB), was
taken before Jobs E&E. It does not include Jobs, the Jobs
translation, or Herbalist.

Step-by-step commands and rollback notes:
[docs/INSTALL.md](docs/INSTALL.md).
Dated stages: [docs/CHANGELOG.md](docs/CHANGELOG.md).

## AI-assisted review workflow

Every change in this project was reviewed before launch:

1. An assistant prepared a static audit: archive hashes, file
   trees, overlap tables, intended `install.xml` edits, and a
   written install plan. The real files (logs, `mods.xml`,
   configs, screenshots) were attached, not only a text
   summary.
2. That packet was sent to ChatGPT with reasoning set to
   **High**. The High setting was requested from 2026-11-14
   onward; the composer falls back to Medium after a page
   reload, so the page was not reloaded after selecting High.
3. The game was launched only after that review **and** an
   explicit approval from the player.
4. After the in-game test, logs were collected and sent back
   for a keep-or-rollback verdict. Fixes were not applied
   without approval.

This is a review loop, not an unsupervised installer.

## Troubleshooting

### 2026-11-20 — launch crash after Herbalist

- **When:** first launch after Herbalist 1457 was added last in
  LoadOrder.
- **Symptom:** crash during initial loading.
  Fault offset `RDR2+0x6bf432a`, exception `0xc0000005`.
  LML CrashGuard recorded the crash in `vfs.log`.
- **Review:** ChatGPT High recommended HOLD option (b).
- **Action (approved):** `lml/Herbalist` moved to
  `diag_HERB1457_disabled` under the backup root; `mods.xml`
  restored from `before_HERB1457`. The `lml` tree matched the
  pre-install snapshot (2483 files, no hash differences).
  Saves were not altered.
- **Follow-up:** no new installs until a baseline without
  Herbalist was run.

### 2026-11-21 — save/load crash on the no-Herbalist baseline

- **When:** same build as 2026-11-17, with Herbalist already
  out.
- **What worked:** the game launched, the story save loaded,
  and play was normal.
- **What failed:** after saving and loading that save from the
  menu, the session looked normal, then crashed about four
  seconds after ScriptHook logged "Save game reload in
  progress, reloading scripts..." and restarted the same ASI
  set (including two threads for Stagecoaches Restored).
- **Symptom:** Windows Application Error, faulting module
  `ntdll.dll`, exception `0xc0000374` (heap corruption).
  `vfs.log` had no CrashGuard ERROR this time.
- **Why it is treated as a different bug:** the 2026-11-20
  crash happened during the first load, with Herbalist in the
  tree, and was an access violation caught by CrashGuard. This
  one happened after a successful session, on save/load, with
  Herbalist gone, and was heap corruption in `ntdll.dll`.
- **Comparison:** a save/load with the same kind of script
  reload had succeeded during the Jobs E&E after-test on
  2026-11-15.
- **State:** logs were sent to ChatGPT High. The player was
  asked not to enter the game until that reply. As of the last
  notes this journal still has, the build is in **DIAGNOSTIC
  HOLD**: Herbalist stays disabled, no new mods, and a repeated
  save → load check is still owed.

Known log noise that was already treated as baseline, not as
new errors: a `modloader.asi` error 126 from the ASI loader; LML
folder-name false positives on "Unknown error FFFFFFFF Fix";
Immersive Scenarios "Experimental overwrite" warnings
(including `emeraldranch.ymt` and Valentine scene files); and
ScriptHook's "Failed to find any scripts in the folder:
scripts/".

## Performance

Written settings for this machine (RTX 2060 6 GB, 1080p, target
a sharp picture at about 50–60 FPS). Whether the live
`system.xml` still matches this sheet is **TODO** to confirm
in-game.

- API: Vulkan. Resolution scaling off. NVIDIA DLSS off. AMD
  FSR 2 off. TAA High (main anti-softness setting), FXAA off,
  MSAA off. TAA sharpening about one-third of the slider.
  Motion blur off.
- Textures Ultra, anisotropic filter X16, terrain textures
  Ultra, decals Ultra, trees High, tree tessellation off,
  geometry LOD about three-quarters, grass detail about half,
  fur Medium.
- Lighting High, global illumination Ultra, shadows High,
  distant shadows High, soft shadows High, long shadows on,
  grass shadows Medium, SSAO Medium, full-screen SSAO off.
- Reflections Medium, mirrors Medium, water quality custom
  (refraction and reflections Medium, water physics about
  one-third), volumetric extras mostly Medium with far
  volumetrics High, high-detail light shafts off, particles
  Medium.

If the image is still soft, the note says to raise TAA
sharpening slightly, not past halfway (white halos), or to use
a modest NVIDIA Control Panel image-sharpening value around
0.5. If FPS drops below about 45 in forest or town, lower
grass detail first, then far volumetrics to Medium, then
shadows to Medium, then geometry LOD.

These notes and the core `nvngx_dlss.dll` file can disagree
(the sheet says DLSS off; a replaced DLSS library is still
protected as core). Do not change either until that is checked
on the machine.

## Roadmap

1. Close **DIAGNOSTIC HOLD**: repeat save → menu → load on the
   no-Herbalist baseline, keep the logs, and only then decide
   whether Herbalist stays out for good.
2. Decide on the optional `NPC_Makeover_Addons` readme `.txt`
   fix (still needs approval; not applied).
3. Keep growing the current build one reviewed stage at a
   time. A separate CityLife profile is not planned.
4. Extended Player Animations (Nexus 1420) remains deferred.
5. Business Empire (Nexus 10657) remains experimental and is
   not installed.
6. Functional Emerald Ranch Saloon (Nexus 6114) stays skipped
   because of the `emeraldranch.ymt` overlap with Immersive
   Scenarios.
7. Playable Piano (Nexus 307) is still in the
   `before_IS1889` backup; bringing it back would be a new
   reviewed stage.
8. Phase 5G graphics and season packs from the planning
   catalog were not started (6 GB VRAM). No list of those
   packs is treated as a commitment here.

## Credits and disclaimer

Red Dead Redemption 2 is © Rockstar Games / Take-Two
Interactive. All mods belong to their authors and are linked
above so they can be downloaded from the official pages. This
repository redistributes none of those files and is not
affiliated with the authors, Nexus Mods, rdr2mods.com, or
Rockstar.

The MIT license in `LICENSE` covers only this documentation.

Install and run third-party code at your own risk. Keep your
own backups. This journal describes one personal setup on one
PC; it is not a guaranteed compatible pack.
