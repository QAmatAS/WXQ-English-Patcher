# Disclaimer, Risks & Backup Instructions

Read this before installing the English patch.

**Patch developer:** QAmatAS — [GitHub](https://github.com/QAmatAS) · [Instagram](https://instagram.com/q.atha) · [Donate / Saweria](https://saweria.co/HoneyOTU)

## Unofficial fan project

`wxq-patcher` / `WXQ-English-Patcher.exe` is an unofficial, fan-made translation
patcher for the PC client of *王者万象棋* / *Honor of Kings: Ace*. It is **not
affiliated with, endorsed by, or supported by** Tencent, TiMi Studio Group or any
of their subsidiaries. The game, its text, artwork and all other game assets are
the property of their respective owners. This project ships only patcher code and
translation data; it does not distribute game packages.

## Anti-cheat and Terms of Service risk

- The patcher **modifies game files in place** (`WXQ_Data\Package\builtin\...`,
  `0.db`, `LocalFileList.json`) so the client displays English text and English
  graphic assets.
- Modifying a game client can violate the game's Terms of Service and may be
  flagged by anti-cheat / integrity checks. Possible consequences include failed
  logins, forced file repair, temporary restrictions or **account bans**.
- The patcher does **not** bypass, disable or evade anti-cheat, and makes no
  promise that the game will launch or stay connected while patched.
- Use it at your own risk, preferably on a secondary account or an offline/test
  installation. If you are not willing to accept these risks, do not install it.

## What the patcher changes

- Translates text in `.lang` tables (English strings from `catalog.json.gz`;
  untranslated/unknown Chinese is left untouched).
- Applies verified English graphics payloads in place (all 208/208 applicable
  payloads, using reference-style slot donation).
- Rewrites translated tables in place inside existing package slots (reference
  patcher workflow: same-size slot fit, preceding/global slot donation, position
  index updates). Package file names and sizes stay unchanged, so `0.db` and
  `LocalFileList.json` are normally **not modified** (they are only updated if a
  package ever has to be rebuilt with different files/sizes).
- Clears QtsVFS watchdog databases so the game does not immediately "repair" the
  patched packages.

It does not touch saves, account data or anti-cheat components.

## Back up first — and how to undo

Before installing, make sure you can restore a clean game. The patcher itself
creates a backup of every file it replaces:

- Receipts and original files are stored under
  `%LOCALAPPDATA%\WXQ English Patch\adaptive\<game-key>\<timestamp>-<id>\`.
  Do not delete this folder while the patch is installed — it is your restore
  backup.
- To undo, use **Restore Files** in the GUI, or run
  `WXQ-English-Patcher.exe --restore --game-dir <path>`. Restore verifies live
  file hashes and the stored originals before overwriting, and returns the
  files to the state before this patcher's latest install, byte-for-byte.
- **No restore needed before patching again.** You can run **Install English**
  directly over an existing patch, over the reference patcher's install, or after
  a weekly game update. Files still carrying our old patch inherit their original
  backups; files replaced by the game update use the new official files as the
  restore baseline; still-patched files are carried forward; the previous receipt
  is marked `superseded` and its backup copies are removed to save disk space.
  `Check Files` shows `Game updated — re-patch needed` when an update broke the
  previous patch — click **Install English** again.
- After re-patching over a weekly update, **Restore Files** returns the game to the
  clean updated baseline (new official files for updated paths + true originals
  for still-patched files).
- If an install or restore was interrupted (power loss, crash), use
  **Recover & Clean Up** or `WXQ-English-Patcher.exe --recover --game-dir <path>`.
- Do not use the launcher's "verify/repair files" while patched unless you intend
  to revert to the original files; repair may download original packages and
  invalidate the install receipt (after that, just run **Install English** again on
  the updated files).
- A separate manual backup of the game folder (or at least
  `WXQ_Data\Package\builtin\1`, `WXQ_Data\Package\builtin\0\0.db` and
  `LocalFileList.json`) is recommended before your first install.

## Existing reference patcher

If the game was patched with *Honor of Kings Ace English Patcher*, this patcher
can now install directly over it — no restore is required. Installing over the
reference patch translates the strings that patch missed and cleans up its
leftover placeholders; **Restore Files** afterwards returns to the reference-patched
state, so the reference patcher's own restore can still be used. For a fully
pristine game, restore with the reference patcher first.

## Known limitations

- The v0.2.4 EXE was verified end-to-end on a full temp copy of the official
  2.3.0.1 packages (0,1,15,20,21,1050016095): all packages staged in-place with
  unchanged sizes, `0.db`/`LocalFileList.json` untouched, 0 CJK records /
  805,958, 208 graphics applied, restore byte-identical. It was then applied to
  the real `D:\app\reg\WXQ` install (`update_detected` → `installed`); live
  package 1 verified 0 CJK / 805,958 records, and package 1050016095 was carried
  forward from the previous patch. A launch-and-play check on the real client
  (lobby, cards, shop, events, tooltips, graphics, `QtsVFS.log`) after this
  update still needs to be done by the user.
- If our patch is still fully installed and unchanged, running **Install English**
  again reports `already installed` (fast path); a future catalog-only upgrade may
  need a restore first. Weekly game updates change files and are re-patched
  automatically.
- The v0.2.0 launcher-detection issue is fixed in v0.2.1 (in-place same-size slot
  fit/donation like the reference patcher; no launcher metadata edits). See
  `reports/LAUNCHER_COMPATIBILITY.md`.
- Windows may show a SmartScreen warning because the EXE is unsigned.
- The EXE embeds the full catalog directory, including the reference baseline
  backup; see the provenance gate below.

## Catalog provenance gate

The translation catalog in this build is bootstrapped from the reference
*Honor of Kings Ace English Patcher 1.4.19* catalog, plus 770 curated translations
(372 from Phase 2 + 5 for game 2.2.1.2 in v0.2.3 + 393 net new for game 2.3.0.1
in v0.2.4) and placeholder/display-text fixes in Phase 5 (v0.1.1–v0.2.4).
**Before any public release**, one of the following is required
(see `reports/CATALOG_PROVENANCE_DECISION.md`):

1. explicit permission/credit from the reference patcher author, or
2. replacement of all shipped reference-derived data with data generated by this
   project.

Until then, treat the EXE and catalog as a private/local-use build, not a public
distribution.
