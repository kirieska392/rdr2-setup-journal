# Changelog

Dates below are calendar days for the install machine. Exact clock
times are omitted because some session notes used a different
offset than Asia/Almaty (UTC+5). Versions and verdicts are taken
from install notes and later reviews. Entries marked **TODO** are
things this journal does not record precisely.

Status abbreviations:

- **KEEP** — in-game test rated PASS WITH NOTES, kept installed
- **PRESENT** — found in the game folder by the given date; the
  exact install day was not recorded in these notes
- **REMOVED** / **DISABLED** — taken out of the live build
- **DEFERRED** — reviewed or discussed, not installed
- **HOLD** — no new installs until the diagnostic is closed

## 2026-10-31

- Backup root for this project was created (`RDR2_Backup_2026-10-31`).
  Later stage backups are stored as `before_<stage>` folders under
  that root, with matching `_logs_*` folders for test logs.
- `asiloader.log` from this date is the last write recorded in later
  notes (Ultimate ASI Loader 10.0.2).

## By 2026-11-04 — core and phase 2 already in place

Phase 2 was treated as done on this day, after a few leftover
decisions. The following were already in the live build. Exact
install dates for most of them are **TODO**.

### Core (never overwritten later)

| Item | Notes |
|---|---|
| Red Dead Redemption 2 1.0.1491.50 (Steam) | Game version recorded on the install PC |
| ScriptHookRDR2 V2 (Nexus 1472, package 2.0) | `ScriptHookRDR2.dll`. Logs identify the hook as "Version: 1.9 Tester", build 16 Jul 2024. `ScriptHookConfig.ini` has `Overlay=false`. Do not install Alexander Blade's original Script Hook alongside it. |
| Ultimate ASI Loader 10.0.2 | `dinput8.dll`. Official download page **TODO**. |
| Lenny's Mod Loader | `vfs.asi`, `lml/`, `lml.ini`, ModManager libraries. Installed as stock LML, without Sir Joseph's LML Startup Crash Fix (Nexus 8928). |
| Replaced `nvngx_dlss.dll` | Treated as core. Source of the replacement file **TODO**. |
| Syyyke's Unknown Error FFFFFFFF Fix (Nexus 5238) | LML folder `Unknown error FFFFFFFF Fix`. Catalog version "FINAL"; confirm installed revision if needed (**TODO**). |

### Phase 2 gameplay mods already present

| Stage / item | Notes |
|---|---|
| Rampage Trainer 1.6.9 (Nexus 233) | Stage 2N, then used as the trainer in later tests |
| Rampage Russian translation (Nexus 9742, `Russian.xml` by malinink) | Stage **2N-RU**, installed 2026-11-04. Backup `before_2N-RU` (of `Settings.json`). File placed in `RampageFiles/Language`. **KEEP**. |
| Basic Needs Final Cut (Nexus 322) plus Russian translation (Nexus 2394) | Already installed as of 2026-11-04 (`Needs.asi`, `needs.ini`). Planning catalog lists Needs 2.6. |
| Injuries Overhaul (Nexus 422) | Stage **2K**. Only `Injury.asi` / `.ini` / `.dat`. Backup `before_2K`. **KEEP**. |
| Companion System v1.1 (Nexus 1065) | Stage **2L**. Backup `before_2L`. Reviewed after a `relationships.meta` diff. LML package `companion_system` (display name "Companion System Relationship Fix") was already first in LoadOrder by this date. Whether that LML folder is shipped with 1065 or comes from a separate page is **TODO**. **KEEP**. |
| Automatic Greet Replies (file `AutoGreet1.1.asi`; Nexus 452 in the planning catalog) | **PRESENT** |
| Camp Anywhere (Nexus 1117 in the planning catalog) | **PRESENT** |
| Consistent Timeflow and Custom Timescale (Nexus 798 in the planning catalog) | **PRESENT** |
| Cut Dialogue Restoration and Enhancement 2.1 (Nexus 308) | **PRESENT** (`CutDialogueRestorationandEnhancement2.1.asi`) |
| First Person Walk Fix (Nexus 392 in the planning catalog) | **PRESENT** |
| `epilogue_hair.asi` | **PRESENT**. Nexus page **TODO** (not identified in the notes). |
| Playable Piano (Nexus 307) | Was in the game root at this point; disabled the next day (see 2026-11-05). |
| Horse's Needs (Nexus 389) | **REMOVED** earlier, to `removed_horseNeeds` under the backup root. Not part of the live build. |

