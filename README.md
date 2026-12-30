# SafeDrive AA

> **Free, security-hardened Android Auto receiver for aftermarket car displays** — built from open-source **GNU AGPL-3.0** code with zero ads, zero tracking, zero mod popups, and a verifiable SHA-256 checksum.

**Never pay ₹500–₹1,000 for free open-source software.**

* **Website & In-Browser Checksum Verifier:** [https://chaitanyanaik80.github.io/safedrive-aa/](https://chaitanyanaik80.github.io/safedrive-aa/)
* **Direct APK Download (Free):** [dev.safedrive.aa_4.3.0-beta1.apk](https://github.com/Chaitanyanaik80/safedrive-aa/releases/latest/download/dev.safedrive.aa_4.3.0-beta1.apk)
* **All Releases:** [GitHub Releases](https://github.com/Chaitanyanaik80/safedrive-aa/releases)
* **Upstream Project (for future updates):** [andreknieriem/open-headunit](https://github.com/andreknieriem/open-headunit/releases)

> **Build status:** Shared as a **one-time, as-is community snapshot** (`v4.3.0-beta1`, base commit `3b9ffc71fbd4`). No ongoing update schedule is promised. If a future Android Auto phone update changes compatibility, check upstream [Open Headunit Releases](https://github.com/andreknieriem/open-headunit/releases) for free updates.

---

## Requirements

| Device | Requirement |
| --- | --- |
| **Car display / head unit** | Android **5.0 (API 21)** or newer (`arm64-v8a`, `armeabi-v7a`, `x86`, or `x86_64`) |
| **Smartphone** | Android phone with the official **Android Auto** app from Google Play |
| **Cable** | Proper **data-capable USB cable** (charge-only cables will **not** work) |

> **Important:** Install **SafeDrive AA** **only on your Android car display / head unit** — do **not** install it on your phone.

---

## Step-by-Step Installation

### Step 1 — Download the APK
Download `dev.safedrive.aa_4.3.0-beta1.apk` from the [GitHub Releases page](https://github.com/Chaitanyanaik80/safedrive-aa/releases/latest) (~23.1 MB).

### Step 2 — Verify the Checksum (Zero-Tampering Check)
Before installing, verify your download matches these exact fingerprints:

* **Package ID:** `dev.safedrive.aa`
* **Version:** `4.3.0-beta1` (`versionCode 135`)
* **APK SHA-256:** `3857C502753E98DF28AD210C277CEB6BB5A3D7E356F6E203786143F473D86405`
* **APK MD5:** `DFCBF06672584D7CAD471C57BAD61179`
* **Signing Certificate SHA-256:** `1debeebabe97090d71f5eef424fda47985a7629641088bfe38d9ea163e6272fc` *(RSA-4096, APK Signature Scheme v1 + v2)*

Run one of these commands to verify locally (or use the offline verifier on the website):

```powershell
# Windows (PowerShell)
Get-FileHash -Algorithm SHA256 dev.safedrive.aa_4.3.0-beta1.apk
```

```bash
# Linux / WSL
sha256sum dev.safedrive.aa_4.3.0-beta1.apk
```

```bash
# macOS
shasum -a 256 dev.safedrive.aa_4.3.0-beta1.apk
```

If the hash does **not** match `3857C502753E98DF28AD210C277CEB6BB5A3D7E356F6E203786143F473D86405`, delete the file and **do not install it**.

### Step 3 — Install on Your Car Display

#### Option A: USB Flash Drive (Recommended)
1. Copy the verified `dev.safedrive.aa_4.3.0-beta1.apk` onto a FAT32/exFAT USB flash drive.
2. Plug the flash drive into your Android car head unit.
3. Open the head unit's **File Manager** and tap `dev.safedrive.aa_4.3.0-beta1.apk`.
4. If Android prompts *"Install unknown apps"*, temporarily allow it for your File Manager, complete the install, then switch it back off.
5. Open **SafeDrive AA** from your car display's app drawer.

#### Option B: ADB (Optional, for developers)
```bash
adb install -r dev.safedrive.aa_4.3.0-beta1.apk
```

### Step 4 — First-Launch Setup
1. On the **Welcome to SafeDrive AA** screen, choose your language (26 locales included) or tap **Do it later**.
2. Grant permissions only for features you want:
   * **Location (*While using the app*):** optional — only needed if you want to share your car display's GPS with Android Auto.
   * **Microphone:** optional — only needed for voice commands / Google Assistant / calls.
   * **Bluetooth / Nearby Wi-Fi:** optional — only needed for wireless Android Auto mode.

### Step 5 — Connect Your Phone Over USB
1. Keep the official **Android Auto** app enabled on your phone.
2. Keep **USB Debugging (ADB) turned OFF** on your phone.
3. Connect your phone to the car display using a good **data-capable USB cable**.
4. Tap **Connect over USB** in SafeDrive AA (or allow Android Auto if prompted on your phone).
5. Enjoy Android Auto on your car display — set up maps and music **before** driving.

*(Optional)* For **Wireless Android Auto**, open **Settings → General → Connection mode** in SafeDrive AA and switch from **USB** to local Wi-Fi wireless mode. All traffic stays strictly local — no cloud servers are used.

---

## Phone & Banking Safety (PhonePe, GPay, UPI)

* Connecting your phone via USB for Android Auto uses the **Android Open Accessory (AOA)** protocol.
* Android strictly sandboxes banking and UPI apps (PhonePe, GPay, Paytm, bank apps). A USB head unit **cannot** read your banking app data, passwords, PINs, OTPs, or SMS inbox over AOA.
* **Always follow these rules:**
  1. Keep **USB Debugging (ADB) OFF** on your phone — never tap *"Allow USB debugging"* on a car head unit.
  2. Never install SafeDrive AA (or any unknown APK) on your personal phone.
  3. Never sign into banking/UPI apps on an aftermarket car display.

---

## Security Hardening vs. Upstream & Modded APKs

This build (`SafeDrive AA`, `dev.safedrive.aa`) applies the following hardening changes on top of `andreknieriem/open-headunit`:

* **Renamed & re-signed:** New `applicationId` (`dev.safedrive.aa`), custom launcher name (`SafeDrive AA` across all 26 locales), and dedicated **RSA-4096** release key (v1 + v2 signing — never AOSP `testkey`).
* **Zero ads / zero mod popups / zero CarPlay MFi private keys:** No injected toast banners, no ad/analytics SDKs, and no bundled Apple MFi private keys.
* **Removed high-risk permissions & Device Admin:** Removed `ACCESS_SUPERUSER`, `READ_LOGS`, `READ_PHONE_STATE`, `WRITE_EXTERNAL_STORAGE`, `SYSTEM_ALERT_WINDOW`, `ACCESS_BACKGROUND_LOCATION`, and `ScreenOffAdminReceiver` (`BIND_DEVICE_ADMIN`).
* **Root / SU & external control disabled:** Neutralized `SUExecutor`, `OemAppManager.runAutoKillIfEnabled`, and `BlinkAutoSerialChannel.open()`. Locked `AutomationReceiver`, `RemoteControlReceiver`, `AapProjectionActivity`, and `ShizukuProvider` (`enabled="false"`) to `exported="false"`. Restricted `FileProvider` to app-private cache/files directories.
* **No cloud / HTTP traffic:** Disabled `api.github.com` checks in `UpdateChecker`, removed OpenStreetMap tile loading from `map_picker.html`, blocked HTTP/HTTPS loads in the WebView, set `allowBackup="false"`, `fullBackupContent="false"`, `usesCleartextTraffic="false"`, and enforced a strict `network_security_config.xml` (system CAs only). *(`INTERNET` permission remains solely because Android requires it for local Wi-Fi Android Auto TCP sockets.)*
* **Build quality:** Compiled across all 4 ABIs with NDK 29 (16 KB memory page alignment for Android 15/16) and minified with R8.

**Transparency disclosure:** Two upstream Gradle dependencies remain linked as unused library code (`com.github.topjohnwu.libsu` and `moe.shizuku.manager.permission.API_V23` from `dev.rikka.shizuku:api`), and Glide includes a `ContactsContract` loader without any `READ_CONTACTS` permission. All app-level root/SU triggers are disabled and `ACCESS_SUPERUSER` is removed.

---

## Troubleshooting

| Issue | Fix |
| --- | --- |
| Nothing happens when plugging in USB | Check that your cable is **data-capable** (not charge-only) and plug into the car unit's main USB data port (not a charging-only port). |
| App asks for unknown-source install | Allow *Install unknown apps* for your File Manager, install, then turn the setting back off. |
| No audio or mic doesn't work | Open **Settings → Audio**, verify **Audio Sink** is ON, and confirm Microphone permission is granted. |
| Low FPS or laggy video | Open **Settings → Video** and try switching **Video Codec** or **FPS Limit** (`30` / `60`). |
| Stops connecting after a future phone update | Google updates Android Auto frequently. Check [andreknieriem/open-headunit/releases](https://github.com/andreknieriem/open-headunit/releases) for free newer builds. |

---

## Build from Source

To audit and build your own personally signed APK:

1. **Prerequisites:** JDK 17, Android SDK (`platforms;android-34`, `platforms;android-36`, `build-tools;36.0.0`), NDK `29.0.14206865`, CMake `3.22.1`.
2. Create `local.properties` pointing to your Android SDK:
   ```properties
   sdk.dir=/path/to/Android/Sdk
   ```
3. Generate your own private keystore (**keep it secret — never commit it**):
   ```bash
   keytool -genkeypair -v -keystore my-release.jks -alias safedrive-aa \
     -keyalg RSA -keysize 4096 -validity 9125
   ```
4. Create `key.properties` (already in `.gitignore`):
   ```properties
   storeFile=/path/to/my-release.jks
   storePassword=YOUR_PASSWORD
   keyAlias=safedrive-aa
   keyPassword=YOUR_PASSWORD
   ```
5. Build the release APK:
   ```bash
   ./gradlew :app:assemblePlaystoreRelease --no-daemon
   ```
   Output: `app/build/outputs/apk/playstore/release/dev.safedrive.aa_4.3.0-beta1.apk`

---

## Credits & License

**SafeDrive AA** is a hardened derivative fork distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](LICENSE) and [COPYRIGHT_MICHAEL_REID_GPLv3AFFERO.txt](COPYRIGHT_MICHAEL_REID_GPLv3AFFERO.txt) for full terms.

### Upstream Open-Source Credits
* **André Rinas** — [andreknieriem/open-headunit](https://github.com/andreknieriem/open-headunit) (Open Headunit codebase, UI, settings, native codecs)
* **Michael A. Reid** — [mikereidis/headunit](https://github.com/mikereidis/headunit) (original Android Auto head-unit receiver & GPLv3 Affero base)
* **Lasse Heitgres** — [f-io/LIVI](https://github.com/f-io/LIVI) (upstream CarPlay protocol attribution)

### Maintained & Website Designed By
* **Chaitanya Naik** — Cloud & DevOps Engineer (Pune, Maharashtra, India)
* Portfolio: [chaitanyanaik.site](https://chaitanyanaik.site/)
* GitHub: [github.com/Chaitanyanaik80](https://github.com/Chaitanyanaik80)
* LinkedIn: [linkedin.com/in/chaitanyavinodnaik](https://linkedin.com/in/chaitanyavinodnaik)
* Email: `work.chaitanyanaik80@gmail.com`

---

## Disclaimer

This software is experimental and provided **as-is with no warranty**. You accept all responsibility for using it. Do **not** interact with the display while driving — stay focused on the road.
**SafeDrive AA** is not affiliated with, endorsed by, or sponsored by Google LLC. *Android Auto™* is a trademark of Google LLC.
