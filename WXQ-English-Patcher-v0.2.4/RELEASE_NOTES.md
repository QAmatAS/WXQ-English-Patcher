# Release Notes — wxq-patcher v0.2.4

Date: 2026-12-31
Target: PC client of *王者万象棋* / *Honor of Kings: Ace* **2.3.0.1** (rev 895582; also works on 2.2.1.2 rev 889920)
Platform: Windows x64 only

Patch developed by **QAmatAS** — [GitHub](https://github.com/QAmatAS) · [Instagram](https://instagram.com/q.atha) · [Donate / Saweria](https://saweria.co/HoneyOTU)

> **Status: private/local-use release candidate.** Read `DISCLAIMER.md` first —
> it covers anti-cheat/ToS risk, backup/restore instructions, known limitations
> and the catalog provenance gate.

## Downloads / artifacts

| Artifact | Size | SHA-256 |
|---|---|---|
| `WXQ-English-Patcher.exe` (onefile GUI + CLI) | 36,233,482 bytes | `f7cf4f651c6880c8ef1e8025c973d34dbc0b45dc40fd9af933b2c804c2b24a73` |
| `catalog/catalog.json.gz` (bundled in EXE) | 4,312,201 bytes gz | `a386023a753f6b8283982998ae6843d1d9a113be36c83bc7a5ec0893fbfd0b8f` |
| `release/WXQ-English-Patcher-v0.2.4.zip` | share bundle (EXE + docs + checksums) | see `SHA256SUMS.txt` / final report |

## Changes in v0.2.4 — catalog update for game 2.3.0.1 (rev 895582)

- Re-ran the weekly-update workflow on the Dec 31 game update (2.2.1.2 →
  **2.3.0.1**, rev 895582; 379 packages, 805,958 records, 567,383 CJK):
  - Inventory against the reference baseline: **770 distinct uncovered strings**
    (367 retained + **403 new**, with 10 old strings removed). New content includes
    the *Zanmeng Loopy* (Loopy) crossover event/UI text, new cards/hero/talent
    descriptions, story entries and updated UI strings. All 770 translated and
    validated in `catalog_build/phase2_zh_en.json` (0 failures).
  - `build_catalog.py`: unique **52,419** (+393 net), table_hashes **708** (+2 new
    tables `90250C20C9810072` / `D43F839F717F836D`, both in package 1),
    english_updates 29,750, graphics **208**, source_rewrites 10.
  - Catalog SHA-256 `a386023a…fd0b8f`, 4,312,201 bytes gz / 17,165,833 bytes JSON.
- Coverage validation on official 2.3.0.1 (pristine shadow):
  567,383 / 567,383 CJK records matched, **0 uncovered**; 208/208 graphics
  applicable.
- **Packaged EXE end-to-end on a full temp copy of official 2.3.0.1**
  (packages 0, 1, 15, 20, 21, 1050016095): package 1 `inplace_slot_fit`
  **537/537**, package 15 151/151, package 20 1/1, package 21 1/1, package
  1050016095 55/55; graphics 208/208 applied; **0 CJK / 805,958 records**; all
  tracked file sizes unchanged; `0.db` and `LocalFileList.json` byte-identical;
  restore byte-identical for all packages.
- **Applied to the live game** (`D:\app\reg\WXQ`, status `update_detected` →
  `installed`): package 1 `inplace_slot_fit` 537/537, packages 15/20/21 patched
  in place, package 1050016095 carried forward (55 graphics already patched);
  live package 1 verified **0 CJK / 805,958 records**; old receipt superseded.
- Tests: 28/28 pass.
- No UI/engine changes in this release beyond updated expected catalog hash/counts
  and version. Existing v0.2.3 installs remain valid; run the new EXE →
  **Install English** to re-patch the 2.3.0.1 update in place (no restore needed).

## Changes in v0.2.3 — catalog update for game 2.2.1.2 (rev 889920)

- Re-ran the weekly-update workflow on the Dec 26 game update:
  - Inventory against the reference baseline: **377 distinct uncovered strings**
    (old 372 + **5 new**: two *Maple Leaf Dance* 35%/65% retention descriptions,
    two *Win 2 battles → 6 Energy* tooltips, and the *Ying Lu's Victory Incentive*
    6-Energy tooltip). All 377 translated/validated in
    `catalog_build/phase2_zh_en.json` (0 failures); added one consistency override
    for the existing *Victory Incentive +10 Energy* tooltip (was "Yingzheng").
  - `build_catalog.py`: unique **52,026** (+5), table_hashes 706, english_updates
    29,750, graphics **208** (+55 baseline payloads now matching official
    textures in package `1050016095`; 0 capacity-skipped), source_rewrites 10.
  - Catalog SHA-256 `5de6f17f…09955`, 4,283,323 bytes gz.
- Coverage validation on official 2.2.1.2 (pristine shadow):
  566,242 / 566,242 CJK records matched, **0 uncovered**; 208/208 graphics
  applicable.
- **Packaged EXE end-to-end on a full temp copy of official 2.2.1.2**
  (packages 0, 1, 15, 20, 21, 1050016095): package 1 `inplace_slot_fit` 535/535,
  package 15 151/151, package 20 1/1, package 21 1/1, package 1050016095 55/55;
  graphics 208/208 applied; **0 CJK / 804,807 records**; all tracked file sizes
  unchanged; `0.db` and `LocalFileList.json` byte-identical; restore
  byte-identical for all packages.
- Tests: 28/28 pass.
- No UI/engine changes in this release beyond the v0.2.2 credits UI and updated
  expected catalog hash/counts. Existing v0.2.1/v0.2.2 installs remain valid;
  run the new EXE → **Install English** to re-patch the 2.2.1.2 update in place
  (no restore needed).

## Changes in v0.2.2 — developer credits UI

- Rearranged the GUI header into a two-column layout: title/subtitle on the left,
  **"PATCH DEVELOPER — QAmatAS"** (clickable GitHub link) on the right.
- Added a **"Developer links & support"** bar at the bottom with clickable links:
  - GitHub: `github.com/QAmatAS`
  - Instagram: `@q.atha  ·  instagram.com/q.atha`
  - Donate / support: `saweria.co/HoneyOTU`
- Window title now reads `WXQ English Patcher v0.2.2 — by QAmatAS`; log footer
  says `developed by QAmatAS`; `--help` lists the same developer links.
- Fixed `--help` crashing on non-UTF-8 Windows console code pages (help text is
  now ASCII-safe).
- Tests: 28/28 pass (new `tests/test_gui.py` verifies credits, link bindings,
  title and action buttons; synthetic fixture tests no longer fail when the real
  game is running).
- No installer/catalog behavior changes in this release — game patch engine and
  catalog (`7c7669d6…e4a3c`) are unchanged from v0.2.1. Existing v0.2.1 installs
  remain valid; replace the EXE to get the credited UI.

## Changes in v0.2.1 — launcher-compatible in-place patch (reference workflow)

- **Fixes the launcher "corrupted/edited file" detection** seen with v0.2.0.
  Root cause: v0.2.0 rebuilt package 1 with `VFS_BuildPackage`, changing
  `1_0.db` from 121,765,888 to 123,928,576 bytes and editing `0.db` +
  `LocalFileList.json`; the official launcher flagged `LocalFileList.json` and
  repaired the files. The reference patcher never changes those files because it
  keeps every package file's exact size.
- **Ported the reference patcher's in-place workflow:**
  - `_find_fit` with own-slot slack rebalancing and extra chunks inside the
    existing contiguous window (window end invariant);
  - preceding + global slot donation (`_plan_preceding_slot_donation`,
    `_merge_preceding_slot_donation_plans`, `_apply_preceding_slot_donations`);
  - shard position-index update for moved slots and insertion of new chunk
    slots (`find_slot_position_references`, `insert_slot_position_references`);
  - official `hash1` / `header_flags` + 32-byte index descriptor from the
    game's `VFS_BuildPackage`, written while preserving the shard selector;
  - native `QtsVFS.dll` mount/read-back verification of every replacement.
- **No launcher metadata edits:** `0.db` and `LocalFileList.json` are only
  updated when a package actually changes files/sizes (`full_rebuild` path).
  Normal in-place staging leaves both files byte-identical.
- **153/153 graphics now apply** (no `capacity_skipped`): slot donation also
  fixes the texture that previously did not fit its own slot.
- **Verified on a full temp copy of the pristine game** (packages 0, 1, 15, 20,
  21, 2.1 GB) with the packaged EXE: package 1 `inplace_slot_fit` 535/535,
  package 15 151/151, packages 20 and 21 1/1 each; 580,746 records translated,
  0 CJK / 804,807 records; every tracked file size unchanged; `0.db` and
  `LocalFileList.json` byte-identical; restore byte-identical for all packages.
  Also verified over a reference-patched package-1 copy (96/96 in-place, same
  sizes, metadata untouched, restore byte-identical). Details:
  `reports/LAUNCHER_COMPATIBILITY.md`.
- **Live state note:** the launcher's repair of the v0.2.0 install reverted the
  real game packages (1, 15, 20, 21) back to pristine; the old v0.2.0 receipt is
  stale (`our_state=update_detected`) and will be superseded automatically.
  Running the v0.2.1 EXE `--install` patches in place without changing package
  sizes or launcher metadata. The real `D:\app\reg\WXQ` was not modified by this
  release work.
- 26/26 tests pass (new slot-donation and position-index unit tests).

## Changes in v0.2.0 — patch without restore + weekly game updates

- **No restore needed before patching.** `Install English` / `--install` now works
  directly on:
  - a clean install,
  - an install already patched by the reference patcher (removed the refusal),
  - an install patched by this tool after a weekly game update overwrote some or
    all patched files, and
  - an install that was just restored.
- **Weekly update flow:** after the launcher updates the game, `Check Files`
  shows `Game updated — re-patch needed` (`our_state=update_detected`,
  `needs_repatch=true`); click **Install English** and it re-translates the new
  build. Unknown/new Chinese text is preserved, known strings are translated, and
  zero CJK remains in the patched tables.
- **Smart backup chaining:** files still carrying our old patch inherit their
  true original backup from the previous receipt; files replaced by the game
  update use the new official file as baseline; still-patched files not restaged
  are carried forward. The previous receipt is marked `superseded` and its
  backup copies reclaimed, so weekly updates do not accumulate GBs of backups.
- **Restore semantics:** `Restore Files` reverts our latest install to the state
  before it. After re-patching over a game update this is the clean updated
  baseline (new official files + true originals for still-patched files); when
  installed over the reference patcher it is the reference-patched state, so the
  reference patcher can still be restored afterwards.
- **Catalog `source_rewrites` (10 entries):** exact live sources from the
  reference-patched game (7 English card descriptions containing Chinese
  placeholders) and older v0.1.x outputs map to the fixed English output, so one
  install pass cleans them up. Catalog counts stay 52,021 / 706 / 29,750 / 153.
- **Status/GUI/CLI:** new `our_state` (`installed`/`restored`/`update_detected`/
  `null`) and `needs_repatch`; GUI status messages for update-detected and
  reference-patched-ready states; CLI reports `patched over reference`,
  `re-patched over game update`, `carried forward N files`.
- 23/23 tests pass, including three new re-patch integration tests and two
  packaged-EXE end-to-end runs on a real-data copy (patch over reference-patched
  install: 2,247 records translated, 0 CJK / 804,807; restore byte-identical;
  simulated weekly update: re-patch without restore, 0 CJK, restore
  byte-identical to clean updated baseline). See `reports/REPATCH_UPDATES.md`.

## Changes in v0.1.2 (card check follow-up)

- **Zero Chinese characters in patched output.** Card-table verification on the
  pristine baseline: 681 tables parsed, 804,807 records checked, **0 records with
  any CJK character** (see `reports/PATCHED_CARD_CHECK.md`).
- The remaining CJK placeholder *names* in 5 card descriptions are now English too:
  - `{推演战术:-5}` → `{Deduction Tactics:-5}` (official English name)
  - `{推演高级战术:-10/-20}` → `{Deduction of Advanced Tactics:-10/-20}` (official English name)
  - `{推演超OSH:20}` → `{Super Deduction OSH:20}`
  - `{开奖回合:4/7/10}` → `{GachaOpenRound:4/7/10}`
  - (unused in the current build, translated for consistency: `{Energy740011:0}`,
    `{GreedCountThisRound:0}`, `{Energy740013:0}`)
  Applied by `build_catalog.py` via `placeholder_key_map` in
  `catalog_build/catalog_overrides.json` to both `unique` values and all 40
  `english_updates` targets. Validation now allows translating CJK placeholder
  names while preserving ASCII keys, defaults, inner tags and `|` alternatives.
- Catalog counts unchanged (52,021 / 706 / 29,750 / 153); validation confirms
  `cjk_left_in_outputs = 0`; version bumped to 0.1.2; EXE rebuilt.
- Corrected card list: the union of live card tables holds **118 distinct card
  strings** (18 card names + 100 effect/description/status strings); all covered
  by our catalog, 0 in our patched output.

## Changes in v0.1.1 (untranslated cards)

- **Untranslated cards fix.** The 372 strings missing from the reference catalog
  (including many cards such as *Tidal Duet*, *Gift of the Sea*, *Small Card
  Comeback Plan*, the *Pending* Supreme Decisions and the new *Fleeting* /
  *Triumph* descriptions) remain translated by our catalog; the reference-patched
  live game simply never had them.
- **CJK display text inside dynamic placeholders translated** for 5 cards:
  - *Recruitment Tactics* / *Advanced Recruitment Tactics*:
    `{bool_ResCardInfoDataBin_1391_13911_0:（未获得）|（已获得）}` →
    `{bool_ResCardInfoDataBin_1391_13911_0:(Not obtained)|(Obtained)}`
  - *Triumph* (1 and 2 rewards):
    `{bool_ResCardInfoDataBin_5341_53411_0:1能量|…转瞬…英雄牌}` →
    `{bool_ResCardInfoDataBin_5341_53411_0:1 Energy|…Fleeting… Hero Card}`
  - *Investment Gacha*: `{开奖回合:4/7/10回合中的某一}` → `{开奖回合:4/7/10}`
    (the placeholder name was translated to `GachaOpenRound` in v0.1.2).
- Catalog counts unchanged; validation extended to allow translating CJK display
  text inside `{key:default}` placeholders while preserving keys, inner markup and
  `|` alternatives.

## What's in the build

### Translation

- Catalog schema 1: **52,021** unique Chinese→English strings, **706** table
  hashes, **29,750** reviewed official-English updates, **153** verified graphics
  payloads.
- Phase 2 added 372 curated and validated translations for strings missing from
  the baseline. On the pristine fixture, 566,242 / 566,242 CJK-bearing records are
  covered (100%), including `ui.zh_cn.lang` with zero untranslated CJK records.
- Unknown Chinese text is always preserved as-is so future game updates can be
  re-patched without losing content.

### Patcher engine

- Pure-Python QTS package reader (LZ4) + protobuf `.lang` parser/serializer.
- In-place slot-fit repacking for tables and graphics using official chunk
  metadata from the game's `VFS_BuildPackage`; full package rebuild for package 1.
- Transactional install / restore / recover with per-file receipts and originals
  under `%LOCALAPPDATA%\WXQ English Patch\adaptive\`.
- Updates `0.db` package-1 hash record and `LocalFileList.json` file sizes; clears
  QtsVFS watchdog databases; native read-back verification through `QtsVFS.dll`.
- Refuses to patch while the game is running and refuses to overwrite a live
  installation made by the reference *Honor of Kings Ace English Patcher*.

### GUI and CLI

- Tkinter GUI: game folder auto-detect / browse, **Check Files**, **Install
  English**, **Restore Files**, **Recover & Clean Up**, live log, progress bar and
  counts (`translated`, `unknown`, `graphics`, `capacity_skipped`).
- `WXQ-English-Patcher.exe` flags:
  `--install`, `--restore`, `--status`, `--recover`, `--self-test`,
  `--verify-bundle`, `--game-dir`, `--catalog-dir`, `--json`, `--help`,
  `--version`. Launching with no arguments opens the GUI.
- Source mode: `python -m wxq_patcher` / `wxq-patcher.cmd` with the original
  subcommands plus read-only inspector commands (`list-packages`, `list-assets`,
  `dump-table`, `dump-lang`, `hash`, `inventory`).

## Validation summary

- 28 automated tests pass (`python -m unittest discover -s tests`, ~38 s), including GUI credit tests:
  catalog bundle + zero-CJK catalog output check, source rewrites, protobuf
  round-trip, translation rules (incl. placeholder display-text and
  placeholder-name translation), translate-table, graphics payload validation,
  metadata helpers, slot donation/position-index tests, and six synthetic-fixture
  integration tests (install→restore byte-identical, update simulation with
  unknown text preserved, pending recovery + tampered-restore refusal, re-patch
  after weekly update without restore, patch over reference-like state,
  carry-forward of still-patched files).
- Pristine coverage with the updated catalog: 566,242 / 566,242 CJK records
  matched, 0 uncovered CJK distinct sources, `ui.zh_cn.lang` 0 remaining.
- Patched-output card check: 0 CJK records in all 804,807 records (118 distinct
  card strings in the live card tables all translated).
- Packaged EXE checks for v0.2.4: `--version` → `wxq-patcher 0.2.4`;
  `--help` shows developer credits; `--verify-bundle` 8/8 PASS (catalog SHA-256
  `a386023a…fd0b8f`, 52,419 unique / 708 tables / 208 graphics, 208/208 graphics
  payloads); official 2.3.0.1 temp-copy E2E passed (above); v0.2.4 EXE applied
  to the live 2.3.0.1 game (`installed=true`, live package 1 0 CJK / 805,958).
  Earlier v0.2.1/v0.2.3 temp-copy checks still apply: full pristine package set
  in-place with unchanged sizes, `0.db`/`LocalFileList.json` untouched, restore
  byte-identical.
- Earlier v0.2.0 checks still apply to the re-patch/update engine: simulated
  weekly update → re-patch without restore → 0 CJK, restore byte-identical to
  the clean updated baseline.
- Earlier engine checks still apply: EXE end-to-end install/restore on a synthetic
  fixture (byte-identical restore), GUI launch, and the Phase 3 full-size pristine
  fixture install (171 s, 580,746 records / 535 tables translated, 152/153
  graphics, byte-identical restore of all 11 files).

Full details: `reports/PHASE5_REPORT.md`, `reports/PATCHED_CARD_CHECK.md`,
`reports/MISSED_CARDS_LAST_PATCH.md`, `reports/PHASE3_REPORT.md`,
`reports/PHASE4_REPORT.md`, `reports/PHASE2_QA_REPORT.md`.

## Known issues / limitations

- **The current `D:\app\reg\WXQ` install still runs the reference patcher.** It
  can now be patched directly with the v0.2.0 EXE — no restore required — but that
  installation was intentionally left untouched here. Live card tables still
  contain 208 CJK records / 118 distinct card strings (2,247 CJK records / 379
  distinct across all tables) from the reference patch; our patched output contains
  0.
- **Re-installing while our patch is fully live** returns `already_installed`
  (fast path). A future catalog-only upgrade would need a restore first (the
  v0.1.x → v0.2.0 rewrite compatibility is already included as
  `source_rewrites`).
- **No real-client launch check on a freshly patched install.** The real
  `D:\app\reg\WXQ` is currently patched by the reference patcher and was left
  untouched; lobby/cards/shop/events/tooltips/graphics and `QtsVFS.log` should be
  checked on a clean copy before sharing the build.
- **No skipped graphic in v0.2.1:** slot donation applies all 153/153 graphics
  (the old full-rebuild/simple-fit path skipped `5717724F5CA336BD` as
  `capacity_skipped`).
- **Provenance gate still open:** shipped catalog data is bootstrapped from the
  reference patcher catalog. Public distribution requires documented permission
  or replacement with fully self-generated data
  (`reports/CATALOG_PROVENANCE_DECISION.md`).
- **Unsigned EXE:** Windows SmartScreen may warn on first run.
- **Bundled reference backup:** the EXE currently embeds the whole `catalog/`
  directory, including `reference_catalog.json.gz`; a public build should trim
  unused/reference files.
- **Anti-cheat/ToS:** modification may breach the game's terms and carries
  account-ban risk; see `DISCLAIMER.md`.

## Upgrade / uninstall

- **Upgrade game build:** restore with this patcher first (or let the launcher
  repair), update the game, then run **Install English** again. Unknown new
  strings are preserved.
- **Uninstall:** **Restore Files** / `--restore`. If a previous install was
  interrupted, run **Recover & Clean Up** / `--recover` first.
- **Switching from the reference patcher:** restore with the reference patcher,
  then install this one.
