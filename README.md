<div align="center">
  <img src="assets/app-icon.png" alt="DownMergr Pro App Icon" width="110" height="110" />
  <h1>DownMergr Pro — iOS, iPadOS &amp; Android</h1>
  <p><strong>Dual-Route Wi-Fi + Cellular Boost Downloader (8–256 Threads), Background Media &amp; <code>.m3u8</code> Merger, BitTorrent Client, Shield Browser &amp; All-Format Media Player</strong></p>
  <p>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases">
      <img src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-v1.4.0%20(.ipa)-0EA5E9?style=for-the-badge&logo=apple&logoColor=white" alt="iOS v1.4.0" />
    </a>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases">
      <img src="https://img.shields.io/badge/Android%20%2F%20iOS-v1.0.1%20(.apk%20%2F%20.ipa)-10B981?style=for-the-badge&logo=android&logoColor=white" alt="Android v1.0.1" />
    </a>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases">
      <img src="https://img.shields.io/github/downloads/Parbindersran/DownMergrPro-Releases/total?style=for-the-badge&color=06B6D4&label=Total%20Downloads" alt="Total Downloads" />
    </a>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/stargazers">
      <img src="https://img.shields.io/github/stars/Parbindersran/DownMergrPro-Releases?style=for-the-badge&color=F59E0B&label=Stars" alt="GitHub Stars" />
    </a>
    <img src="https://img.shields.io/badge/Privacy-100%25%20On--Device-6366F1?style=for-the-badge" alt="100% On-Device" />
  </p>
  <p>
    <a href="https://parbindersran.github.io/DownMergrPro-Releases/"><strong>🌐 Open Web Release Portal</strong></a> ·
    <a href="https://parbindersran.github.io/DownMergrPro-Releases/feedback.html"><strong>💬 Report Bug / Feature Request</strong></a> ·
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases"><strong>🍎 Releases &amp; Downloads</strong></a> ·
    <a href="https://github.com/Parbindersran"><strong>👤 @Parbindersran</strong></a>
  </p>
</div>

> **⭐ Support DownMergr Pro:** Built solo by [**Parbinder Singh Sran (@Parbindersran)**](https://github.com/Parbindersran) with zero ads, zero subscriptions, and 100% on-device privacy. If it speeds up your downloads or saves you time, please consider giving this repo a [**Star on GitHub**](https://github.com/Parbindersran/DownMergrPro-Releases/stargazers)! Have a bug, query, or idea? [**Submit feedback on our portal**](https://parbindersran.github.io/DownMergrPro-Releases/feedback.html).

> **Note:** This public repository hosts releases, GitHub Pages, the AltStore/SideStore `apps.json` feed, and community feedback. Application source code is maintained privately.

---

## ✨ Key Features

- **⚡ Dual-Route Boost & Multi-Mirror HTTP (`8–256` Threads):** Merges Wi-Fi and Mobile Data simultaneously (`Wi-Fi + Cellular → Combined Speed`) with work-stealing chunks, `ETag` & SHA-256 verification, single-confirm start (`Boost` vs `Simple`), and **"I Have Unlimited MB Data"** toggle in Settings to start Boost instantly without asking cellular permission.
- **🌙 True Background Media Downloading:** Background-capable `URLSession`, `.m3u8` / DASH background segment downloading (`AVAssetDownloadURLSession` + `BGTaskScheduler`), and Boost background byte-range handoff on iOS/iPadOS; persistent Foreground Service (`DATA_SYNC`) on Android.
- **🧲 BitTorrent & Magnet (`libtorrent`):** `.torrent` file tree picking, sequential piece streaming, custom tracker injection, piece checkpoint resume, and configurable seeding rules.
- **🛡 Shield Blocker Browser & Sniffer:** Multi-tab WebView with on-device content blocking, runtime filter updater, header-forwarding downloads (`Cookie`, `User-Agent`, `Referer`), and `.m3u8` / DASH stream sniffer.
- **🎵 Dedicated Media Tab (5 Music Styles + Advanced Video Player):** Choose from **Prism Glass**, **Pulse Dark**, **Wave Stream**, **Theater Stage**, and **Minimal Clean** with 10-band EQ, `.lrc` lyrics, Hi-Res FLAC/ALAC/OPUS playback, plus gesture HUD video player with Picture-in-Picture and subtitle sync.
- **🗂 Direct Files, Folders, Zip & Wi-Fi Server:** Clean folder drill-down without file-type clutter, multi-select batch bar, Swipe-to-Delete (`allowsFullSwipe`), submenu `.zip` compression, `ZIP`/`7z`/`RAR`/`TAR.GZ` extraction, and browser Wi-Fi file server.
- **🎨 Floating Liquid Glass + Comfortable OLED Black UI:** Pure `#000000` **OLED Black** mode across all tabs & sheets, `4` accent palettes, **Dynamic Island** & Lock Screen Live Activities, customizable tab positions, Data Details permanently in Settings, and **8 App Icons (4 Normal + 4 Dark)**.

---

## 📸 App Screenshots (`v1.1.1` — iOS / iPadOS)

<table>
  <tr>
    <td align="center" width="33%"><img src="assets/screenshots/01-downloads-home.png" width="240" alt="Downloads & Dual-Route Wi-Fi + Mobile Boost" /><br/><sub><strong>Home &amp; Dual-Route Boost</strong><br/>Live Wi-Fi + Cellular Merge + Mini-Player</sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/02-transfer-inspector.png" width="240" alt="Detailed Transfer Inspector" /><br/><sub><strong>Transfer Inspector</strong><br/>Thread Lanes, Speed Graph &amp; W/M Split</sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/03-add-boost-sheet.png" width="240" alt="New Boost Download Sheet" /><br/><sub><strong>New Boost Download</strong><br/>Rename, Threads (8–256) &amp; Mobile Cap</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="assets/screenshots/04-audio-player-glass.png" width="240" alt="Full-Screen Liquid Glass Audio Player" /><br/><sub><strong>Full-Screen Glass Player</strong><br/>Cover Art, Technical Tags &amp; Glass Controls</sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/05-files-folders.png" width="240" alt="Direct Files & Folders Manager" /><br/><sub><strong>Files &amp; Folders</strong><br/>Clean Folder Drill-Down &amp; Quick Actions</sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/06-settings-glass.png" width="240" alt="Categorized Settings" /><br/><sub><strong>Categorized Settings</strong><br/>Searchable Controls &amp; Per-Setting Icons</sub></td>
  </tr>
</table>

---

## 📲 Installation (iOS / iPadOS &amp; Android)

### AltStore / SideStore Source URL (iOS 17+ / iPadOS 17+)
Paste this URL in **AltStore** or **SideStore** (`Sources → +`):
```text
https://raw.githubusercontent.com/Parbindersran/DownMergrPro-Releases/main/apps.json
```

### Sideload Options
- **TrollStore / Paid Developer Certificate:** Install the signed `.ipa` directly from [GitHub Releases](https://github.com/Parbindersran/DownMergrPro-Releases/releases) with full `group.com.parbindersran.DownMergr` App Group, `DownMergrShareExtension`, `DownMergrSafariExtension`, `BGTaskScheduler`, and `ActivityKit` Live Activities support.
- **Android (`API 29+`, `arm64-v8a` / `x86_64`):** Native `.apk` builds are published alongside iOS `.ipa` releases on the [Releases page](https://github.com/Parbindersran/DownMergrPro-Releases/releases).