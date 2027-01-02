# Royal Gully Scorer — Android Releases

Public release APKs for the **100% offline-only** Native Android **Royal Gully Scorer** app (`com.royalgully.scorer`, Android 8.0+ / API 26+).

- **Download Page:** https://royal-gully-scorer.web.app/download
- **Direct APK (v1.6.2):** https://raw.githubusercontent.com/code4mani/royal-gully-scorer-releases/main/royal-gully-scorer-v1.6.2.apk
- **Latest Version:** `1.6.2` (`versionCode 9`)
- **Size:** `1.9 MB` (`1954112` bytes)
- **APK SHA-256:** `46e8755af9b373ef7b642542cf072d6a8f3240003d44bc05a35337107be243f7`
- **Release Signing Certificate (SHA-256):** `b8d57cf0dd150013fbd582a275e2bc2407354b04106547f8f1d71c37fa5f14f0`
- **Built:** `2027-01-02T12:54:12Z`

## What's New in v1.6.2
- **Reduced Google Play Protect false positives:** Removed the `REQUEST_INSTALL_PACKAGES` permission and disabled R8 identifier obfuscation (`-dontobfuscate`) while keeping code/resource shrinking enabled so the APK stays compact (`1.9 MB`).
- **Browser-based updates:** **Settings → App Updates → Check for Updates** still checks for newer releases on demand (zero background network calls), and now opens the verified APK download in your system browser instead of self-installing from inside the app.
- **Seamless update from v1.6.0 / v1.6.1:** Signed with the same dedicated release keystore (`b8d57cf0dd150013fbd582a275e2bc2407354b04106547f8f1d71c37fa5f14f0`).

## Upgrading from v1.5.0 or earlier (One-Time Step)
Releases starting with `v1.6.0` switched from a debug key to a dedicated release signing key, so Android requires a one-time uninstall before installing `v1.6.2`:
1. Open your existing app → **Settings & Rules → Backup & Restore (JSON) → Export** and save your `.json` backup.
2. **Uninstall** the older app (`v1.5.0` or earlier).
3. Download and install **`royal-gully-scorer-v1.6.2.apk`**.
4. Open **`v1.6.2`** → **Settings & Rules → Backup & Restore (JSON) → Import** and restore your backup.

*(Once you're on `v1.6.0+`, all future releases update seamlessly in-place.)*

## Google Play Protect Prompts
Because this APK is downloaded directly instead of from the Google Play Store, Android may show:
- **"App scan recommended"** → Tap **Scan app**.
- **"Harmful app blocked"** → Tap **More details ⌄ → Install anyway**. *(If "Install anyway" isn't shown, temporarily turn off **Play Store → Profile → Play Protect → Settings → Scan apps with Play Protect**, install the APK, and turn scanning right back on.)*
