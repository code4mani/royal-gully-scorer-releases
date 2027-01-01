# Royal Gully Scorer — Android Releases

Public release APKs for the **100% offline-only** Native Android **Royal Gully Scorer** app (`com.royalgully.scorer`, Android 8.0+ / API 26+).

- **Download Page:** https://royal-gully-scorer.web.app/download
- **Direct APK (v1.2.0):** https://raw.githubusercontent.com/code4mani/royal-gully-scorer-releases/main/royal-gully-scorer-v1.2.0.apk
- **Latest Version:** `1.2.0` (`versionCode 3`)
- **Size:** `1.7 MB` (`1822757` bytes)
- **SHA-256:** `ce3b5a07766230a87c5fdd6911c7dbdc2e825c4520ddc2f8d88c10813f0d8638`
- **Built:** `2027-01-01T17:23:17Z`

## What's New in v1.2.0
- **Power Keeper Mode (Changeable Anytime):** Toggle Power Keeper ON/OFF during setup, in the Quick Config bar, in Match Configuration, or right inside the Wicket sheet. **Stumped** and **Caught Behind (WK)** appear only when Power Keeper is enabled (and remain restricted on Free Hits).
- **Players / Team & Common Player Controls:** Choose `Players / Team` (`2–15`) and toggle `Common Player` ON/OFF during setup or anytime mid-match.
- **Full Inline Roster Expansion & Search:** In addition to `"Search & Pick from All Players"`, the quick-add roster now includes a `"Show all X players ▾"` chip to display every unassigned player inline on the setup screen.
- **Retire Hurt End-of-Lineup Return:** Retired-hurt batters stay queued behind yet-to-bat teammates and automatically unlock once the end of the batting lineup is reached (with an optional `"Early return"` switch for gully overrides).
- **Safe Upgrade (`MIGRATION_1_2`):** Non-destructive Room migration (`version 1 → 2`) with `.fallbackToDestructiveMigration()` removed — all saved players and matches are preserved on upgrade.
- **Visible Version Badge & Cache-Proof APK URL:** Displays `v1.2.0` in Home and Settings, and serves `royal-gully-scorer-v1.2.0.apk` directly so browsers never reuse a cached `v1.0.0` download.
