# Install process

This is how the live build on the install PC was put together. It
is a process document, not a package. Download every mod from its
official page (links are in the README). This repository does not
and will not contain mod binaries, assets, or redistributed text
from those mods.

Replace `<RDR2 folder>` with the Steam game directory,
`<backup root>` with the backup directory, and
`<mod archives>` with the folder where downloaded archives are
kept. Do not put archives on a small system drive and leave them
there.

Game recorded here: Red Dead Redemption 2 **1.0.1491.50** (Steam).

## 1. Preconditions

1. Finish or use a post-game save you are willing to test with.
   This build is played in the epilogue as John Marston on a
   personal story save — not a downloaded start-save from Nexus.
2. Close RDR2, PlayRDR2, and the Rockstar Launcher before any
   file change.
3. Create `<backup root>` once, then a dated `before_<stage>`
   folder before every stage (copy of files that stage will
   touch, plus `lml/mods.xml` when the load order changes).
4. Keep a written inventory of root `.asi` / `.ini` files and of
   `lml/mods.xml` (a SHA256 of `mods.xml` is enough to notice
   drift).

## 2. Core, in this order

Install these first. After they are in place, **never overwrite**
them in later stages:

- `ScriptHookRDR2.dll` (ScriptHookRDR2 V2, Nexus 1472)
- `dinput8.dll` (Ultimate ASI Loader; 10.0.2 was used here)
- Lenny's Mod Loader: `vfs.asi`, the `lml` folder, `lml.ini`, and
  the ModManager libraries
- `nvngx_dlss.dll` (a replaced copy is treated as core in this
  build; its exact source is **TODO**)
- Syyyke's Unknown Error FFFFFFFF Fix (Nexus 5238), LML folder
  `Unknown error FFFFFFFF Fix`

Do not install Alexander Blade's original Script Hook next to V2.
Do not replace `vfs.asi` with Sir Joseph's LML Startup Crash Fix
unless you deliberately start a new, reviewed stage for it — this
build kept stock LML.

Set `ScriptHookConfig.ini` `Overlay=false` (the setting used with
this ASI set).

Launch the game once after the core is in, confirm a
`ScriptHookRDR2.log` is created, then take a backup
(`before_1B` or equivalent).

## 3. One stage at a time

Later mods were added in named stages (see `CHANGELOG.md`). The
rules that were actually followed:

1. **Static audit first.** Hash the archive, list every file,
   compare `install.xml` / GamePaths / root `.asi` names against
   what is already installed, and note config defaults.
2. **Review before launch.** Send the audit, `mods.xml`, configs,
   and later the logs to a second reviewer (in this project,
   ChatGPT with reasoning set to High, with the real files
   attached, not just a summary). Do not launch until that review
   and an explicit user approval.
3. **Backup.** Create `<backup root>/before_<stage>` covering
   every file the stage will add or edit, plus saves if the stage
   can touch them.
4. **Install only what was approved.** Prefer adding files over
   overwriting them. Do not touch the core files listed above.
5. **Patch on purpose, and record the patch.** Examples that were
   actually made:
   - Immersive Scenarios: two broken `FileReplacement` blocks
     removed; Russian `prompts.gxt2` applied.
   - NPC Makeover Project: one missing-folder `StreamingFiles`
     line removed from `install.xml`.
   - Jobs Russian translation: only `Lang.dat` used, after a
     manual review of the strings.
6. **Load order.** LML mods are appended last unless a review
   says otherwise. Later entries override earlier ones. ASI mods
   in the game root are started by ScriptHook / the ASI loader
   and do not appear in `mods.xml`.
7. **In-game test.** Typical checks used here: reach the story
   save, confirm the new feature, watch `ScriptHookRDR2.log`,
   `DINPUT8.log`, `vfs.log`, and `ModManager.log` for new errors,
   play for a stretch, then **save, exit to the menu, and load
   again**. Keep logs in `_logs_<stage>`.
8. **Verdict.** Keep the stage only after PASS (or PASS WITH
   NOTES) plus user OK. Otherwise roll back from `before_<stage>`.

## 4. Where files go

| Kind | Destination |
|---|---|
| ScriptHook, ASI loader, LML, DLSS DLL | `<RDR2 folder>` (core) |
| Gameplay `.asi` / `.ini` / `.dat` | `<RDR2 folder>` unless the author says otherwise |
| LML packs | `<RDR2 folder>/lml/<Mod folder>/` plus an entry in `mods.xml` |
| Rampage language file | `RampageFiles/Language/` |
| Jobs E&E | `JobsBase.asi`, `JobsRe.asi`, and the `Jobs/` folder in the game root |
| Stagecoaches Restored | `stagecoaches_restored.asi` and `Stagecoaches Restored.ini` in the game root |

A sanitized `mods.xml` and the ASI list from a later session are
in `samples/`.

## 5. Recorded config choices

Only settings that were actually recorded:

- 1899 Economy Overhaul: `EnableLogging=1` left on.
- Jobs E&E: `DirectPayments=0`, `SalaryMultiplier=1`,
  `ShowNotifications=1`; all six jobs enabled. Economy's 50% tax
  on job pay was accepted.
- Jobs Russian translation: `Lang.dat` only; job config files
  left in English.
- Stagecoaches Restored: `Language=ru`,
  `ArthurWesternStations=false`.
- Immersive Scenarios: Russian prompts applied; Playable Piano
  taken out of the game root for that stage.
- Herbalist (later disabled): higher herb yields approved as
  duplicate loot copies only; nothing removed from the vanilla
  table.

## 6. Rollback

1. Close the game and the launcher.
2. Restore the files in `<backup root>/before_<stage>`.
3. If the stage added an LML folder, delete that folder and
   restore `mods.xml` from the same backup (do not leave a stale
   folder in `lml` after removing it from the load order).
4. If a later restore point exists, the
   `restore_point_Ultimate_2026-11-15` snapshot is the last full
   hashed copy taken before Jobs E&E and Herbalist. It does not
   include those later stages.
5. Steam "verify integrity" can restore vanilla `.rpf` files; it
   will not reconstruct a custom `lml` tree. Re-copy mods from
   backup afterwards if you use it.

## 7. Current hold

As of the last entry in this journal the build is in
**DIAGNOSTIC HOLD** (see the README troubleshooting section and
the 2026-11-20 / 2026-11-21 changelog entries):

- Herbalist stays out of `lml`.
- Do not install new mods.
- Repeat a save → menu → load test on the no-Herbalist baseline
  and record the result before changing anything else.