### Decisions on 2026-11-04

- Stage **2L-RU** (Companion System Russian translation that would
  replace `Companion.asi`) was **skipped** — the English text was
  considered simple enough.
- Functional Emerald Ranch Saloon (Nexus 6114) was **skipped** as
  optional and high-risk (`emeraldranch.ymt` overlap with Immersive
  Scenarios, Nexus 1889).
- Extended Player Animations (Nexus 1420, "EPA") was **DEFERRED**.
- Phase 3 started the same day.

## 2026-11-04 — phase 3C, catalog block

Block **3C** (`catalog_sp`) installed and closed **KEEP**, with no
manual merge required:

1. Online Content Unlocker 3.0 (Nexus 1688) into
   `lml/Online Content Unlocker`
2. Catalogue Improvements (Nexus 5440) — LML folder plus three
  root ASI files found in later inventories:
  `ci_player_components.asi`, `ci_player_outfits.asi`,
  `ci_player_weapons.asi`. One later note said "4 ASIs"; only
  these three appear in root listings (**TODO** to confirm whether
  a fourth file existed).
3. 1899 Economy Overhaul 7.2, CI-compatible version (Nexus 9116),
   last among this group in LoadOrder.
   `EnableLogging=1` was left on.

Resulting LML LoadOrder after 3C:

`companion_system` → `Unknown error FFFFFFFF Fix` →
`Catalogue Improvements` → `Online Content Unlocker` →
`1899 Economy Overhaul`

## 2026-11-05 — Immersive Scenarios, then Ambient Random Events

- **Immersive Scenarios** (Nexus 1889, Final-V2.1) installed into
  `lml/Immersive Scenarios`. Backup `before_IS1889`.
  - Two broken `FileReplacement` blocks were removed from
    `install.xml` (`hennigansstead_macfarlanes_ranch`,
    `rigsstation`).
  - Russian `prompts.gxt2` from the official RU translation pack
    was applied.
  - `PlayablePiano.asi` was moved out of the game root into the
    `before_IS1889` backup (temporarily disabled). No `.ini` for
    it existed.
  - Appended last in LoadOrder. In-game test **KEEP**.
- **Ambient Random Events** (Nexus 2842, v0.9, author crossed99)
  installed as a single file, `AmbientRandomEvents.asi`, in the
  game root. Backup `before_ARE2842`. `mods.xml` was not edited.

## 2026-11-14 — Stagecoaches Restored, then NPC Makeover

- **Stagecoaches Restored** (Nexus 10390, v1.3) installed to the
  game root (`stagecoaches_restored.asi` and
  `Stagecoaches Restored.ini`). Backup `before_SR10390`.
  Settings: `Language=ru`, `ArthurWesternStations=false`.
  In-game Russian UI and ride test: **KEEP**.
- **NPC Makeover Project** (Nexus 1944, v2.5) installed into
  `lml/NPC Makeover Project`, last in LoadOrder after Immersive
  Scenarios. Backup `before_NPC1944`.
  - The Pickelhaube `StreamingFiles` line was removed from
    `install.xml` because that folder is absent in the pack.
  - `metapeds.ymt` and `pedhealth.meta` were copied unmodified.
  - An optional readme `.txt` fix in `NPC_Makeover_Addons` was
    **not** applied and still needs a decision (**TODO**).
  - Toast's Restored Pedestrian Pack (Nexus 1862) was audited for
    overlap and was **not** installed.
  - In-game test: **KEEP**.

LoadOrder after this day (and the last known-good LML state):

`companion_system` → `Unknown error FFFFFFFF Fix` →
`Catalogue Improvements` → `Online Content Unlocker` →
`1899 Economy Overhaul` → `Immersive Scenarios` →
`NPC Makeover Project`

## 2026-11-15 — Ultimate restore point, then Jobs E&E

- Restore point `restore_point_Ultimate_2026-11-15` was taken
  while the game and launcher were closed: 2680 files, 787 MB,
  hashes verified. This snapshot does **not** include later Jobs
  or Herbalist files.
- The user approved growing this "Ultimate" build one stage at a
  time. A separate CityLife profile was not created. Profile
  switching is not part of this journal. Business Empire
  (Nexus 10657) remains experimental and is not installed.
