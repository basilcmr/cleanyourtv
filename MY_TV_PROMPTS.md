# My TV Maintenance Prompts (`MY_TV_PROMPTS.md`)

**Open this file next time** whenever you want to update your fork or upgrade your TV, and tell Antigravity:
- **"Run `Update the code` from `MY_TV_PROMPTS.md`"**
- **"Run `Update the TV` from `MY_TV_PROMPTS.md`"**

---

## 1. `Update the code`

> **When to use:** Pull the latest updates from the original `upstream` repo (`Gathin23/cleanyourtv`) into `main` while keeping all of your custom launcher features.

```text
Update the code from upstream while keeping all of my custom changes:

1. Create a safety backup branch first (e.g., `backup-before-update-<date>`).
2. Fetch `upstream` (`https://github.com/Gathin23/cleanyourtv.git`) and merge `upstream/main` into `main`.
   - If `git fetch upstream` fails due to local TLS/cert issues, inform me so I can run `git fetch upstream` manually first.
3. Resolve any merge conflicts while preserving ALL of my custom features:
   - Top-bar PS5 / Quick HDMI shortcut (`btnQuickHdmi`, `openQuickHdmi()`, `findQuickHdmiInputId()`, `getHdmiButtonLabel()`, `PREF_LAST_HDMI`, `quick_hdmi` string).
   - Bottom-bar AdGuard Private DNS toggle (`btnDnsToggle`, `ic_shield.xml`, `updateDnsToggleButton()`, `togglePrivateDns()`, `dns_*` strings).
   - `launcher/app/src/main/res/values/config.xml` settings:
     - `dock_apps`: YouTube, Disney+ Hotstar (`in.startv.hotstar`), Prime Video, Apple TV
     - `input_key_keycodes`: `130`
     - `handle_view_inputs`: `true`
     - `show_stats`: `true`
   - Do not modify or commit anything in `work/`, `backup/`, or `shots/`.
4. Verify with Gradle using Android Studio's JDK and local Android SDK:
   - `$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"`
   - `$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"`
   - Run `.\gradlew.bat --no-daemon 1testReleaseUnitTest lintRelease assembleRelease` in `launcher/`.
   - Confirm zero lint errors, all unit tests pass, and `app-release.apk` is under 655,360 bytes.
5. Commit the merge and summarize what upstream changes were brought in and what conflicts (if any) were resolved.
```

---

## 2. `Update the TV`

> **When to use:** Build and install the current launcher wirelessly onto your TV via Wi-Fi ADB.
> *(Before running: turn ON **USB debugging** / **Network debugging** in TV **Settings → Device Preferences → Developer Options**.)*

```text
Update the TV wirelessly over Wi-Fi ADB by following `work/WIFI_ADB_UPGRADE_GUIDE.md` (use the TV IP from that file, or ask me if it changed):

1. Set `$env:TV_HOST` to my TV's IP from `work/WIFI_ADB_UPGRADE_GUIDE.md` and check the connection with:
   `tools\venv\Scripts\python.exe tools\tv.py --probe`
   - If the TV prompts "Allow USB debugging?", pause and ask me to accept it on the TV remote.
2. Build and install the launcher with both key-service and secure-settings flags so the remote Input key (130) and AdGuard DNS toggle continue working after the APK upgrade:
   - `$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"`
   - `$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"`
   - `powershell -File launcher\build-and-install.ps1 -TvHost $env:TV_HOST -InputKeyService -RestoreKeyServices`
3. Take a verification screenshot to `shots\after_upgrade.png` with `tools\tv.py --screenshot`.
4. Remind me to verify on the TV with the remote:
   - PS5 quick HDMI button, Inputs button, and physical Input key (130)
   - AdGuard DNS bottom pill (`D-pad Down` → `OK` to toggle)
   - Live stats line under the clock
5. Remind me to turn OFF USB/Network debugging, revoke authorizations, restart the TV, and wait until I confirm so you can verify port 5555 is closed with:
   `tools\venv\Scripts\python.exe tools\adb-closed.py $env:TV_HOST`
```
