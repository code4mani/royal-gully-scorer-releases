# Royal Gully Scorer — Android Releases

Public release APKs for the **100% offline-only** Native Android **Royal Gully Scorer** app (`com.royalgully.scorer`, Android 8.0+ / API 26+).

- **Download Page:** https://royal-gully-scorer.web.app/download
- **Direct APK:** https://raw.githubusercontent.com/code4mani/royal-gully-scorer-releases/main/royal-gully-scorer.apk
- **Latest Version:** `1.1.0` (`versionCode 2`)
- **Size:** `1.7 MB` (`1806373` bytes)
- **SHA-256:** `525a9f03a1b81e2ee6422b44bd2dddea32b6473a16e7fffd7f1ef5dd63ca5354`
- **Built:** `2027-01-01T16:14:44Z`

## What's New in v1.1.0
- **Full Searchable Roster Everywhere:** Removed the 10-player cap; pick players from your entire saved roster (with live search, role filters, multi-select, and inline player creation) during Match Setup, Team Creation, Mid-Match Squad management, and Batter/Bowler selection.
- **Auto-Saved Match Drafts:** Partial match setups auto-save automatically — press Back anytime and resume right where you left off from the Home screen (`Resume Setup` banner & `Drafts` filter).
- **Dynamic Gully Cricket Controls:** Prominent Settings gear & collapsible Quick Config bar on the live scoring screen to adjust Total Overs (`+1/+2/+4`), Max Overs/Bowler, Team Size, Team Names, Runner Mode (Solo ↔ 2-Batsman), and Byes/Leg Byes anytime — automatically reopening an innings if overs are increased after reaching the limit!
- **Add / Replace / Rename / Switch / Active-Inactive Players:** Full mid-match squad management including in-place replacement (or stat-preserving substitution for active players), inline rename, Common ↔ Dedicated conversion, team switching before participation, and mid-over bowler replacement notices.
- **Visual Over Slots & Player Change Hints:** Empty numbered circles show remaining legal balls in the current over; eligible striker/non-striker/bowler rows show quick `Change` chips.
- **Critical Upgrade Fix:** Switched Room match updates from `REPLACE` to `@Upsert` / `@Update` to prevent SQLite foreign-key cascade deletion of match players/balls. Database schema v1 is unchanged so all existing saved players are preserved on upgrade from v1.0.0.