- **Jobs – Expanded and Enhanced** (Nexus 2383, v1.0.3) installed
  to the game root: `JobsBase.asi`, `JobsRe.asi`, and the `Jobs/`
  folder. Backup `before_Jobs2383`. `mods.xml` unchanged.
  Settings left at `DirectPayments=0`, `SalaryMultiplier=1`,
  `ShowNotifications=1`; all six jobs enabled. Russian `Lang.dat`
  was not added yet.
  - Tests included Dock Worker, Chauffeur together with
    Stagecoaches Restored, and an uncollected-payment save/load.
  - 1899 Economy Overhaul taxing job pay at 50% was accepted.
  - **KEEP**. A later note records a clean save/load with script
    reload during the Jobs after-test (used as a comparison log
    on 2026-11-21).

## 2026-11-17 — Jobs Russian text, then Herbalist

- **Jobs E&E Russian translation** (Nexus 2392, v1.1) approved and
  kept as `Lang.dat` only (reviewed file, 16 values corrected).
  Job config `.dat` files were left in English: Taxi destinations
  may be internal keys, and Wagon Protection had an empty
  `job_description`. In-game test: 41 lines loaded, Wagon
  Protection paid once, full Russian text. **KEEP**.
- **Herbalist** (Nexus 1457, v1.0) passed a static audit (READY
  FOR INSTALL) after a vanilla `loot_table_herb.meta` export and
  approval of higher herb yields (duplicate loot copies only;
  nothing removed). Installed into `lml/Herbalist`, last in
  LoadOrder after NPC Makeover Project. Backup `before_HERB1457`.
  Not yet crash-tested in-game on this day.

## 2026-11-20 — launch crash; Herbalist disabled

- First launch after Herbalist crashed during initial loading:
  fault `RDR2+0x6bf432a`, exception `0xc0000005`. CrashGuard in
  `vfs.log` caught it. Logs: `_logs_HERB1457/crash_2026-11-20`.
- ChatGPT (High reasoning) recommended HOLD option (b).
- With user approval, `lml/Herbalist` was moved to
  `diag_HERB1457_disabled` under the backup root, and `mods.xml`
  was restored from `before_HERB1457`. The `lml` tree matched the
  pre-install snapshot (2483 files, 0 hash differences).
- No new installs until a clean baseline without Herbalist.

## 2026-11-21 — baseline save/load crash; DIAGNOSTIC HOLD

- No-Herbalist baseline: the game launched, the story save
  loaded, and play was normal.
- After saving and reloading from the menu, the session crashed
  about four seconds after ScriptHook restarted the mod scripts.
  Windows Application Error: `ntdll.dll`, exception `0xc0000374`
  (heap corruption). `vfs.log` had no CrashGuard ERROR this time.
- This crash is different from the 2026-11-20 launch crash.
  Logs: `_logs_HERB1457/baseline_crash_2026-11-21`, sent to
  ChatGPT High. The user was asked not to enter the game until
  that review came back.
- As of the last notes in this journal (still current in early
  December 2026), the build remains in **DIAGNOSTIC HOLD**:
  Herbalist stays disabled, no new mods, waiting for a repeated
  save/load check and a review verdict.

## Not in the live build (recorded decisions)

| Item | Status |
|---|---|
| Alexander Blade Script Hook (dev-c) | Not installed; mutually exclusive with V2 |
| Community ScriptHookRDR2 .NET (Nexus 70) | Not observed in the game folder |
| Sir Joseph's LML Startup Crash Fix (Nexus 8928) | Not used; stock `vfs.asi` kept |
| Horse's Needs (Nexus 389) | Removed |
| Playable Piano (Nexus 307) | Disabled 2026-11-05 (held in `before_IS1889`) |
| Functional Emerald Ranch Saloon (Nexus 6114) | Skipped |
| Companion System Russian translation | Skipped |
| Toast's Restored Pedestrian Pack (Nexus 1862) | Audited, not installed |
| Extended Player Animations (Nexus 1420) | Deferred |
| Business Empire (Nexus 10657) | Experimental; not installed |
| Herbalist (Nexus 1457) | Installed 2026-11-17, disabled 2026-11-20 |
| Planned phase 5G graphics / season packs | Not started (planning catalog only; 6 GB VRAM) |
