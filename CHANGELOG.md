# Changelog

## 5
- New profile picture (flat cartoon portrait with question marks). White corners filled with the circle's green so it is a solid green square in every copy: both JPEGs and a solid 512x512 `profile/avatar.png` (no transparency).

## 4
- Added ElonQA profile picture: `skills/elonqa-getting-started/elonqa-avatar.jpg`, `assets/avatar.jpg`, `profile/avatar.png` (512x512). Setup Step 0 now downloads from https://empressheavy.com/bots/elonqa/avatar.jpg with fallback to the repo copy, accepting only a real JPEG; UpdateAvatar is called via namespace `cursor.bot`. Removed the avatar TODOs.

## 3
- Renamed ElonQA's Hive Mind skill `hive-mind` -> `elonqa-hive-mind` so it can't clash with another bot's global `hive-mind` skill (e.g. Bot Terminator). References updated; `eqhive` CLI unchanged. UPGRADE.md: install the new name and never delete/overwrite another bot's `hive-mind`.

## Unreleased (fix, VERSION unchanged)
- `records/eq_db.py` backup no longer runs `git add -A`. It stages and commits only its own library files (`sources.db` and the CSVs), so it can never delete other files in the backup repo (it had removed a `build/` folder).

## 1
- First release, built on the DOGE v11 foundations: first-run setup skill (`skills/elonqa-getting-started`) with Step 0 profile picture, "used before?" handoff, required backup card (GitHub private repo `my-elonqa-backup` via `gh` device sign-in, or a weekly file), monthly settings check with one multi-select card, creator feedback.
- Private memory in its own folder (`~/memory/eq/brain.db`, `eqmem` CLI) so it can share a computer with other bots; optional private GitHub backup via `eqmem export`.
- Hive Mind ON by default (`eqhive on --bot eq`), send-only and anonymous, with the plain notice; the "Why leave this on?" card only if you ask to turn it off.
- Records store `records/eq_db.py` with auto-backup and additive restore.
- Mandatory weekly update check from this repo (snapshot, rollback).
