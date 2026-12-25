WXQ English Patcher v0.2.2 - quick start
================================================

Patch developer: QAmatAS
- GitHub:    https://github.com/QAmatAS
- Instagram: https://instagram.com/q.atha
- Donate:    https://saweria.co/HoneyOTU

Requirements
- Windows x64.
- The PC game (WXQ.exe / WXQ_Data\Package\builtin) installed.

How to use
1. Close the game.
2. Run WXQ-English-Patcher.exe (no Python needed). It auto-detects the game
   folder; use Browse if needed.
3. Click "Check Files", then "Install English".
   - Works on a clean install, over the existing reference patcher, or after a
     weekly game update. No restore is needed before patching.
   - Package files are rewritten in place with unchanged sizes; launcher
     metadata (0.db / LocalFileList.json) is not modified.
4. After a weekly game update: close the game, run this EXE and click
   "Install English" again. Unknown new Chinese text is preserved as-is.
5. To undo: "Restore Files" (or --restore). If a transaction was interrupted:
   "Recover & Clean Up" (or --recover).

Command line (optional)
  WXQ-English-Patcher.exe --install  --game-dir PATH
  WXQ-English-Patcher.exe --restore  --game-dir PATH
  WXQ-English-Patcher.exe --status   --game-dir PATH [--json]
  WXQ-English-Patcher.exe --recover  --game-dir PATH
  WXQ-English-Patcher.exe --self-test [--game-dir PATH]
  WXQ-English-Patcher.exe --verify-bundle

Backups
- Originals and receipts are stored under:
  %LOCALAPPDATA%\WXQ English Patch\adaptive\<game-key>\<timestamp>-<id>\
- Keep that folder while the patch is installed - it is your restore backup.
- Do not share your state folder, game files, or receipts with anyone.

Risks (read DISCLAIMER.md)
- Unofficial fan project, not affiliated with Tencent / TiMi.
- Modifies game files in place; may violate the game's Terms of Service and
  trigger anti-cheat action (including account bans). Use at your own risk.
- No real-client launch verification was possible on the author's side; test
  on a secondary account or after making a manual backup if unsure.

Catalog provenance
- The translation catalog is bootstrapped from a third-party reference patcher
  baseline plus our additions/fixes. Before PUBLIC distribution, get written
  permission/credit from the reference patcher author or replace the
  reference-derived data with self-generated data. See DISCLAIMER.md.
